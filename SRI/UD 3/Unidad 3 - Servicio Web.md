En las unidades anteriores hemos construido los cimientos invisibles de cualquier infraestructura de red: primero automatizamos la asignación de parámetros con **DHCP** y después conseguimos traducir nombres de dominio a direcciones IP mediante **DNS**; ahora llega el momento de dar sentido a todo ese engranaje desplegando el servicio de capa de aplicación más determinante de Internet: el **servicio web**. En el panorama tecnológico y empresarial actual, prácticamente toda la actividad digital —desde portales corporativos y comercios electrónicos hasta aplicaciones en la nube (SaaS), intranets y APIs de microservicios— circula sobre el protocolo **HTTP/HTTPS**. Por ello, dominar sus fundamentos resulta una competencia esencial para cualquier futuro administrador de sistemas: es la base técnica que garantiza servicios rápidos, estables y seguros, y el paso previo imprescindible para abordar arquitecturas profesionales de cifrado, proxy inverso y alta disponibilidad.
## 1. Fundamentos Web y Protocolo HTTP

### 1.1. La arquitectura Cliente-Servidor en la Web

La **World Wide Web (WWW)** funciona bajo un modelo **cliente-servidor** sobre la pila TCP/IP. Cuando un usuario introduce una dirección en el navegador y pulsa _Enter_, se desencadena una secuencia coordinada de protocolos de red —algunos ya administrados en unidades anteriores— antes de ver un solo píxel en pantalla:

1. **Resolución de nombres (DNS):** El cliente consulta a su servidor DNS para traducir el nombre de dominio en una dirección IP.
    
2. **Establecimiento de conexión (TCP):** El cliente abre una conexión fiable contra el puerto de escucha del servidor web.
    
3. **Negociación de cifrado (TLS, solo en HTTPS):** Cliente y servidor intercambian certificados digitales y acuerdan las claves simétricas de sesión.
    
4. **Intercambio HTTP:** El cliente envía una **petición HTTP** solicitando un recurso concreto y el servidor devuelve una **respuesta HTTP** con un código de estado, cabeceras y, si procede, el contenido (HTML, imagen, JSON, etc.).
    
5. **Renderizado y peticiones secundarias:** El navegador interpreta el HTML y lanza nuevas peticiones HTTP para descargar cada recurso enlazado (hojas de estilo CSS, scripts JS, fuentes e imágenes).

![](Pasted%20image%2020261127144243.png)

### 1.2. El Cliente Web: más allá del navegador

Un **cliente web** es cualquier software capaz de construir peticiones HTTP y procesar las respuestas del servidor. Aunque el usuario final piensa únicamente en navegadores gráficos, un administrador de sistemas trabaja habitualmente con varios tipos:

- **Navegadores gráficos** (Firefox, Chrome, Edge...): Además de emitir peticiones HTTP, incorporan un motor de renderizado, un motor JavaScript, gestión de **caché local**, almacén de **cookies** y **Herramientas de Desarrollo** imprescindibles para diagnosticar fallos.
    
- **Clientes de línea de comandos** (`curl`, `wget`): Fundamentales en servidores Linux sin interfaz gráfica. Permiten inspeccionar cabeceras crudas, simular métodos (`POST`, `HEAD`), forzar cabeceras `Host` antes de cambiar registros DNS o automatizar comprobaciones en scripts.
    
- **Herramientas de prueba de APIs y bots**: Postman, Insomnia, rastreadores de buscadores o sondas de monitorización como Prometheus/Nagios.

### 1.3. El Servidor Web y la arquitectura de Nginx

Un **servidor web** permanece a la escucha en un puerto de red esperando peticiones HTTP para localizar y devolver recursos. Según cómo se genere la respuesta, distinguimos dos tipos de contenido:

| **Tipo de contenido** | **Cómo se genera**                                                                                | **Ejemplos**                                    | **Papel de Nginx**                                                           |
| --------------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------------------- | ---------------------------------------------------------------------------- |
| **Estático**          | El archivo ya existe en disco y se entrega tal cual al cliente.                                   | `.html`, `.css`, `.js`, imágenes, PDFs, vídeos. | Lo sirve directamente desde el sistema de archivos con altísimo rendimiento. |
| **Dinámico**          | Se genera al vuelo ejecutando código en el servidor (consultando bases de datos, sesiones, etc.). | PHP, Python, Node.js, Java.                     | Actúa como intermediario delegando la ejecución a un procesador externo.     |

**¿Por qué Nginx? Modelo orientado a procesos vs. orientado a eventos**

Históricamente, los servidores web clásicos creaban un **proceso o hilo por cada conexión simultánea**. Cuando un servidor recibía miles de peticiones concurrentes, el consumo de memoria RAM y los cambios de contexto de la CPU degradaban el rendimiento.

**Nginx** nació precisamente para resolver este cuello de botella mediante una arquitectura **asíncrona y orientada a eventos**:

- **Proceso Maestro:** Se ejecuta como `root`, lee y valida los archivos de configuración, abre los puertos privilegiados (`80`/`443`) y gestiona el ciclo de vida de los procesos trabajadores. Permite recargar la configuración (`reload`) sin cortar conexiones activas.
    
- **Procesos Trabajadores:** Se ejecutan con un usuario sin privilegios (`www-data` en Ubuntu/Debian). Normalmente se lanza un _worker_ por núcleo de CPU. Cada _worker_ utiliza un bucle de eventos no bloqueante (`epoll` en Linux) capaz de atender **miles de conexiones simultáneas** con un consumo mínimo y predecible de RAM.

  ![](Pasted%20image%2020261127145020.png)

>[!NOTE] Nota 
>Hoy en día Nginx y Apache HTTP Server lideran el ecosistema web, junto con soluciones en la nube como Cloudflare, LiteSpeed o Caddy. Además de servidor web puro, Nginx es el estándar de facto como proxy inverso y balanceador de carga, roles que desplegaremos en la UD6.

### 1.4. Anatomía de una URI y una URL

Para localizar un recurso en la Web se utilizan identificadores estandarizados:

- **URI (_Uniform Resource Identifier_):** Cadena que identifica de forma única un recurso.
    
- **URL (_Uniform Resource Locator_):** Tipo de URI que, además de identificar el recurso, indica **dónde está y qué protocolo usar para acceder a él**.

Ejemplo completo de una URL:

```Plaintext
https://www.empresa.local:8443/productos/catalogo.html?categoria=redes&orden=asc#ofertas
```

|**N.º**|**Componente**|**Ejemplo**|**Función técnica**|
|---|---|---|---|
|**1**|**Esquema (Protocolo)**|`https`|Define el protocolo de aplicación (`http`, `https`, `ftp`, etc.).|
|**2**|**Host (Autoridad)**|`www.empresa.local`|Nombre de dominio (a resolver por DNS) o dirección IP del servidor.|
|**3**|**Puerto**|`:8443`|Opcional. Si se omite, el navegador asume el puerto por defecto del esquema (`80` en HTTP, `443` en HTTPS).|
|**4**|**Ruta (_Path_)**|`/productos/catalogo.html`|Ubicación lógica del recurso dentro del servidor. Nginx la mapea a un directorio físico o a una regla `location`.|
|**5**|**Cadena de consulta (_Query String_)**|`?categoria=redes&orden=asc`|Pares `clave=valor` separados por `&` que envían parámetros al servidor (común en búsquedas y filtros).|
|**6**|**Fragmento (_Anchor_)**|`#ofertas`|Referencia interna a una sección del documento. **Importante:** el navegador nunca envía el fragmento al servidor en la petición HTTP.|

