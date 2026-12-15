# Nodepop: Práctica del Módulo 2 del KC Bootcamp IV

La presente es la documentación de la API Nodepop para la práctica del 2º Módulo del Bootcamp IV de KeepCoding.

## Instalación
Requisito: Node.js 20.19.0 o superior (mínimo de Mongoose y del driver de MongoDB). Para una instalación nueva, usa una versión LTS mantenida, como Node.js 24.

Ir la carpeta **root** del proyecto y ejecutar: **_npm install_**

Para inicializar la base de datos en MongoDB ejecutar desde la raíz: **_npm run installDB_**

Y para arrancar el servidor ejecutar: **_npm start_**

**NOTA:** `npm start` arranca con `node`, sin dependencias de desarrollo, de modo
que funciona en un despliegue instalado con `npm install --omit=dev`. Para
desarrollo con recarga automática está `npm run dev`, que usa `node --watch`
(ya no hace falta _nodemon_).

`npm run dev` arranca la app en un solo proceso, sin cluster (`bin/www
--no-cluster`), y se reinicia al cambiar cualquier fichero que la app cargue.
Con cluster no servía para desarrollar: `node --watch` reinicia lo que lanza
cuando cambia un fichero cargado por ese proceso, y lo que lanzaba era el
proceso principal, que no carga nada de la app, así que tocar `app.js` o una
ruta no reiniciaba nada. Además los workers escribían al arrancar errores del
limitador que no lo eran (`ClusterMemoryStoreWorker… process.send() returned
false`). `npm start` no cambia: sigue arrancando el cluster que se describe a
continuación.

`bin/www` arranca un proceso principal que sólo supervisa y un *worker* por
CPU, que son los que cargan la app y conectan con MongoDB. Antes de crear
ninguno comprueba la configuración (`lib/config.js`) y prueba el puerto: si
falta `JWT_SECRET` (`JWT_SECRET is not set. Generate one…`), si
`TRUST_PROXY_HOPS` o `PUBLIC_BASE_URL` están mal formadas, o si el puerto está
ocupado o exige privilegios (`Port 3000 is already in use`), lo dice en una
línea -una por cada variable que esté mal- y sale con código 1, sin llegar a
arrancar workers. Si los workers los crea otro gestor (PM2 en modo cluster),
es cada worker quien lo dice, con las mismas líneas y la misma salida.

Si un worker muere se arranca otro en su lugar, salvo que hacerlo sólo sirva
para repetir el fallo. El proceso principal se rinde en dos casos:

- **Mueren en un minuto más workers de los que hay.** Es una ráfaga, hicieran
  lo que hicieran los workers; cubre también al que arranca y cae al momento,
  una y otra vez.
- **Fallan al arrancar más workers seguidos de los que hay y no queda ninguno
  en marcha.** Es un arranque que no funciona (MongoDB no responde, `MONGODB_URI`
  mal escrita), tarde lo que tarde cada worker en fallar. Un worker ha arrancado
  cuando escucha y tiene su conexión con MongoDB: sin base de datos escucha
  igual, espera lo que diga `serverSelectionTimeoutMS` y muere, de modo que
  con esperas de un minuto o más el primer criterio no llegaba a saltar y el
  proceso principal reemplazaba workers indefinidamente sin que nadie
  atendiera. Contado así termina a la segunda tanda. Mientras quede un worker
  en marcha no se rinde por arranques fallidos: si MongoDB cae con el servicio
  en pie, los workers que siguen vivos recuperan la conexión solos cuando
  vuelve.

Al rendirse lo dice, detiene a los workers que queden -también a los que
estaban arrancando, que antes morían después con una traza `write EPIPE` cada
uno- y sale con código 1, para que lo reinicie quien lo supervise (systemd,
Docker…) en vez de quedarse vivo sin nadie que atienda. Sin MongoDB al
arrancar cada worker sale con un mensaje de una línea en lugar de morir por un
rechazo de promesa no gestionado.

Una parada pedida no es un fallo. Con `SIGTERM` (`systemctl stop`, `docker
stop`, `kill`), `SIGINT` (Ctrl+C) o `SIGHUP` (se cierra el terminal, `kill
-HUP`) el proceso principal detiene antes a sus workers -también a los que
estaban arrancando, que antes le sobrevivían y morían con una traza `write
EPIPE` cada uno- y termina por esa misma señal, como cualquier proceso que no
la atiende: un shell ve 143, 130 o 129, no un 1. Las peticiones en curso se
cortan, igual que antes. Como primer proceso de un contenedor (pid 1), al que
el núcleo no entrega las señales que no maneja, sale con ese mismo número; ahí
antes ni se enteraba, y `docker stop` esperaba su plazo entero para matarlo
(137).

