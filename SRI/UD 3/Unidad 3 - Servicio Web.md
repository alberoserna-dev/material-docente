En las unidades anteriores hemos construido los cimientos invisibles de cualquier infraestructura de red: primero automatizamos la asignación de parámetros con **DHCP** y después conseguimos traducir nombres de dominio a direcciones IP mediante **DNS**; ahora llega el momento de dar sentido a todo ese engranaje desplegando el servicio de capa de aplicación más determinante de Internet: el **servicio web**. En el panorama tecnológico y empresarial actual, prácticamente toda la actividad digital —desde portales corporativos y comercios electrónicos hasta aplicaciones en la nube (SaaS), intranets y APIs de microservicios— circula sobre el protocolo **HTTP/HTTPS**. Por ello, dominar sus fundamentos resulta una competencia esencial para cualquier futuro administrador de sistemas: es la base técnica que garantiza servicios rápidos, estables y seguros, y el paso previo imprescindible para abordar arquitecturas profesionales de cifrado, proxy inverso y alta disponibilidad.
## 1. Fundamentos Web y Protocolo HTTP

### 1.1. La arquitectura Cliente-Servidor en la Web

La **World Wide Web (WWW)** funciona bajo un modelo **cliente-servidor** sobre la pila TCP/IP. Cuando un usuario introduce una dirección en el navegador y pulsa _Enter_, se desencadena una secuencia coordinada de protocolos de red —algunos ya administrados en unidades anteriores— antes de ver un solo píxel en pantalla:

1. **Resolución de nombres (DNS):** El cliente consulta a su servidor DNS para traducir el nombre de dominio en una dirección IP.
    
2. **Establecimiento de conexión (TCP):** El cliente abre una conexión fiable contra el puerto de escucha del servidor web.
    
3. **Negociación de cifrado (TLS, solo en HTTPS):** Cliente y servidor intercambian certificados digitales y acuerdan las claves simétricas de sesión.
    
4. **Intercambio HTTP:** El cliente envía una **petición HTTP** solicitando un recurso concreto y el servidor devuelve una **respuesta HTTP** con un código de estado, cabeceras y, si procede, el contenido (HTML, imagen, JSON, etc.).
    
5. **Renderizado y peticiones secundarias:** El navegador interpreta el HTML y lanza nuevas peticiones HTTP para descargar cada recurso enlazado (hojas de estilo CSS, scripts JS, fuentes e imágenes).


![[Pasted image 20261127144243.png]]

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

  ![[Pasted image 20261127145020.png]]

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


#### Estructura de los mensajes HTTP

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

#### Métodos HTTP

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

#### Cabeceras HTTP esenciales para un administrador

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

#### Códigos de estado HTTP

Los códigos de estado son números de 3 dígitos agrupados en **5 familias**. Saber leerlos de memoria es esencial para interpretar el `access.log` de Nginx y resolver incidencias:

|**Familia**|**Significado**|**Códigos críticos para ASIR**|
|---|---|---|
|**1xx**|**Informativos**|`100 Continue` · `101 Switching Protocols` (p. ej., cambio a WebSockets).|
|**2xx**|**Éxito**|**`200 OK`** (petición correcta) · `201 Created` (recurso creado tras `POST`) · `204 No Content`.|
|**3xx**|**Redirección**|**`301 Moved Permanently`** (redirección permanente, muy usada para forzar HTTPS) · **`302 Found`** (redirección temporal) · **`304 Not Modified`** (el recurso no ha cambiado; el cliente usa su caché local).|
|**4xx**|**Error del cliente**|**`400 Bad Request`** (petición mal formada) · **`401 Unauthorized`** (falta autenticación válida) · **`403 Forbidden`** (autenticado o no, acceso prohibido: típico fallo de permisos en Linux o `autoindex off`) · **`404 Not Found`** (recurso inexistente o ruta `root` errónea) · `405 Method Not Allowed`.|
|**5xx**|**Error del servidor**|**`500 Internal Server Error`** (fallo interno o error en aplicación/configuración) · **`502 Bad Gateway`** (Nginx como proxy inverso no recibe respuesta válida del servidor _backend_) · **`503 Service Unavailable`** (servidor sobrecargado o en mantenimiento) · **`504 Gateway Timeout`** (el _backend_ tardó demasiado en responder).|


#### Evolución del protocolo: de HTTP/1.0 a HTTP/3

El protocolo HTTP ha evolucionado para reducir la latencia y adaptarse a páginas modernas con decenas de recursos simultáneos:

|**Versión**|**Año**|**Transporte**|**Formato**|**Mejoras clave y limitaciones**|
|---|---|---|---|---|
|**HTTP/1.0**|1996|TCP|Texto plano|Una conexión TCP nueva por cada recurso. Sin cabecera `Host` obligatoria.|
|**HTTP/1.1**|1997|TCP|Texto plano|Conexiones persistentes (_Keep-Alive_), cabecera `Host` obligatoria (permite _Virtual Hosting_) y caché avanzada. Sufre bloqueo de cabecera (_Head-of-Line Blocking_) a nivel HTTP.|
|**HTTP/2**|2015|TCP (+TLS en navegadores)|**Binario**|**Multiplexación** (múltiples peticiones y respuestas simultáneas en una sola conexión TCP) y compresión de cabeceras (**HPACK**). Sigue sufriendo _Head-of-Line Blocking_ en la capa TCP si se pierde un paquete.|
|**HTTP/3**|2022|**UDP (QUIC)**|**Binario**|Sustituye TCP por **QUIC** sobre UDP con **TLS 1.3 integrado**. Elimina el bloqueo por pérdida de paquetes entre flujos independientes y acelera el establecimiento de conexión (ideal en redes móviles).|