Las URL solo admiten un subconjunto limitado de caracteres ASCII. Los espacios y caracteres especiales se codifican en hexadecimal precedidos de `%` (por ejemplo, un espacio pasa a `%20` y una `ñ` en UTF-8 a `%C3%B1`).


### 1.5. Características fundamentales del protocolo HTTP

**HTTP (_Hypertext Transfer Protocol_)** es un protocolo de la **capa de aplicación** (capa 7 OSI / capa de aplicación TCP/IP) que define el formato y las reglas de intercambio entre cliente y servidor:

1. **Basado en el esquema Petición-Respuesta:** Siempre inicia la comunicación el cliente; el servidor nunca envía datos por iniciativa propia en HTTP estándar.
    
2. **Protocolo sin estado:** El servidor no recuerda nada de peticiones anteriores. Cada petición es independiente y debe contener toda la información necesaria para ser atendida. Para simular "sesiones" (como un carrito de compra o un usuario autenticado), se recurre a mecanismos externos sobre cabeceras HTTP como **Cookies** o **Tokens**.
    
3. **Legible en texto plano:** Por lo general, las peticiones y cabeceras son texto ASCII legible por humanos. Por ello, en HTTP sin cifrar, cualquiera en la misma red puede capturar contraseñas con un _sniffer_ como Wireshark.
    
4. **Conexiones persistentes:** En HTTP/1.0 se abría y cerraba una conexión TCP nueva por cada archivo (muy lento). Desde HTTP/1.1 las conexiones son persistentes por defecto, reutilizando el mismo túnel TCP para descargar HTML, CSS e imágenes secuencialmente.


**Estructura de los mensajes HTTP**

Tanto las peticiones como las respuestas en HTTP/1.1 comparten exactamente la misma anatomía de cuatro partes. Un detalle sintáctico crítico: **las cabeceras y el cuerpo están separados obligatoriamente por una línea en blanco** (`\r\n`, retorno de carro + salto de línea).

**Petición HTTP (_HTTP Request_)**

```HTTP
GET /apuntes/index.html HTTP/1.1
Host: intranet.asir.local
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64)
Accept: text/html,application/xhtml+xml
Accept-Language: es-ES,es;q=0.9
Connection: keep-alive

```

1. **Línea de petición (_Request Line_):** `MÉTODO + URI + VERSIÓN` (`GET /apuntes/index.html HTTP/1.1`).
    
2. **Cabeceras (_Headers_):** Pares `Nombre: Valor` que aportan metadatos (dominio destino, navegador, formatos aceptados, cookies).
    
3. **Línea en blanco:** Marca el fin de las cabeceras.
    
4. **Cuerpo (_Body_, opcional):** Presente en métodos que envían datos al servidor (como formularios o JSON en un `POST` o `PUT`). En `GET` suele ir vacío.

**Respuesta HTTP (_HTTP Response_)**

```HTTP
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Mon, 30 Nov 2026 09:15:22 GMT
Content-Type: text/html; charset=UTF-8
Content-Length: 92
Last-Modified: Mon, 30 Nov 2026 08:00:00 GMT
Connection: keep-alive

<!DOCTYPE html>
<html>
  <body><h1>Bienvenido a Nginx en 2º ASIR</h1></body>
</html>
```

1. **Línea de estado (_Status Line_):** `VERSIÓN + CÓDIGO + MENSAJE` (`HTTP/1.1 200 OK`).
    
2. **Cabeceras de respuesta:** Metadatos sobre el servidor, fecha, tipo MIME del recurso, tamaño en bytes o directivas de caché.
    
3. **Línea en blanco:** Separa cabeceras del contenido.
    
4. **Cuerpo (_Body_):** El recurso solicitado (HTML, imagen binaria, JSON, etc.).

**Métodos HTTP**

El **método** indica la acción que el cliente desea realizar sobre el recurso indicado en la URL. Dos propiedades clave para administradores son:

- **Seguro (_Safe_):** No modifica el estado del servidor (solo lectura).
    
- **Idempotente:** Ejecutar la misma petición 1 vez o 10 veces produce el mismo estado final en el servidor.

|**Método**|**Propósito**|**¿Lleva cuerpo?**|**Seguro**|**Idempotente**|**Uso habitual**|
|---|---|---|---|---|---|
|**`GET`**|Solicitar la representación de un recurso.|No|Sí|Sí|Cargar páginas web, imágenes, consultas.|
|**`HEAD`**|Igual que `GET`, pero solicita **solo las cabeceras**, sin cuerpo.|No|Sí|Sí|Comprobar si un recurso existe, su tamaño o si ha cambiado sin descargarlo (`curl -I`).|
|**`POST`**|Enviar datos para crear un recurso o procesar una acción.|Sí|No|No|Envío de formularios, inicio de sesión, subida de ficheros.|
|**`PUT`**|Crear o **reemplazar completamente** un recurso en una URI concreta.|Sí|No|Sí|Actualización completa de registros en APIs REST.|
|**`PATCH`**|Aplicar una modificación parcial a un recurso.|Sí|No|No|Actualizar solo un campo (p. ej., cambiar solo el email de un usuario).|
|**`DELETE`**|Eliminar el recurso indicado.|Opcional|No|Sí|Borrado de recursos en APIs REST.|
|**`OPTIONS`**|Consultar qué métodos y políticas permite el servidor para esa URL.|No|Sí|Sí|Comprobaciones _preflight_ de CORS en navegadores.|

**Cabeceras HTTP esenciales para un administrador**

Las cabeceras controlan gran parte del comportamiento del servidor web. Estas son las más importantes que encontraremos al administrar y depurar Nginx:

|**Categoría**|**Cabecera**|**Función y relevancia en administración**|
|---|---|---|
|**Petición**|**`Host`**|**Obligatoria en HTTP/1.1.** Indica el dominio al que quiere acceder el cliente. Es la clave que permite alojar decenas de webs distintas en una sola IP (_Server Blocks_ / _Virtual Hosts_).|
|**Petición**|`User-Agent`|Identifica el software cliente (navegador, SO o `curl`). Muy útil en logs para detectar bots o tráfico anómalo.|
|**Petición**|`Accept` / `Accept-Encoding`|Indica los formatos MIME y algoritmos de compresión (`gzip`, `br`) que entiende el cliente.|
|**Petición**|`Authorization`|Transporta las credenciales cuando un recurso requiere autenticación (p. ej., autenticación básica HTTP en el Bloque 5).|
|**Petición**|`Cookie`|Devuelve al servidor las cookies previamente almacenadas para mantener la sesión.|
|**Respuesta**|**`Server`**|Muestra el software y versión del servidor (`nginx/1.24.0 (Ubuntu)`). Por seguridad (_hardening_), suele ocultarse la versión (`server_tokens off;`).|
|**Respuesta**|**`Content-Type`**|Define el **tipo MIME** del cuerpo (`text/html`, `image/png`, `application/json`) para que el navegador sepa cómo interpretarlo.|
|**Respuesta**|`Content-Length`|Tamaño exacto del cuerpo en bytes.|
|**Respuesta**|**`Location`**|URL de destino en respuestas de redirección (`301`/`302`), por ejemplo para redirigir de HTTP a HTTPS.|
|**Respuesta**|`Cache-Control` / `ETag`|Controlan cuánto tiempo puede guardar el navegador un recurso en caché y permiten validar si ha cambiado (`304 Not Modified`).|
|**Respuesta**|`Set-Cookie`|Ordena al navegador almacenar una cookie con atributos de seguridad (`HttpOnly`, `Secure`, `SameSite`).|