`SIGQUIT` no se trata como parada: pide terminar en el acto dejando un
volcado, y eso sigue haciendo. Cuando el proceso principal muere así, sin
poder hacer nada (`SIGQUIT`, `SIGKILL`, falta de memoria), sus workers se
enteran solos y se van; los que estaban arrancando ya no dejan una traza
`write EPIPE` cada uno.

La señal tiene que llegar a `bin/www`, y con `npm start` de por medio puede no
hacerlo. `npm` lanza `sh -c "node ./bin/www"`, y con el `sh` de Debian y
Ubuntu (dash) una señal enviada sólo al proceso `npm` termina `npm` y ese
shell pero no pasa a `node`: el cluster sigue en marcha sin que nadie lo
sepa. Ctrl+C no tiene ese problema, porque va a todo el grupo de procesos.
Donde la señal va a un único proceso -`docker stop` se la manda al primero
del contenedor- arranca `node ./bin/www` directamente (`CMD ["node",
"bin/www"]`): con `npm start` de primer proceso el contenedor acaba con
código 1 y sin parada ordenada.

## Base de datos inicial
Al ejecutar **_npm run installDB_**, el script *install_db.js* carga los datos que inicializan el base de datos en MongoDB.

Inicialmente se cargan **3 anuncios** de diferentes tipos y precios y **1 usuario** para hacer las pruebas.

#### Credenciales usuario pruebas
**email:** _user1@gmail.com_  
**password:** _1234_  

## Documentación API
A continuación se detalla los diferentes entry points y servicios de la API Nodepop.

### Registro: /apiv1/users/signup
Servicio para registrar un usuario nuevo.

* **Entry point:** */apiv1/users/signup*
* **Parámetros:**  
	* **name:** String. *Nombre del usuario.*
	* **email:** String. *Email del usuario.*
	* **password:** String. *Contraseña del usuario.*
* **Resultado:** *objeto en formato JSON con el éxito de la petición (success) y los datos (data) o el error (error)*


### Login (Autenticación): /apiv1/users/login
Servicio para logar o autenticar a un usuario en la API.

* **Entry point:** */apiv1/users/login*
* **Parámetros:**
	* **email:** String. *Email del usuario.*
	* **password:** String. *Contraseña del usuario.*
* **Resultado:** *objeto en formato JSON con el éxito de la petición (success) y los datos (data) o el error (error)*

Si el usuario no existe o la contraseña es errónea la API devuelve un **error**. Si el usuario y la contraseña son correctos se devuelve un **token** de autenticación necesario para las peticiones que requieren de autenticación como, por ejemplo, listar los anuncios existentes en el sistema.

### Listar anuncios: /apiv1/ads
Servicio para listar los anuncios de artículos registrados en el sistema.
Este servicio requiere de autenticación *(JSON web token)*.

* **Entry point:** */apiv1/ads*
* **Autenticación:** el token se envía **en la cabecera**, no en la query string:

	```
	Authorization: Bearer <token>
	```

	También se acepta la cabecera `x-access-token` por compatibilidad. Enviarlo
	como `?token=...` **ya no funciona**: un token en la query string acaba escrito
	en el log de accesos, en el del proxy y en la cabecera `Referer`.

* **Parámetros:**
	* **limit:** Int. *Número de anuncios deseados (por defecto 20, máximo 100).*
	* **skip:** Int. *Número de anuncios que se escapan (entero no negativo).*
	* **fields:** String. *Propiedades o atributos del anuncio deseados (separados por coma o espacio). Ejemplo: name, price.*
	* **name:** String. _Busca los anuncios cuyo nombre de artículo empieza por **name**. Ejemplo: 'mac'_
	* **tags:** String. *Busca los anuncios que pertenecen a los tags deseados (separados por coma o espacio). Ejemplo: mobile, work.*
	* **minprice:** Float. *Busca los anuncios a partir del precio mínimo deseado. Ejemplo: 490.99*
	* **maxprice:** Float. *Busca los anuncios hasta el precio máximo deseado. Ejemplo: 490.99*
	* **onsale:** Boolean. *Busca los anuncios por tipo (en venta o búsqueda). Ejemplo: onsale: 1 (true)*
	* **sort:** String. *Campos por los que ordenar (separados por coma o espacio), cada uno con `-` delante para orden descendente. Sólo se admiten los mismos campos que `fields`. Ejemplo: `-price,name`. Los empates se resuelven siempre por `_id`, en el sentido del último campo (`-price` ordena como `-price -_id`), para que paginar con `skip` no repita ni salte anuncios.*
* **Resultado:** *objeto en formato JSON con el éxito de la petición (success) y los datos (data) o el error (error)*