**Códigos de estado HTTP**

Los códigos de estado son números de 3 dígitos agrupados en **5 familias**. Saber leerlos de memoria es esencial para interpretar el `access.log` de Nginx y resolver incidencias:

|**Familia**|**Significado**|**Códigos críticos para ASIR**|
|---|---|---|
|**1xx**|**Informativos**|`100 Continue` · `101 Switching Protocols` (p. ej., cambio a WebSockets).|
|**2xx**|**Éxito**|**`200 OK`** (petición correcta) · `201 Created` (recurso creado tras `POST`) · `204 No Content`.|
|**3xx**|**Redirección**|**`301 Moved Permanently`** (redirección permanente, muy usada para forzar HTTPS) · **`302 Found`** (redirección temporal) · **`304 Not Modified`** (el recurso no ha cambiado; el cliente usa su caché local).|
|**4xx**|**Error del cliente**|**`400 Bad Request`** (petición mal formada) · **`401 Unauthorized`** (falta autenticación válida) · **`403 Forbidden`** (autenticado o no, acceso prohibido: típico fallo de permisos en Linux o `autoindex off`) · **`404 Not Found`** (recurso inexistente o ruta `root` errónea) · `405 Method Not Allowed`.|
|**5xx**|**Error del servidor**|**`500 Internal Server Error`** (fallo interno o error en aplicación/configuración) · **`502 Bad Gateway`** (Nginx como proxy inverso no recibe respuesta válida del servidor _backend_) · **`503 Service Unavailable`** (servidor sobrecargado o en mantenimiento) · **`504 Gateway Timeout`** (el _backend_ tardó demasiado en responder).|


**Evolución del protocolo: de HTTP/1.0 a HTTP/3**

El protocolo HTTP ha evolucionado para reducir la latencia y adaptarse a páginas modernas con decenas de recursos simultáneos:

|**Versión**|**Año**|**Transporte**|**Formato**|**Mejoras clave y limitaciones**|
|---|---|---|---|---|
|**HTTP/1.0**|1996|TCP|Texto plano|Una conexión TCP nueva por cada recurso. Sin cabecera `Host` obligatoria.|
|**HTTP/1.1**|1997|TCP|Texto plano|Conexiones persistentes (_Keep-Alive_), cabecera `Host` obligatoria (permite _Virtual Hosting_) y caché avanzada. Sufre bloqueo de cabecera (_Head-of-Line Blocking_) a nivel HTTP.|
|**HTTP/2**|2015|TCP (+TLS en navegadores)|**Binario**|**Multiplexación** (múltiples peticiones y respuestas simultáneas en una sola conexión TCP) y compresión de cabeceras (**HPACK**). Sigue sufriendo _Head-of-Line Blocking_ en la capa TCP si se pierde un paquete.|
|**HTTP/3**|2022|**UDP (QUIC)**|**Binario**|Sustituye TCP por **QUIC** sobre UDP con **TLS 1.3 integrado**. Elimina el bloqueo por pérdida de paquetes entre flujos independientes y acelera el establecimiento de conexión (ideal en redes móviles).|

## 2. Instalación y anatomía de Nginx

### 2.1. Instalación de Nginx en Ubuntu Server

En Ubuntu Server, Nginx está disponible directamente en los repositorios oficiales. El procedimiento de instalación sigue el flujo estándar de administración de paquetes con `apt`:

```Bash
# 1. Actualizar el índice de paquetes
sudo apt update

# 2. Instalar Nginx
sudo apt install -y nginx

# 3. Comprobar la versión instalada
nginx -v
```

Al finalizar la instalación, Ubuntu habilita y arranca automáticamente el servicio `nginx.service` mediante **systemd**.

**Ajuste del cortafuegos (UFW)**

Si el servidor tiene activo el cortafuegos `ufw`, es necesario permitir el tráfico web. Al instalarse, Nginx registra tres perfiles predefinidos en UFW:

|**Perfil UFW**|**Puertos abiertos**|**Cuándo usarlo**|
|---|---|---|
|`Nginx HTTP`|`80/TCP`|Entornos de laboratorio o tráfico solo HTTP (UD5).|
|`Nginx HTTPS`|`443/TCP`|Servidores que solo atienden tráfico cifrado.|
|`Nginx Full`|`80/TCP` y `443/TCP`|Servidores en producción con redirección HTTP → HTTPS (UD6).|

```Bash
# Listar perfiles disponibles y permitir HTTP
sudo ufw app list
sudo ufw allow 'Nginx HTTP'
sudo ufw status
```

### 2.2. Gestión del servicio y comprobación de puertos

Como administradores, debemos dominar el ciclo de vida del demonio `nginx` con `systemctl`. En entornos de producción, **la diferencia entre `reload` y `restart` es crítica**:

|**Comando**|**Efecto sobre el servicio**|**¿Corta conexiones activas?**|**Uso habitual**|
|---|---|---|---|
|`sudo systemctl status nginx`|Muestra estado, PID del _Master_ y los _Workers_, y últimas líneas de log.|No|Diagnóstico rápido.|
|`sudo systemctl start nginx`|Arranca el servicio si está detenido.|—|Arranque manual.|
|`sudo systemctl stop nginx`|Detiene el servicio por completo.|Sí|Mantenimiento o parada.|
|**`sudo systemctl reload nginx`**|**Recarga la configuración** lanzando nuevos _workers_ y cerrando los antiguos cuando terminan sus peticiones.|**No**|**Siempre tras editar ficheros de configuración.**|
|`sudo systemctl restart nginx`|Detiene y vuelve a arrancar el proceso maestro y todos los _workers_.|Sí|Cambios profundos o bloqueo del servicio.|
|`sudo systemctl enable nginx`|Habilita el arranque automático al iniciar el sistema.|No|Garantizar persistencia tras reinicio.|

**Regla de oro antes de recargar: `sudo nginx -t`**

Antes de ejecutar un `reload` o `restart`, **siempre** debemos validar la sintaxis de todos los archivos de configuración. Si falta un punto y coma (`;`) o una llave (`}`), `nginx -t` nos indicará exactamente el archivo y el número de línea del error sin tumbar el servicio en producción:

```Bash
sudo nginx -t
```

Salida esperada cuando todo es correcto:

```Plaintext
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### Verificación de puertos a la escucha con `ss`

Para confirmar que Nginx está realmente escuchando en el puerto `80/TCP` (y detectar conflictos si otro servicio como Apache ya ocupa ese puerto), utilizamos `ss` (_Socket Statistics_):

```Bash
sudo ss -tlnp | grep nginx
```

- **`-t`**: Solo sockets TCP.
- **`-l`**: Solo sockets en estado de escucha (_LISTEN_).
- **`-n`**: Muestra puertos numéricos (`80`) en lugar de nombres (`http`).
- **`-p`**: Muestra el proceso y PID propietario del socket (requiere `sudo`).


Salida típica:

```Plaintext
LISTEN 0 511 0.0.0.0:80 0.0.0.0:* users:(("nginx",pid=1421,fd=6),("nginx",pid=1420,fd=6))
LISTEN 0 511 [::]:80    [::]:*    users:(("nginx",pid=1421,fd=7),("nginx",pid=1420,fd=7))
```

- `0.0.0.0:80` indica que escucha en **todas las interfaces IPv4** del servidor.
    
- `[::]:80` indica que escucha en **todas las interfaces IPv6**.


### 2.3. Estructura de directorios de Nginx y raíz web

En sistemas basados en Debian/Ubuntu, Nginx organiza su configuración de forma modular dentro de `/etc/nginx/`, mientras que el contenido web se sirve por defecto desde `/var/www/html/`.

|**Ruta**|**Función principal**|
|---|---|
|**`/etc/nginx/nginx.conf`**|**Archivo principal de configuración.** Define parámetros globales (_worker processes_, usuario `www-data`, logs por defecto) e incluye el resto de directorios mediante la directiva `include`.|
|**`/etc/nginx/sites-available/`**|Almacena los archivos de configuración de todos los sitios virtuales (_Server Blocks_) disponibles, estén activos o no. Incluye el sitio por defecto `default`.|
|**`/etc/nginx/sites-enabled/`**|Contiene **enlaces simbólicos** (`ln -s`) hacia los archivos de `sites-available/` que queremos mantener activos. Nginx solo carga lo que está aquí.|
|**`/etc/nginx/conf.d/`**|Directorio alternativo para configuraciones adicionales (archivos `*.conf`) que se cargan automáticamente dentro del bloque `http`. Muy usado en despliegues con Docker o distribuciones Red Hat/CentOS.|
|**`/etc/nginx/modules-enabled/`**|Enlaces simbólicos a los archivos `.conf` que cargan **módulos dinámicos** (`load_module`). Lo trabajaremos a fondo en el Bloque 3.|
|**`/etc/nginx/mime.types`**|Mapa que relaciona extensiones de archivo (`.html`, `.css`, `.png`, `.pdf`) con su cabecera `Content-Type` (tipo MIME).|
|**`/var/www/html/`**|**Raíz web por defecto** (_Document Root_) donde se alojan los archivos estáticos que entrega el sitio `default`.|
|**`/var/log/nginx/`**|Directorio de registros del servicio (`access.log` y `error.log`).|

![](Pasted%20image%2020261202084450.png)


**Permisos y usuario `www-data`**

Los procesos *worker* de Nginx se ejecutan como el usuario sin privilegios **`www-data`** (grupo `www-data`). Por tanto:
* Para servir un archivo, `www-data` necesita permiso de **lectura (`r`)** sobre el archivo y de **ejecución/paso (`x`)** sobre todos los directorios padres hasta llegar a él.
* Si un archivo o carpeta dentro de `/var/www/` no tiene permisos adecuados para `www-data`, Nginx devolverá un error **`403 Forbidden`**.

Cada vez que creemos una carpeta nueva para alojar una web, aplicaremos el propietario y los permisos estándar de lectura/ejecución:

```bash
# Asignar propietario y grupo al usuario del servidor web
sudo chown -R www-data:www-data /var/www/tu_sitio/html

# Asegurar permisos de lectura y paso (755: rwxr-xr-x)
sudo chmod -R 755 /var/www/tu_sitio
```

### 2.4. Jerarquía de bloques: `http`, `server` y `location`

La configuración de Nginx se estructura en **directivas simples** (terminadas siempre en punto y coma `;`) y **directivas de bloque** (delimitadas por llaves `{ ... }`), también llamadas **contextos**.

Los contextos siguen una jerarquía estricta de herencia: una directiva definida en un bloque superior se hereda en los inferiores, salvo que se sobrescriba.


```Nginx
# Contexto MAIN (en /etc/nginx/nginx.conf)
user www-data;
worker_processes auto;

events {
    worker_connections 768;
}