Si se produce un error en la petición la API devuelve un **error** en formato JSON. Si no, devuelve los anuncios encontrados en un array llamado **ads**.

### Listar tags: /apiv1/tags
Servicio para listar los tags registrados en el sistema. Este servicio **NO** requiere de autenticación.

* **Entry point:** */apiv1/tags*
* **Parámetros:** *No se requiere de parámetros.*
* **Resultado:** *objeto en formato JSON con el éxito de la petición (success) y los datos (tags).*


## Configuración por entorno

| Variable | Obligatoria | Por defecto | Descripción |
|----------|-------------|-------------|-------------|
| `JWT_SECRET` | Sí | — | Secreto de firma de los tokens. La app no arranca sin él. |
| `MONGODB_URI` | No | `mongodb://localhost:27017/nodepop` | Cadena de conexión a MongoDB. |
| `PORT` | No | `3000` | Puerto de escucha. |
| `PUBLIC_BASE_URL` | En producción | Se deduce de la petición | Origen público con el que se construyen las URL de las fotos en `/apiv1/ads`, p. ej. `https://api.example.com`. Se valida al arrancar; con un valor que no sea una URL `http(s)` absoluta la app no arranca. Ver más abajo. |
| `TRUST_PROXY_HOPS` | No | `0` | Número de proxies inversos delante de la app. Entero no negativo; con cualquier otro valor la app no arranca. Ver más abajo. |

### `PUBLIC_BASE_URL`

El listado de anuncios devuelve la foto como URL absoluta, y esa URL se montaba
con `req.protocol` y la cabecera `Host` de la petición. La cabecera `Host` la
elige el cliente, así que una petición con `Host: evil.example` obtenía como
respuesta unas URL de foto que apuntaban a `evil.example`: la API citando el
dominio de un tercero como si fuera el suyo. Mientras la respuesta vuelve solo a
quien mandó la cabecera el daño es limitado, pero deja de serlo en cuanto una
caché compartida guarda esa respuesta o un cliente almacena la URL.

`req.protocol` tenía además un problema más mundano: informa del esquema de la
conexión que ve Express, de modo que detrás de un proxy que termina TLS todos los
enlaces salían como `http://` aunque la API se sirva por `https://`.

Poniendo `PUBLIC_BASE_URL` se declara el origen público una sola vez y se acaban
las dos cosas:

```bash
export PUBLIC_BASE_URL="https://api.example.com"
```

**En producción hay que definirla.** Si no se define se mantiene el
comportamiento anterior —la URL se deduce de `req.protocol` y de la cabecera
`Host`—, es decir, sigue siendo el cliente quien decide qué dominio aparece en
las URL de las fotos. Ese valor por defecto existe para que los entornos locales
no necesiten configuración, no para un despliegue.

El valor se valida al arrancar con `new URL()`: tiene que ser una URL absoluta
`http` o `https`, sin query ni fragmento (se admite un prefijo de ruta, por si
la app está montada bajo uno, y se tolera la barra final). Con cualquier otra
cosa —`api.example.com` sin esquema, por ejemplo— la app se niega a arrancar
con un mensaje que lo dice, igual que sin `JWT_SECRET` o con un
`TRUST_PROXY_HOPS` mal formado: una URL rota pegada a todos los enlaces sólo se
notaría cuando un cliente no pudiera cargar una imagen. Vacío o sin definir
significa "no configurada".

La URI de MongoDB estaba fijada en el código, así que la aplicación solo podía
hablar con una base de datos en la misma máquina; ahora se puede apuntar a un
servidor real sin tocar el código.

## Security notice: rotate the JWT secret

`lib/jwtAuth.js` used to carry the token-signing secret in plain text. Anyone
with a copy of this repository could forge a token for any user id, so the old
value must be considered compromised even though it is no longer in the source
— it remains in the git history.

The app now reads it from the environment and refuses to start without it:

```bash
export JWT_SECRET="$(openssl rand -hex 32)"
npm start
```

Rotating the secret invalidates every token issued with the old one, which is
the intended effect.

Passwords are now hashed with a per-password bcrypt salt. Existing hashes keep
working — bcrypt stores the salt inside the hash, so `bcrypt.compare()` verifies
old and new records alike, and no migration is needed.

## Migración obligatoria: índice único de email

`models/User.js` declara `email` como único, pero eso sólo surte efecto en bases
de datos nuevas. Una base creada por una versión anterior ya tiene un índice
`email_1` **no único**, y MongoDB no lo redefine solo — `npm run installDB`
tampoco, porque borra documentos y no índices.

Mientras ese índice siga sin ser único:

- `/signup` sigue aceptando direcciones repetidas.
- El login sólo comprueba la contraseña contra un número acotado de cuentas
  (para que nadie pueda encarecer una petición anónima sembrando duplicados),
  así que una cuenta que quede por encima de ese tope no podrá entrar. El
  servidor lo avisa por consola cuando ocurre.

Ejecuta la migración una vez por entorno, **con los registros detenidos**:

```bash
npm run migrate:unique-email -- --confirm
```

MongoDB no admite dos índices sobre la misma clave, así que el índice antiguo
tiene que eliminarse antes de construir el único: durante ese instante la
colección se queda sin índice de email. Por eso el script exige `--confirm`, y
por eso conviene parar `/signup` mientras corre. Si aun así entra un duplicado y
la reconstrucción falla, el script **restaura el índice anterior** y te lo dice,
en vez de dejar la colección sin ninguno.

Si ya hay direcciones repetidas antes de empezar, **no borra nada**: las lista y
se detiene para que decidas qué cuenta conserva cada dirección.

## Límite de peticiones en las rutas anónimas

`/apiv1/users/login` y `/apiv1/users/signup` son las dos rutas que un cliente
sin credenciales puede llamar, y cada llamada paga un bcrypt de coste 10. El
trabajo constante que hace `login` acota el coste de **un** intento, no el
número de intentos: sin un límite, una lista de contraseñas se podía recorrer a
la velocidad a la que el proceso fuese capaz de hashear.

Ahora hay un presupuesto por IP (`express-rate-limit`):

| Ruta | Ventana | Intentos | Notas |
|------|---------|----------|-------|
| `/apiv1/users/login` | 15 min | 10 | sólo cuentan los intentos fallidos |
| `/apiv1/users/signup` | 1 h | 20 | |

Al agotarse se devuelve `429` con el mismo formato de error que el resto de la
API. El contador es por IP y vive en memoria del proceso principal de
`bin/www`, que lo comparte con todos sus workers por el canal IPC del cluster
(`@express-rate-limit/cluster-memory-store`). Antes cada worker llevaba su
propia cuenta y el reparto es round-robin por conexión, así que el límite real
era 10 × número de CPU: bastaba con abrir una conexión nueva por intento. Aun
así:

- Detrás de un proxy hay que poner `TRUST_PROXY_HOPS` al número de proxies que
  hay delante (`TRUST_PROXY_HOPS=1` para uno). Sin eso Express toma como IP la
  del proxy, y como el contador es por IP el presupuesto deja de ser por cliente
  y pasa a ser uno solo para todo el mundo: diez fallos de cualquiera dejan sin
  poder entrar al resto, y al atacante no se le frena, porque sus intentos ya
  caían todos en esa misma clave.

  Es un número y no `true` a propósito: `trust proxy: true` se fía de toda la
  cadena `X-Forwarded-For`, así que un cliente puede anteponer la dirección que
  quiera y estrenar contador en cada petición. El número cuenta saltos hacia
  atrás desde el socket, de modo que solo se usan las direcciones que han
  añadido los propios proxies.

  El valor tiene que ser un entero no negativo **entero**: con cualquier otra
  cosa la app se niega a arrancar, igual que sin `JWT_SECRET`. Aceptarlo a
  medias convertía una errata en una mala configuración silenciosa -`10oops`
  se fiaba de diez saltos en vez de uno, con lo que una entrada de
  `X-Forwarded-For` puesta por el cliente pasaba a ser la clave del contador;
  `1.5` se quedaba en 1; y `foo` dejaba el ajuste apagado-. Vacío o sin definir
  sigue significando "sin proxy".
- Con varias instancias (varias máquinas o contenedores), cada una lleva su
  propia cuenta; para un límite real compartido entre ellas hace falta un store
  externo (Redis). Lo mismo si los workers los crea otro gestor (PM2 en modo
  cluster): sin el primario de `bin/www` cada worker vuelve a contar por su
  cuenta.
- Si el proceso principal no contesta a un worker en un segundo (parado o
  saturado), ese `login` o `signup` se rechaza con `500` en vez de pasar sin
  contar: el límite falla cerrado.
- No es un bloqueo por cuenta: frena la fuerza bruta desde un origen, no una
  distribuida.

## Pruebas de filtros de anuncios

Ejecuta `npm test` con una versión de Node.js compatible con `engines.node`. Las pruebas usan HTTP en loopback
y autenticación real, sustituyendo únicamente la consulta del modelo; no
conectan a MongoDB ni inicializan datos. Los precios deben ser números decimales
finitos completos; `limit` y `skip`, enteros seguros. Se rechazan parámetros
repetidos, objetos, valores parciales y paginación fraccionaria con HTTP 400.