http {
    # Configuración global para todo el tráfico HTTP
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # Carga los Server Blocks activos
    include /etc/nginx/sites-enabled/*;

    # Ejemplo de bloque SERVER (habitualmente en sites-available/default)
    server {
        listen 80 default_server;
        server_name _;

        root /var/www/html;
        index index.html index.htm;

        # Bloques LOCATION: reglas específicas según la ruta URL solicitada
        location / {
            try_files $uri $uri/ =404;
        }

        location /descargas {
            autoindex on;
        }
    }
}
```

| **Contexto**   | **Ámbito de aplicación**                                                                                                       | **Equivalente conceptual**               |     |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------- | --- |
| **`main`**     | Todo el proceso de Nginx (usuario, número de _workers_, PID).                                                                  | Configuración global del demonio.        |     |
| **`events`**   | Gestión de conexiones de red por cada _worker_.                                                                                | Motor de concurrencia (`epoll`).         |     |
| **`http`**     | Todo el tráfico web (tipos MIME, compresión Gzip, formato de logs).                                                            | Configuración general del servicio HTTP. |     |
| **`server`**   | Define un **sitio virtual** (_Server Block_) concreto, diferenciado por puerto (`listen`) o nombre de dominio (`server_name`). | Un _Virtual Host_ en Apache.             |     |
| **`location`** | Aplica reglas específicas a una **ruta (URI)** dentro de un `server` (p. ej., `/`, `/imagenes`, `/privado`).                   | Un bloque `<Directory>` o `<Location>`.  |     |

![](Pasted%20image%2020261202084653.png)

### 2.5. Directivas base imprescindibles

Dentro de un bloque `server` y sus bloques `location`, estas son las seis directivas fundamentales que debemos dominar desde el primer día:

|**Directiva**|**Contexto habitual**|**Sintaxis de ejemplo**|**Qué hace**|
|---|---|---|---|
|**`listen`**|`server`|`listen 80 default_server;`|Indica la IP y/o puerto TCP donde escucha el sitio. `default_server` marca qué sitio responde si el `Host` no coincide con ningún otro.|
|**`root`**|`server`, `location`|`root /var/www/html;`|Define la carpeta base del sistema de archivos donde Nginx busca los recursos. Nginx **concatena** la URI al final de `root`.|
|**`index`**|`http`, `server`, `location`|`index index.html index.htm;`|Lista ordenada de archivos por defecto que Nginx busca cuando el cliente solicita un directorio (p. ej., `/`).|
|**`try_files`**|`location`|`try_files $uri $uri/ =404;`|Comprueba en orden si existe el archivo exacto (`$uri`), si existe como directorio (`$uri/`) y, si falla todo, devuelve el código `404`.|
|**`error_page`**|`http`, `server`, `location`|`error_page 404 /404.html;`|Permite mostrar una página HTML personalizada en lugar de la página de error genérica de Nginx cuando ocurre un código `4xx` o `5xx`.|
|**`autoindex`**|`server`, `location`|`autoindex on;`|Si está en `on` y un directorio no tiene archivo `index`, Nginx genera automáticamente un **listado navegable** de sus archivos. Por seguridad viene en `off` por defecto (devuelve `403 Forbidden`).|

**Cómo resuelve Nginx una petición con `root` y `try_files`**

Si un cliente pide `[http://192.168.10.10/docs/manual.pdf](http://192.168.10.10/docs/manual.pdf)` y tenemos `root /var/www/html;`:

1. Nginx construye la ruta física: `/var/www/html` + `/docs/manual.pdf` = `/var/www/html/docs/manual.pdf`.
    
2. Evalúa `try_files $uri $uri/ =404;`:
    
    - ¿Existe el archivo `/var/www/html/docs/manual.pdf`? → Sí: lo entrega con **`200 OK`**.
        
    - Si no existe como archivo, ¿es un directorio con un `index.html` dentro? → Si existe, entrega el índice; si es un directorio sin índice y `autoindex off;`, devuelve **`403 Forbidden`**.
        
    - Si no existe ni como archivo ni como directorio → devuelve **`404 Not Found`**.
        

### 2.6. Regla práctica de seguridad inicial: `server_tokens`

Por defecto, Nginx muestra su número de versión exacto en la cabecera `Server` y en las páginas de error (`nginx/1.24.0 (Ubuntu)`), lo cual facilita a un atacante buscar vulnerabilidades conocidas de esa versión.

En `/etc/nginx/nginx.conf`, dentro del bloque `http`, basta con descomentar:

```Nginx
server_tokens off;
```

Tras recargar (`sudo systemctl reload nginx`), la cabecera pasará a mostrar únicamente `Server: nginx`.

## 3. Ampliación de funcionalidades mediante módulos

### 3.1. La arquitectura modular de Nginx: estáticos vs. dinámicos

Al igual que otros servidores web, Nginx cuenta con un núcleo ligero al que se le añaden capacidades mediante **módulos** (compresión Gzip, proxy inverso, cifrado TLS, listados avanzados, monitorización, etc.).

En Nginx existen **dos tipos de módulos**:

1. **Módulos Estáticos:**
   * **Integración:** Vienen compilados directamente dentro del propio binario principal `/usr/sbin/nginx`.
   * **Activación:** Están siempre disponibles desde el primer momento; para utilizarlos basta con escribir sus directivas en los archivos de configuración.
   * **Desactivación:** No se pueden eliminar ni desinstalar de forma independiente sin volver a compilar Nginx desde el código fuente.
   * **Ejemplos habituales:** `ngx_http_core_module`, `ngx_http_gzip_module` y `ngx_http_stub_status_module`.

1. **Módulos Dinámicos:**
   * **Integración:** Se compilan por separado como librerías compartidas externas (archivos **`.so`** ubicados en `/usr/lib/nginx/modules/`).
   * **Activación:** Se cargan en memoria al arrancar Nginx mediante la directiva **`load_module`** dentro del contexto `main`.
   * **Desactivación:** Se pueden instalar, habilitar o desactivar en cualquier momento con `apt` o simplemente retirando su enlace simbólico en `/etc/nginx/modules-enabled/`.
   * **Ejemplos habituales:** `libnginx-mod-http-fancyindex`, `libnginx-mod-http-headers-more-filter` y `libnginx-mod-http-geoip2`.

> **Regla importante:** La directiva `load_module` **solo puede colocarse en el contexto `main`** (al principio de `/etc/nginx/nginx.conf`, fuera de `events` y de `http`). En Ubuntu, esto se gestiona automáticamente gracias a la línea `include /etc/nginx/modules-enabled/*.conf;` que ya viene al inicio de `nginx.conf`.

![](Pasted%20image%2020261207102102.png)
### 3.2. Inspección de módulos instalados (`nginx -V` y `modules-enabled`)

Antes de instalar nada, un administrador debe saber qué módulos tiene ya disponibles su servidor.

1. **Comprobar módulos compilados con `nginx -V`**

A diferencia de `nginx -v` (en minúscula, que solo muestra la versión), **`nginx -V`** (en mayúscula) imprime todos los parámetros de compilación del binario:

```Bash
nginx -V
```

En la salida distinguiremos dos tipos de banderas:

- **`--with-http_stub_status_module`**: Módulo **estático** integrado en el binario.
    
- **`--with-http_image_filter_module=dynamic`**: Módulo compilado como **dinámico**.

Para comprobar rápidamente si un módulo concreto está disponible sin leer todo el bloque de texto, filtramos con `grep` (redirigiendo `stderr` con `2>&1`, ya que `nginx -V` escribe en la salida de error estándar):

```Bash
nginx -V 2>&1 | grep -o 'with-[a-z0-9_=-]*'
```

2. **Comprobar módulos dinámicos activos en Ubuntu**

En Ubuntu Server, los módulos dinámicos instalados mediante `apt` crean automáticamente un archivo `.conf` en `/usr/share/nginx/modules-available/` y un enlace simbólico en `/etc/nginx/modules-enabled/`:

```Bash
# Listar los módulos dinámicos actualmente cargados
ls -la /etc/nginx/modules-enabled/

# Ver el contenido de un archivo de carga (ejemplo)
cat /etc/nginx/modules-enabled/50-mod-http-fancyindex.conf
```

El contenido de estos archivos es una única línea con la directiva `load_module`:

```Nginx
load_module modules/ngx_http_fancyindex_module.so;
```

### 3.3. Instalación y configuración de un módulo dinámico real

En Ubuntu podemos buscar todos los módulos dinámicos oficiales disponibles en los repositorios con:

```Bash
apt search libnginx-mod
```

### Caso práctico principal: `libnginx-mod-http-fancyindex`

En el Bloque 2 vimos que `autoindex on;` genera un listado de archivos muy básico y poco estético. El módulo dinámico **FancyIndex** amplía esa funcionalidad permitiendo generar índices de directorios modernos, ordenables por nombre/tamaño/fecha y personalizables con cabeceras y pies de página HTML/CSS.

**1. Instalación del módulo:**

```Bash
sudo apt update
sudo apt install -y libnginx-mod-http-fancyindex
```

Al terminar la instalación, `apt` crea el enlace simbólico en `/etc/nginx/modules-enabled/`. Solo falta comprobar que aparece y recargar Nginx:

```Bash
ls /etc/nginx/modules-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

**2. Configuración en un bloque `location`:**

En `/etc/nginx/sites-available/default` (sustituyendo o ampliando la carpeta `/apuntes` del Bloque 2):

```Nginx
location /apuntes {
    fancyindex on;                 # Activa el listado mejorado (sustituye a autoindex)
    fancyindex_exact_size off;     # Muestra tamaños legibles (KB, MB) en lugar de bytes
    fancyindex_localtime on;       # Usa la hora local del servidor
    fancyindex_default_sort name;  # Orden inicial por nombre
}
```

> **Alternativa muy usada en seguridad (_hardening_): `libnginx-mod-http-headers-more-filter`**
> 
> Mientras `server_tokens off;` oculta la versión pero sigue mostrando `Server: nginx`, el módulo dinámico `libnginx-mod-http-headers-more-filter` permite **eliminar o falsear por completo cualquier cabecera HTTP** de respuesta mediante directivas como `more_clear_headers Server;` o `more_set_headers "X-Servidor: ASIR-Lab";`.

### 3.4. Monitorización básica: el módulo `ngx_http_stub_status_module`

Para cumplir con las tareas de monitorización del servicio (**RA3.h**), Nginx incluye de serie (como módulo estático en Ubuntu) el módulo **`ngx_http_stub_status_module`**, que expone en tiempo real el estado de las conexiones y peticiones del servidor en una URL ligera de texto plano.

1. **Verificar que el módulo está disponible**

```Bash
nginx -V 2>&1 | grep -o with-http_stub_status_module
```

Si devuelve `with-http_stub_status_module`, está listo para usarse sin instalar paquetes adicionales.

2. **Activar el punto de monitorización**

Añadimos un bloque `location` dedicado dentro de nuestro bloque `server` (por ejemplo, en `/etc/nginx/sites-available/default`):

```Nginx
location /nginx_status {
    stub_status on;
    access_log off;        # Evita llenar el access.log con las consultas de monitorización
    allow 127.0.0.1;       # Permite consultar solo desde el propio servidor
    deny all;              # Bloquea el acceso externo (se profundizará en el Bloque 5)
}
```

> **Nota de seguridad:** Nunca debe dejarse `/nginx_status` abierto a todo Internet, ya que expone información operativa sobre la carga real del servidor. En el laboratorio podemos añadir una línea `allow <IP_CLIENTE>;` temporalmente si queremos verlo desde el navegador del equipo cliente.

3. **Interpretación de las métricas de `stub_status`**

Al consultar `curl [http://127.0.0.1/nginx_status](http://127.0.0.1/nginx_status)`, Nginx devuelve una salida con este formato:

```Plaintext
Active connections: 2
server accepts handled requests
 48 48 112
Reading: 0 Writing: 1 Waiting: 1
```

|**Métrica**|**Significado técnico**|**Qué nos indica como administradores**|
|---|---|---|
|**`Active connections`**|Número total de conexiones abiertas actualmente (incluyendo las _Keep-Alive_ en espera).|Carga concurrente en ese instante. Debe ser igual a `Reading + Writing + Waiting`.|
|**`accepts`**|Total acumulado de conexiones TCP aceptadas desde que arrancó Nginx.|Volumen histórico de conexiones entrantes.|
|**`handled`**|Total de conexiones gestionadas correctamente.|**Debe ser igual a `accepts`.** Si es menor, el servidor ha alcanzado algún límite (p. ej., `worker_connections`) y está rechazando clientes.|
|**`requests`**|Total de peticiones HTTP atendidas.|Suele ser mayor que `handled` gracias a las conexiones persistentes (_Keep-Alive_, varias peticiones por conexión).|
|**`Reading`**|Conexiones en las que Nginx está leyendo las cabeceras de la petición del cliente.|Valor alto sostenido puede indicar clientes lentos o un ataque tipo _Slowloris_.|
|**`Writing`**|Conexiones en las que Nginx está enviando la respuesta de vuelta al cliente.|Indica trabajo activo sirviendo archivos o esperando a un _backend_.|
|**`Waiting`**|Conexiones _Keep-Alive_ inactivas esperando una nueva petición del cliente.|Es normal que sea el valor más alto en un servidor sano con tráfico web.|

## 4. Sitios virtuales (_Server Blocks_) e integración con DNS

### 4.1. ¿Qué es el alojamiento virtual (_Virtual Hosting_)?

En producción resulta inviable dedicar un servidor físico o una máquina virtual distinta a cada página web. El **alojamiento virtual (_Virtual Hosting_)** permite que una única instancia de Nginx sirva múltiples sitios web totalmente independientes —con sus propios archivos, dominios, registros (_logs_) y reglas de seguridad— compartiendo el mismo sistema operativo y hardware.

Mientras que en Apache esta funcionalidad se denomina _Virtual Hosts_, en Nginx se configura mediante los bloques **`server { ... }`** independientes que ya conocemos llamados **Server Blocks**.
Existen tres formas de distinguir qué sitio web solicita el cliente:

| **Tipo de Virtual Hosting**         | **Criterio de diferenciación**    | **Ejemplo de acceso**                                          | **Uso habitual**                                                             |
| ----------------------------------- | --------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **Basado en nombre (_Name-based_)** | Cabecera HTTP `Host` (el dominio) | `http://intranet.asir.local`<br><br>`http://tienda.asir.local` | **Estándar actual.** Permite cientos de webs en una sola IP y puerto 80/443. |
| **Basado en IP (_IP-based_)**       | Dirección IP de destino           | `http://192.168.50.20`<br><br>`http://192.168.50.21`           | Entornos legacy o redes segmentadas con varias interfaces/IPs.               |
| **Basado en puerto (_Port-based_)** | Puerto TCP de destino             | `http://192.168.50.20:8080`<br><br>`http://192.168.50.20:8081` | Paneles internos, entornos de desarrollo o pruebas rápidas.                  |

### 4.2. Cómo decide Nginx qué sitio entregar

Cuando un navegador accede a `http://intranet.asir.local`, ocurren dos pasos consecutivos:

1. **Resolución DNS:** El cliente pregunta al servidor DNS qué IP corresponde a `intranet.asir.local` y recibe `192.168.50.20`.
    
2. **Petición HTTP con cabecera `Host`:** El cliente abre una conexión TCP contra `192.168.50.20:80` y envía obligatoriamente la cabecera `Host`:
    
    ```http
    GET / HTTP/1.1
    Host: intranet.asir.local
    User-Agent: Mozilla/5.0 ...
    ```

Nginx lee esa cabecera `Host` y la compara con la directiva **`server_name`** de todos los bloques `server` que escuchen en ese puerto, siguiendo este orden estricto de prioridad:

1. **Coincidencia exacta:** `server_name intranet.asir.local;`
    
2. **Comodín más largo al principio:** `server_name *.asir.local;`
    
3. **Comodín más largo al final:** `server_name intranet.*;`
    
4. **Primera expresión regular que coincida:** `server_name ~^web[0-9]+\.asir\.local$;`
    
5. **Sitio por defecto (`default_server`):** Si ningún `server_name` coincide (por ejemplo, al entrar directamente por IP), Nginx entrega el bloque marcado con `listen 80 default_server;` (o el primer bloque cargado alfabéticamente si ninguno lleva esa marca).

> **Buena práctica de _hardening_:** En producción, suele definirse un bloque `default_server` específico que devuelva `return 444;` (código interno de Nginx que cierra la conexión sin respuesta) para evitar que peticiones directas a la IP o a dominios mal apuntados acaben mostrando la web de otro cliente.

### 4.3. Creación y activación de _Server Blocks_ en Nginx

En sistemas Debian/Ubuntu, la administración limpia de sitios virtuales separa la **estructura de archivos web** (en `/var/www/`) de la **configuración** (en `/etc/nginx/sites-available/` y `/etc/nginx/sites-enabled/`).

Supongamos que queremos alojar dos sitios en el mismo servidor (`192.168.50.20`): `intranet.asir.local` y `tienda.asir.local`.

1. **Crear los directorios raíz (_Document Root_) y contenido inicial**

```Bash
sudo mkdir -p /var/www/intranet.asir.local/html
sudo mkdir -p /var/www/tienda.asir.local/html
```

Creamos una página de prueba distinta en cada sitio para verificar luego que Nginx discrimina correctamente:

```Bash
echo "<h1>Intranet Corporativa - 2º ASIR</h1>" | sudo tee /var/www/intranet.asir.local/html/index.html
echo "<h1>Tienda Online - 2º ASIR</h1>" | sudo tee /var/www/tienda.asir.local/html/index.html
```

Aplicamos el propietario y permisos estándar de forma recursiva:

```Bash
sudo chown -R www-data:www-data /var/www/intranet.asir.local /var/www/tienda.asir.local
sudo chmod -R 755 /var/www/intranet.asir.local /var/www/tienda.asir.local
```

2. **Definir cada _Server Block_ en `/etc/nginx/sites-available/`**

Cada sitio debe tener su propio archivo de configuración (nombrado como el dominio) y, como buena práctica, **sus propios archivos de registro (`access_log` y `error_log`)** para facilitar la auditoría y el diagnóstico de incidencias.

Archivo `/etc/nginx/sites-available/intranet.asir.local`:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name intranet.asir.local www.intranet.asir.local;

    root /var/www/intranet.asir.local/html;
    index index.html index.htm;

    access_log /var/log/nginx/intranet.access.log;
    error_log  /var/log/nginx/intranet.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Archivo `/etc/nginx/sites-available/tienda.asir.local`:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name tienda.asir.local www.tienda.asir.local;

    root /var/www/tienda.asir.local/html;
    index index.html index.htm;

    access_log /var/log/nginx/tienda.access.log;
    error_log  /var/log/nginx/tienda.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

> **Atención:** Solo **un** bloque `server` en todo Nginx puede llevar el parámetro `default_server` para un mismo par `IP:puerto`. Si lo duplicas en dos archivos distintos, `nginx -t` devolverá error.

3. **Activar los sitios mediante enlaces simbólicos**

Nginx solo carga lo que existe dentro de `/etc/nginx/sites-enabled/`. Creamos los enlaces simbólicos usando **siempre rutas absolutas** (una ruta relativa genera enlaces rotos):

```Bash
sudo ln -s /etc/nginx/sites-available/intranet.asir.local /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/tienda.asir.local /etc/nginx/sites-enabled/
```

4. **Validar sintaxis y recargar el servicio**

```Bash
sudo nginx -t
sudo systemctl reload nginx
```

![[Pasted image 20261214092149.png]]

### 4.4. Integración con el servicio DNS

Un _Server Block_ basado en nombre es inútil si los clientes no son capaces de traducir `intranet.asir.local` y `tienda.asir.local` a la IP del servidor web (`192.168.50.20`).

**Opción A: Resolución estática local (`/etc/hosts`) — Solo pruebas rápidas**

Útil para validar desde una única máquina cliente antes de desplegar el DNS, pero **inviable en una red real** porque obligaría a editar el archivo equipo por equipo.

  

- En Linux (`/etc/hosts`) o Windows (`C:\Windows\System32\drivers\etc\hosts`):
    
    ```Plaintext
    192.168.50.20   intranet.asir.local www.intranet.asir.local
    192.168.50.20   tienda.asir.local www.tienda.asir.local
    ```

**Opción B: Integración real en BIND9 (zona directa)**

En nuestra infraestructura de red (conectando con las unidades de DNS), la resolución se centraliza añadiendo registros **`A`** (para los nombres principales) y **`CNAME`** (para los alias `www`) en el archivo de zona directa del servidor DNS (por ejemplo, `/etc/bind/db.asir.local`):

```DNS
; --- Registros de servidores web (Server Blocks en 192.168.50.20) ---
intranet        IN  A       192.168.50.20
www.intranet    IN  CNAME   intranet.asir.local.

tienda          IN  A       192.168.50.20
www.tienda      IN  CNAME   tienda.asir.local.
```

> **No olvides el punto final (`.`)** en el destino de los registros `CNAME` (`intranet.asir.local.`), ni incrementar el número de **`Serial`** en el registro `SOA` si trabajas con un DNS secundario.

Validamos la zona y recargamos BIND9:

```Bash
sudo named-checkzone asir.local /etc/bind/db.asir.local
sudo systemctl reload bind9
```

### 4.5. Verificación y diagnóstico (_Troubleshooting_)

Para aislar fallos (saber si el problema está en el DNS o en Nginx), sigue siempre este orden de comprobación:

1. **Verificar primero la resolución DNS:**
    
    ```Bash
    dig +short intranet.asir.local @192.168.50.10
    dig +short www.tienda.asir.local @192.168.50.10
    ```
    
    Ambos deben resolver a `192.168.50.20`.
    
1. **Probar los _Server Blocks_ independientemente del DNS (truco de `curl`):** Incluso antes de tocar el DNS o `/etc/hosts`, puedes inyectar la cabecera `Host` manualmente para verificar que Nginx enruta bien cada bloque:
    
    ```Bash
    curl -H "Host: intranet.asir.local" http://192.168.50.20
    curl -H "Host: tienda.asir.local" http://192.168.50.20
    ```
    
1. **Comprobar los _logs_ independientes de cada sitio:**
    
    ```Bash
    sudo tail -n 5 /var/log/nginx/intranet.access.log
    sudo tail -n 5 /var/log/nginx/tienda.access.log
    ```

**Errores frecuentes a revisar**

- **Se carga siempre el sitio por defecto:** El nombre en `server_name` tiene una errata, falta el enlace simbólico en `sites-enabled/` o no se ejecutó `systemctl reload nginx`.
    
- **`nginx -t` falla con `duplicate default_server`:** Más de un archivo en `sites-enabled/` contiene `default_server` en la directiva `listen`.
    
- **Enlace simbólico roto (aparece en rojo en `ls -la /etc/nginx/sites-enabled/`):** Se creó `ln -s` con ruta relativa en lugar de ruta absoluta.
    
- **`curl` resuelve bien con `-H "Host: ..."`, pero el navegador no encuentra el sitio:** Nginx está perfecto; el fallo está en la configuración DNS del cliente o en la zona de BIND9.

## 4. Sitios virtuales (_Server Blocks_) e integración con DNS

### 4.1. ¿Qué es el alojamiento virtual (_Virtual Hosting_)?

En producción resulta inviable dedicar un servidor físico o una máquina virtual distinta a cada página web. El **alojamiento virtual (_Virtual Hosting_)** permite que una única instancia de Nginx sirva múltiples sitios web totalmente independientes —con sus propios archivos, dominios, registros (_logs_) y reglas de seguridad— compartiendo el mismo sistema operativo y hardware.

Mientras que en Apache esta funcionalidad se denomina _Virtual Hosts_, en Nginx se configura mediante los bloques **`server { ... }`** independientes que ya conocemos llamados **Server Blocks**.

Existen tres formas de distinguir qué sitio web solicita el cliente:

| **Tipo de Virtual Hosting**         | **Criterio de diferenciación**    | **Ejemplo de acceso**                                          | **Uso habitual**                                                             |
| ----------------------------------- | --------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **Basado en nombre (_Name-based_)** | Cabecera HTTP `Host` (el dominio) | `http://intranet.asir.local`<br><br>`http://tienda.asir.local` | **Estándar actual.** Permite cientos de webs en una sola IP y puerto 80/443. |
| **Basado en IP (_IP-based_)**       | Dirección IP de destino           | `http://192.168.50.20`<br><br>`http://192.168.50.21`           | Entornos legacy o redes segmentadas con varias interfaces/IPs.               |
| **Basado en puerto (_Port-based_)** | Puerto TCP de destino             | `http://192.168.50.20:8080`<br><br>`http://192.168.50.20:8081` | Paneles internos, entornos de desarrollo o pruebas rápidas.                  |

### 4.2. Cómo decide Nginx qué sitio entregar

Cuando un navegador accede a `[http://intranet.asir.local](http://intranet.asir.local)`, ocurren dos pasos consecutivos:

1. **Resolución DNS:** El cliente pregunta al servidor DNS qué IP corresponde a `intranet.asir.local` y recibe `192.168.50.20`.
    
2. **Petición HTTP con cabecera `Host`:** El cliente abre una conexión TCP contra `192.168.50.20:80` y envía obligatoriamente la cabecera `Host`:
    
    ```http
    GET / HTTP/1.1
    Host: intranet.asir.local
    User-Agent: Mozilla/5.0 ...
    ```

Nginx lee esa cabecera `Host` y la compara con la directiva **`server_name`** de todos los bloques `server` que escuchen en ese puerto, siguiendo este orden estricto de prioridad:

1. **Coincidencia exacta:** `server_name intranet.asir.local;`
    
2. **Comodín más largo al principio:** `server_name *.asir.local;`
    
3. **Comodín más largo al final:** `server_name intranet.*;`
    
4. **Primera expresión regular que coincida:** `server_name ~^web[0-9]+\.asir\.local$;`
    
5. **Sitio por defecto (`default_server`):** Si ningún `server_name` coincide (por ejemplo, al entrar directamente por IP), Nginx entrega el bloque marcado con `listen 80 default_server;` (o el primer bloque cargado alfabéticamente si ninguno lleva esa marca).

> **Buena práctica de _hardening_:** En producción, suele definirse un bloque `default_server` específico que devuelva `return 444;` (código interno de Nginx que cierra la conexión sin respuesta) para evitar que peticiones directas a la IP o a dominios mal apuntados acaben mostrando la web de otro cliente.


### 4.3. Creación y activación de _Server Blocks_ en Nginx

En sistemas Debian/Ubuntu, la administración limpia de sitios virtuales separa la **estructura de archivos web** (en `/var/www/`) de la **configuración** (en `/etc/nginx/sites-available/` y `/etc/nginx/sites-enabled/`).

  

Supongamos que queremos alojar dos sitios en el mismo servidor (`192.168.50.20`): `intranet.asir.local` y `tienda.asir.local`.

1. **Crear los directorios raíz (_Document Root_) y contenido inicial**

```Bash
sudo mkdir -p /var/www/intranet.asir.local/html
sudo mkdir -p /var/www/tienda.asir.local/html
```

Creamos una página de prueba distinta en cada sitio para verificar luego que Nginx discrimina correctamente:

```Bash
echo "<h1>Intranet Corporativa - 2º ASIR</h1>" | sudo tee /var/www/intranet.asir.local/html/index.html
echo "<h1>Tienda Online - 2º ASIR</h1>" | sudo tee /var/www/tienda.asir.local/html/index.html
```

Aplicamos el propietario y permisos estándar de forma recursiva:

```Bash
sudo chown -R www-data:www-data /var/www/intranet.asir.local /var/www/tienda.asir.local
sudo chmod -R 755 /var/www/intranet.asir.local /var/www/tienda.asir.local
```

2. **Definir cada _Server Block_ en `/etc/nginx/sites-available/`**

Cada sitio debe tener su propio archivo de configuración (nombrado como el dominio) y, como buena práctica, **sus propios archivos de registro (`access_log` y `error_log`)** para facilitar la auditoría y el diagnóstico de incidencias.

Archivo `/etc/nginx/sites-available/intranet.asir.local`:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name intranet.asir.local www.intranet.asir.local;

    root /var/www/intranet.asir.local/html;
    index index.html index.htm;

    access_log /var/log/nginx/intranet.access.log;
    error_log  /var/log/nginx/intranet.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Archivo `/etc/nginx/sites-available/tienda.asir.local`:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name tienda.asir.local www.tienda.asir.local;

    root /var/www/tienda.asir.local/html;
    index index.html index.htm;

    access_log /var/log/nginx/tienda.access.log;
    error_log  /var/log/nginx/tienda.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

> **Atención:** Solo **un** bloque `server` en todo Nginx puede llevar el parámetro `default_server` para un mismo par `IP:puerto`. Si lo duplicas en dos archivos distintos, `nginx -t` devolverá error.

3. **Activar los sitios mediante enlaces simbólicos**

Nginx solo carga lo que existe dentro de `/etc/nginx/sites-enabled/`. Creamos los enlaces simbólicos usando **siempre rutas absolutas** (una ruta relativa genera enlaces rotos):

```Bash
sudo ln -s /etc/nginx/sites-available/intranet.asir.local /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/tienda.asir.local /etc/nginx/sites-enabled/
```

4. **Validar sintaxis y recargar el servicio**

```Bash
sudo nginx -t
sudo systemctl reload nginx
```

![](Pasted%20image%2020261215102151.png)
### 4.4. Integración con el servicio DNS

Un _Server Block_ basado en nombre es inútil si los clientes no son capaces de traducir `intranet.asir.local` y `tienda.asir.local` a la IP del servidor web (`192.168.50.20`).

**Opción A: Resolución estática local (`/etc/hosts`) — Solo pruebas rápidas**

Útil para validar desde una única máquina cliente antes de desplegar el DNS, pero **inviable en una red real** porque obligaría a editar el archivo equipo por equipo.

- En Linux (`/etc/hosts`) o Windows (`C:\Windows\System32\drivers\etc\hosts`):
    
    ```Plaintext
    192.168.50.20   intranet.asir.local www.intranet.asir.local
    192.168.50.20   tienda.asir.local www.tienda.asir.local
    ```

**Opción B: Integración real en BIND9 (zona directa)**

En nuestra infraestructura de red (conectando con las unidades de DNS), la resolución se centraliza añadiendo registros **`A`** (para los nombres principales) y **`CNAME`** (para los alias `www`) en el archivo de zona directa del servidor DNS (por ejemplo, `/etc/bind/db.asir.local`):

```DNS Zone file
; --- Registros de servidores web (Server Blocks en 192.168.50.20) ---
intranet        IN  A       192.168.50.20
www.intranet    IN  CNAME   intranet.asir.local.

tienda          IN  A       192.168.50.20
www.tienda      IN  CNAME   tienda.asir.local.
```

> **No olvides el punto final (`.`)** en el destino de los registros `CNAME` (`intranet.asir.local.`), ni incrementar el número de **`Serial`** en el registro `SOA` si trabajas con un DNS secundario.


Validamos la zona y recargamos BIND9:

```Bash
sudo named-checkzone asir.local /etc/bind/db.asir.local
sudo systemctl reload bind9
```

### 4.5. Verificación y diagnóstico (_Troubleshooting_)

Para aislar fallos (saber si el problema está en el DNS o en Nginx), sigue siempre este orden de comprobación:

1. **Verificar primero la resolución DNS:**
    
    ```Bash
    dig +short intranet.asir.local @192.168.50.10
    dig +short www.tienda.asir.local @192.168.50.10
    ```
    
    Ambos deben resolver a `192.168.50.20`.
    
1. **Probar los _Server Blocks_ independientemente del DNS (truco de `curl`):** Incluso antes de tocar el DNS o `/etc/hosts`, puedes inyectar la cabecera `Host` manualmente para verificar que Nginx enruta bien cada bloque:
    
    ```Bash
    curl -H "Host: intranet.asir.local" http://192.168.50.20
    curl -H "Host: tienda.asir.local" http://192.168.50.20
    ```
    
1. **Comprobar los _logs_ independientes de cada sitio:**
    
    ```Bash
    sudo tail -n 5 /var/log/nginx/intranet.access.log
    sudo tail -n 5 /var/log/nginx/tienda.access.log
    ```

