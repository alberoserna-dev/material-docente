
En la unidad anterior centramos nuestros esfuerzos en el interior de la infraestructura: aprendimos a fortificar el sistema operativo (_hardening_), analizar software malicioso y desplegar sensores de detección y prevención de intrusiones (IDS/IPS) capaces de interceptar amenazas que ya habían cruzado nuestras defensas. Sin embargo, una organización moderna no es una isla desconectada. Las empresas necesitan publicar servicios web hacia clientes externos, interconectar delegaciones geográficas y permitir que empleados o administradores accedan de forma remota a los recursos corporativos desde ubicaciones no confiables. Cuando abrimos puertas hacia redes públicas como Internet, la defensa individual de cada servidor (_endpoint_) resulta insuficiente: necesitamos diseñar una frontera lógica y física que gobierne quién entra, quién sale y hasta dónde puede llegar. Este es el dominio de la **seguridad perimetral** y el **acceso remoto seguro**.

## 1. Fundamentos de Seguridad Perimetral y Zonificación de Red

La **seguridad perimetral** es el conjunto de mecanismos, arquitecturas de red y políticas de control diseñados para proteger la frontera entre una red privada corporativa y las redes externas no confiables (principalmente Internet).

Durante décadas, la seguridad perimetral se basó en el modelo clásico del **"castillo y el foso"** (_castle-and-moat_): se asumía que todo lo que estaba fuera del perímetro era hostil y debía bloquearse, mientras que todo lo que estaba dentro de la red local (LAN) era confiable por defecto. En la administración de sistemas actual (2.º ASIR), este modelo ha evolucionado hacia arquitecturas segmentadas y principios de **Confianza Cero (_Zero Trust_)**, donde el perímetro ya no es un único muro exterior, sino una sucesión de fronteras internas que contienen posibles brechas y limitan el movimiento lateral de un atacante.

### 1.1. Escenarios de exposición a redes públicas y necesidad de defensa perimetral

Cuando una infraestructura empresarial se conecta a redes públicas o expone servicios al exterior, abandona el aislamiento físico y pasa a estar sometida a un sondeo automatizado constante (bots, escaneos de puertos masivos, intentos de fuerza bruta y explotación de vulnerabilidades de día cero). En el ámbito profesional encontramos cuatro escenarios típicos que exigen un diseño perimetral riguroso:

- **Publicación de servicios corporativos hacia Internet:** Servidores web públicos, portales de comercio electrónico, pasarelas de correo electrónico (SMTP) o servidores DNS autoritativos que deben ser alcanzables por cualquier usuario externo las 24 horas del día, pero que a su vez necesitan consultar bases de datos o directorios internos (como Active Directory o LDAP) para funcionar.

- **Teletrabajo y acceso remoto de usuarios (_Roadwarriors_):** Empleados que se conectan desde redes domésticas, hoteles o cafeterías (redes públicas no controladas) y requieren acceder a carpetas compartidas, aplicaciones ERP o escritorios de la red corporativa con las mismas garantías de confidencialidad e integridad que si estuvieran en la oficina.

- **Administración remota de infraestructura:** Técnicos de sistemas que necesitan gestionar servidores, hipervisores o equipos de red fuera del horario laboral o desde centros remotos sin exponer interfaces administrativas (SSH, RDP, paneles web de gestión) directamente a Internet.

- **Interconexión de sedes y entornos híbridos (_Site-to-Site_ y _Cloud_):** Empresas con múltiples sucursales o que despliegan parte de su infraestructura en proveedores de nube pública (AWS, Azure, Google Cloud) y necesitan unir ambas redes como si formaran una única red local privada.


**Riesgos de una conexión directa sin defensa perimetral (Red Plana)**

Si conectamos directamente los servidores internos a un router con salida a Internet mediante simples redirecciones de puertos (_Port Forwarding / DNAT_) sin segmentación previa:

1. **Compromiso total ante una única vulnerabilidad:** Si un atacante compromete el servidor web público mediante una inyección SQL o una ejecución remota de código (RCE), obtiene inmediatamente visibilidad directa a nivel de capa 2 y capa 3 sobre los servidores de nóminas, bases de datos y controladores de dominio de la empresa.

2. **Exfiltración de datos sin control:** Un malware instalado en un equipo interno puede establecer conexiones salientes hacia su servidor de Mando y Control (C2) o extraer gigabytes de información confidencial sin que ningún elemento intermedio inspeccione el flujo de salida.

3. **Ausencia de visibilidad y trazabilidad:** Sin puntos de estrangulamiento (_chokepoints_) por donde pase obligatoriamente el tráfico entre zonas, resulta imposible aplicar políticas granulares o auditar qué equipo externo accedió a qué recurso interno.

![](Gemini_Generated_Image_sutw43sutw43sutw.jpeg)

### 1.2. Clasificación de zonas de riesgo según criterios de seguridad perimetral

Para eliminar el peligro de las redes planas, la seguridad perimetral divide la infraestructura en **zonas de confianza o zonas de riesgo**, asignando a cada una un nivel de seguridad específico y definiendo reglas estrictas sobre qué flujos de tráfico están permitidos entre ellas.


```
+-------------------+          +-------------------+          +-------------------+
|   RED EXTERNA     |          |        DMZ        |          |    RED INTERNA    |
| (WAN / Untrusted) |  =====>  | (Semi-confiable)  |  ----->  |  (LAN / Trusted)  |
|   Nivel Riesgo:   | Permitido|   Nivel Riesgo:   | Restring.|   Nivel Riesgo:   |
|     MÁXIMO        | (80/443) |     MEDIO/ALTO    | (Solo BD)|      MÍNIMO       |
+-------------------+          +-------------------+          +-------------------+
         ^                              |                              |
         |                              X (Bloqueado por defecto)      |
         +------------------------------+------------------------------+
```

**1. Zona Externa (WAN / _Untrusted Zone_)**

- **Definición:** Comprende todas las redes que escapan al control administrativo de la organización (Internet, redes de proveedores externos, redes Wi-Fi públicas o enlaces de invitados).
    
- **Nivel de confianza:** **Nulo (0 %)**. Se asume por defecto que todo tráfico procedente de esta zona es potencialmente hostil.
    
- **Política de acceso:** Todo tráfico entrante desde la zona externa hacia la red interna debe estar **bloqueado por defecto**. Únicamente se permite el acceso controlado hacia los servicios específicos alojados en la DMZ o hacia los puntos de terminación de túneles VPN autenticados.

**2. Zona Desmilitarizada (DMZ / _Perimeter Network_)**

- **Definición:** Es una subred física o lógica aislada que actúa como "tierra de nadie" o zona colchón (_buffer zone_) entre la red externa y la red interna. Su propósito es alojar todos aquellos servidores y servicios que deben ser accesibles desde Internet (servidores web, servidores de correo, DNS externos, proxies inversos o pasarelas VPN).
    
- **Nivel de confianza:** **Medio / Bajo (Semi-confiable)**. Dado que los equipos de la DMZ reciben conexiones directas desde Internet, se asume que tienen una probabilidad elevada de ser atacados y eventualmente comprometidos.
    
- **Reglas de oro de una DMZ:**
    
    - **De Externo a DMZ:** **Permitido**, pero estrictamente filtrado a nivel de puerto y protocolo (por ejemplo, solo TCP 80 y 443 hacia el servidor web).
        
    - **De Interno a DMZ:** **Permitido** de forma controlada para tareas de administración (SSH/RDP desde estaciones de gestión) y publicación de contenidos.
        
    - **De DMZ a Interno:** **Bloqueado por defecto**. Este es el principio más crítico: si un atacante toma el control de un servidor en la DMZ, **no puede iniciar conexiones hacia la red interna**. Si el servidor web de la DMZ necesita consultar una base de datos situada en la red interna, se abrirá única y exclusivamente el puerto concreto (ej. TCP 3306 o 5432) desde la IP exacta del servidor web hacia la IP exacta del servidor de base de datos, preferiblemente a través de un proxy o API intermedia.
        
    - **De DMZ a Externo:** **Bloqueado o altamente restringido**. Un servidor web de la DMZ no debería tener acceso libre para navegar por Internet; restringir el tráfico saliente impide que un malware descargue cargas útiles adicionales o establezca túneles reversos hacia servidores C2.

**3. Zona Interna (LAN / _Trusted Zone_)**

- **Definición:** Es el núcleo de la infraestructura corporativa donde residen los activos de mayor valor: servidores de bases de datos, controladores de dominio, servidores de ficheros, sistemas ERP/CRM, copias de seguridad y los puestos de trabajo de los empleados.
    
- **Nivel de confianza:** **Alto** (aunque sujeto a segmentación interna mediante VLANs por departamentos: Administración, Desarrollo, Dirección, IoT/Impresoras).
    
- **Política de acceso:** Invisible y completamente inaccesible de forma directa desde la red externa. Los usuarios internos acceden a Internet a través de sistemas intermediarios controlados (NAT con estado, cortafuegos con inspección de salida o servidores proxy).

**4. Zona de Gestión (_Management Network_ / OOB - _Out-of-Band_)**

- **Definición:** En infraestructuras críticas y centros de datos (CPD), se define una cuarta zona completamente aislada dedicada exclusivamente al tráfico administrativo: acceso SSH a servidores Linux, RDP a servidores Windows, interfaces de gestión de switches/firewalls y controladores hardware de servidor (iLO, iDRAC, IPMI).
    
- **Política de acceso:** Solo es accesible desde las estaciones de trabajo de los administradores de sistemas o tras autenticarse mediante un servidor bastión (_Jump Host_) con autenticación multifactor.

**Matriz resumen de control de tráfico entre zonas**

|**Origen \ Destino**|**Zona Externa (WAN)**|**DMZ**|**Zona Interna (LAN)**|**Zona Gestión**|
|---|---|---|---|---|
|**Zona Externa (WAN)**|—|**Permitido** _(Solo servicios públicos)_|**PROHIBIDO** _(Salvo túnel VPN)_|**PROHIBIDO**|
|**DMZ**|**Restringido** _(Solo actualizaciones/DNS)_|**Restringido** _(Aislamiento entre hosts)_|**PROHIBIDO** _(Salvo puerto puntual a BD)_|**PROHIBIDO**|
|**Zona Interna (LAN)**|**Permitido** _(Vía Proxy / NAT filtrado)_|**Permitido** _(Consulta/gestión controlada)_|**Segmentado** _(Por VLANs)_|**PROHIBIDO** _(Salvo equipo Admin)_|
|**Zona Gestión**|**PROHIBIDO**|**Permitido** _(Administración SSH/RDP)_|**Permitido** _(Administración SSH/RDP)_|—|

### 1.3. Topologías de subred protegida: Arquitectura débil frente a arquitectura fuerte

Una vez definidas las zonas de riesgo, el administrador de sistemas debe decidir cómo interconectar físicamente los equipos de red (routers y cortafuegos) para materializar esa separación. En el diseño de seguridad perimetral existen cuatro arquitecturas clásicas, evolucionando desde modelos básicos hasta la topología estándar empresarial (_Screened Subnet_).

**A. Host de Doble Conexión (_Dual-Homed Host_) — Sin DMZ real**

Consiste en un único servidor o cortafuegos equipado con dos tarjetas de red (una conectada a la red externa y otra a la red interna) en el que se desactiva el reenvío automático de paquetes (_IP Forwarding_) a nivel de sistema operativo. Todo el tráfico debe pasar obligatoriamente por servicios proxy o aplicaciones instaladas en dicho equipo.

- **Limitación:** Si el sistema operativo del _Dual-Homed Host_ sufre una vulnerabilidad o se habilita por error el enrutamiento, la red interna queda expuesta sin barreras adicionales.

**B. Cortafuegos de Subred Protegida con Un Solo Cortafuegos (Arquitectura Débil)**

En esta topología se emplea un **único cortafuegos** con al menos **tres interfaces de red físicas o lógicas** (conocido habitualmente como cortafuegos de "tres patas" o _Three-Legged Firewall_):

- **Interfaz 1 (WAN / Red):** Conectada al router de borde hacia Internet.
    
- **Interfaz 2 (DMZ / Orange):** Conectada al switch donde se alojan los servidores públicos.
    
- **Interfaz 3 (LAN / Green):** Conectada a la red interna corporativa.

```
[ INTERNET ]
      |
[ Router Borde ]
      |
      | (Interfaz WAN)
+-----+-------------------+
|  CORTAFUEGOS ÚNICO      +--- (Interfaz DMZ) ---> [ Servidores Públicos (Web/Mail) ]
+-----+-------------------+
      | (Interfaz LAN)
      v
[ RED INTERNA (LAN) ]
```

- **Ventajas:** Es económica, sencilla de administrar y centraliza todas las políticas de filtrado y logs en una sola consola. Es muy habitual en pymes o mediante soluciones unificadas (pfSense, OPNsense, FortiGate).
    
- **¿Por qué se denomina "Arquitectura Débil"?**
    
    1. **Punto Único de Fallo de Seguridad:** Si un atacante descubre una vulnerabilidad en el firmware o sistema operativo del cortafuegos y logra comprometerlo, obtiene el control simultáneo de las tres interfaces y acceso directo a la LAN.
        
    2. **Riesgo por error humano:** Una regla mal configurada en el cortafuegos (por ejemplo, una regla `ANY -> ANY` temporal para pruebas que olvida borrarse) deja expuesta al instante toda la red interna hacia Internet.
        
    3. **Tráfico no aislado físicamente:** Tanto el tráfico externo como el interno comparten la misma CPU y memoria del dispositivo; un ataque de Denegación de Servicio (DDoS) contra la DMZ puede saturar el cortafuegos y dejar sin salida a Internet ni comunicaciones internas a toda la empresa.

**C. Subred Protegida con Doble Cortafuegos (_Screened Subnet_ — Arquitectura Fuerte)**

Es el estándar de referencia en entornos corporativos medianos y grandes que requieren alta seguridad. En este diseño, la DMZ queda **físicamente encapsulada entre dos cortafuegos independientes** (preferiblemente de distinto fabricante para evitar que una misma vulnerabilidad afecte a ambos):

```
[ INTERNET ]
      |
      v
+------------------------+
| CORTAFUEGOS EXTERIOR   |  <-- Filtra tráfico desde Internet (bloquea ataques masivos,
| (Exterior / Perimetral)|      escaneos y tráfico no dirigido a servicios de la DMZ).
+------------------------+
      |
      +----------------------> [ DMZ: Web, Correo, Pasarela VPN, Bastión SSH ]
      |
+------------------------+
| CORTAFUEGOS INTERIOR   |  <-- Protege la LAN. Bloquea cualquier conexión iniciada
| (Interior / Core)      |      desde la DMZ hacia la red interna.
+------------------------+
      |
      v
[ RED INTERNA (LAN) ]
```

1. **Cortafuegos Exterior (_Exterior Firewall_):** Su misión es proteger tanto a la DMZ como al cortafuegos interior. Filtra el ruido de Internet, bloquea paquetes malformados, realiza tareas de _anti-spoofing_ y únicamente deja pasar hacia la DMZ el tráfico destinado a los puertos de los servicios públicos (80, 443, 25, 1194/UDP, etc.).
    
2. **Zona Desmilitarizada (DMZ):** Situada en el segmento de red intermedio entre ambos cortafuegos.
    
3. **Cortafuegos Interior (_Interior Firewall_):** Su única misión es proteger la red interna frente a la DMZ y frente a cualquier fallo del cortafuegos exterior. Sus reglas son mucho más restrictivas: bloquea por defecto todo tráfico procedente de la DMZ (incluso aunque un servidor de la DMZ haya sido hackeado) y solo permite peticiones muy específicas (como consultas SQL hacia un servidor de base de datos concreto) y tráfico saliente de los usuarios internos hacia el exterior.
    

- **Ventajas de la Arquitectura Fuerte:**
    
    - **Defensa en Profundidad real:** Para alcanzar la red interna, un atacante debe vulnerar dos cortafuegos distintos y un servidor intermedio en la DMZ.
        
    - **Contención de brechas:** Si un servidor de la DMZ es comprometido, el atacante sigue atrapado frente al cortafuegos interior, que no conoce ni permite rutas hacia la red privada.
        
    - **Rendimiento y visibilidad:** El cortafuegos exterior absorbe la carga bruta de Internet, mientras que el interior opera con baja latencia y registra cualquier intento anómalo de conexión desde la DMZ hacia la LAN.
        

![](Gemini_Generated_Image_gqchsvgqchsvgqch.jpeg)
### 1.4. Comprobación práctica en Linux: Simulación de aislamiento y enrutamiento entre zonas

En sistemas Linux que actúan como routers o cortafuegos perimetrales entre zonas, el aislamiento entre interfaces se controla a nivel de kernel mediante el parámetro `net.ipv4.ip_forward` y las cadenas de filtrado de Netfilter (`FORWARD` en `iptables` o `nftables`).

Cuando configuramos una máquina Linux como pasarela perimetral entre una red externa (`eth0`), una DMZ (`eth1`) y una red interna (`eth2`), el flujo de paquetes que atraviesa el equipo **no pasa por las cadenas `INPUT` ni `OUTPUT`**, sino exclusivamente por la cadena **`FORWARD`**:


```Bash
# 1. Comprobar si el reenvío de paquetes entre interfaces está activo en el kernel
sysctl net.ipv4.ip_forward
# (0 = equipo aislado / sin enrutamiento; 1 = actúa como router/pasarela entre zonas)

# 2. Ejemplo de política perimetral en cadena FORWARD (Arquitectura de 3 zonas):
# Política por defecto: bloquear todo el tráfico que intente cruzar entre zonas
sudo iptables -P FORWARD DROP

# Permitir tráfico de respuesta de conexiones ya establecidas (Cortafuegos con estado)
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Permitir acceso desde Internet (eth0) hacia el servidor Web de la DMZ (172.16.10.10:443)
sudo iptables -A FORWARD -i eth0 -o eth1 -d 172.16.10.10 -p tcp --dport 443 -j ACCEPT

# Permitir salida a Internet desde la LAN (eth2) hacia WAN (eth0)
sudo iptables -A FORWARD -i eth2 -o eth0 -j ACCEPT

# PROHIBIR explícitamente cualquier inicio de conexión desde la DMZ (eth1) hacia la LAN (eth2)
sudo iptables -A FORWARD -i eth1 -o eth2 -j DROP
```

Este ejemplo de `FORWARD` nos sirve para relacionar el uso de `iptables` visto en la Unidad anterior con la configuración de pasarelas VPN que implementaremos en la futura práctica 3.1.

>[!NOTE] Ejercicio 1. 
>Una empresa de comercio electrónico dispone de:
>1. Un servidor web público (`TiendaOnline`) donde los clientes compran productos.
>    
>2. Un servidor de base de datos (`BD_Clientes`) donde se almacenan los datos personales, pedidos y tarjetas tokenizadas.
>    
>3. Un servidor de correo corporativo (`MailServer`).
>    
>4. 40 puestos de trabajo de empleados en oficinas.
>    
>5. Un servidor de copias de seguridad (`BackupNAS`).
>    
>**Cuestiones para resolver:**
>
>
>1. Asigna cada uno de los 5 sistemas a su zona de riesgo correspondiente (DMZ o Red Interna) justificando técnicamente la decisión.
   > 
>2. Si `TiendaOnline` necesita leer y escribir registros en `BD_Clientes` (puerto TCP 5432), ¿dónde ubicarías `BD_Clientes` y qué regla exacta debería existir en el cortafuegos interior?
>    
>3. Si un atacante logra subir una _web shell_ a `TiendaOnline` aprovechando un plugin desactualizado, ¿qué le impedirá lanzar un escaneo Nmap o un ataque de ransomware contra el `BackupNAS` y los 40 puestos de trabajo?

## 2. Protocolos Seguros de Comunicación y Acceso Remoto

Los sistemas actuales necesitan ser administrados, actualizados y operados a distancia. Si para gestionar un servidor en la DMZ o en la red interna utilizamos protocolos obsoletos que envían datos en texto plano, de poco servirá tener una arquitectura perimetral fuerte: cualquier actor situado en el camino podrá interceptar credenciales y tomar el control.

### 2.1. Sustitución de protocolos heredados en claro (Telnet, FTP) por canales cifrados

Durante las primeras décadas de Internet, la prioridad de los protocolos de red era la interoperabilidad, no la confidencialidad. Protocolos como **Telnet**, **FTP**, **HTTP** o **rlogin** transmiten tanto las credenciales de autenticación como la totalidad de los comandos y archivos en **texto claro**.

Como ya comprobamos en la unidad anterior al analizar tráfico y al escribir reglas DPI en Suricata, cualquier atacante que logre situarse en la misma red local o en un nodo intermedio, puede leer las contraseñas en segundos e incluso inyectar comandos maliciosos en sesiones activas.

**Mapa de migración: protocolos heredados frente a canales cifrados**

En un entorno profesional de administración de sistemas, la regla es tajante: **todo protocolo administrativo o de transferencia en claro debe desinstalarse y sustituirse por su equivalente cifrado**.

| **Función**                    | **Protocolo inseguro (Prohibido)** | **Puerto**     | **Alternativa segura (Estándar)** | **Puerto**           | **Mecanismo de protección**                                     |
| ------------------------------ | ---------------------------------- | -------------- | --------------------------------- | -------------------- | --------------------------------------------------------------- |
| **Administración CLI**         | Telnet / rsh / rlogin              | 23 / 514       | **SSH (v2)**                      | 22/TCP               | Cifrado simétrico de sesión + clave asimétrica + integridad MAC |
| **Transferencia de ficheros**  | FTP                                | 21/TCP         | **SFTP** / **FTPS**               | 22 / 990 (o 21)      | SFTP: subsistema sobre túnel SSH. FTPS: FTP encapsulado en TLS  |
| **Navegación / APIs Web**      | HTTP                               | 80/TCP         | **HTTPS**                         | 443/TCP              | TLS 1.2 / 1.3 con certificados digitales X.509                  |
| **Correo (envío y recepción)** | SMTP / POP3 / IMAP                 | 25 / 110 / 143 | **SMTPS / POP3S / IMAPS**         | 465(587) / 995 / 993 | Cifrado TLS implícito o explícito (STARTTLS)                    |
| **Monitorización de red**      | SNMPv1 / SNMPv2c                   | 161/UDP        | **SNMPv3**                        | 161/UDP              | Autenticación por usuario (SHA) y cifrado (AES)                 |

>[!Note] Nota
>- **FTPS (FTP Secure):** Es el protocolo FTP tradicional al que se le añade una capa TLS/SSL (similar a pasar de HTTP a HTTPS). Mantiene la complejidad de FTP al usar dos canales (control y datos), lo que complica mucho las reglas en cortafuegos perimetrales y NAT.
    >
>- **SFTP (SSH File Transfer Protocol):** No tiene nada que ver con FTP. Es un subsistema que viaja íntegramente cifrado dentro de una conexión **SSH** por un único puerto (**22/TCP**). Por su simplicidad en el filtrado perimetral y su robustez criptográfica, es el estándar preferido en servidores Linux.
    
### 2.2. SSH (Secure Shell) como túnel a nivel de aplicación

**SSH (en su versión 2, RFC 4251)** es el estándar universal para la administración remota segura de sistemas Unix/Linux, dispositivos de red e incluso servidores Windows modernos (OpenSSH nativo). Más allá de ofrecer una terminal remota cifrada, SSH permite encapsular tráfico de otros protocolos a nivel de aplicación.

#### A. Mecánica criptográfica de una conexión SSH

Cuando ejecutamos `ssh usuario@servidor`, ocurren tres fases secuenciales antes de que aparezca el _prompt_:

1. **Negociación y establecimiento de clave de sesión:** Cliente y servidor acuerdan algoritmos y ejecutan un intercambio de claves (habitualmente **Diffie-Hellman** sobre curva elíptica, `curve25519-sha256`) para generar una clave simétrica efímera que cifrará toda la sesión (por ejemplo, con `chacha20-poly1305` o `aes256-gcm`).
    
2. **Autenticación del servidor:** El servidor demuestra su identidad enviando su clave pública de host (_Host Key_). El cliente comprueba esa huella (_fingerprint_) en su archivo local `~/.ssh/known_hosts`. Si la huella cambia repentinamente, SSH bloquea la conexión con una alerta roja (`REMOTE HOST IDENTIFICATION HAS CHANGED!`), protegiéndonos frente a ataques _Man-in-the-Middle_.
    
3. **Autenticación del usuario:** Solo cuando el túnel cifrado ya existe y el servidor está verificado, el cliente demuestra quién es (mediante contraseña o, preferiblemente, clave asimétrica).
    

#### B. Autenticación mediante clave asimétrica

El acceso por contraseña es vulnerable a ataques de fuerza bruta, _password spraying_ y reutilización de credenciales. En producción, la autenticación se realiza con **pares de claves criptográficas**:

- **Clave privada:** Permanece **exclusivamente en el equipo del administrador** y debe protegerse con una frase de paso (_passphrase_) y permisos estrictos (`600`). Nunca se copia a los servidores.
    
- **Clave pública:** Se deposita en el servidor remoto dentro del archivo `~/.ssh/authorized_keys` del usuario correspondiente.




```Bash
# 1. Generar un par de claves Ed25519 en el equipo del administrador
ssh-keygen -t ed25519 -C "admin@empresa.local"

# 2. Copiar la clave pública al servidor remoto de forma segura
ssh-copy-id -i ~/.ssh/id_ed25519.pub admin@172.16.10.5

# 3. Permisos obligatorios en el servidor (si son demasiado abiertos, SSH rechaza la clave)
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

#### C. Bastionado del demonio SSH (`sshd_config`)

La configuración por defecto de OpenSSH prioriza la compatibilidad. Antes de exponer un servidor SSH en la DMZ o en la zona de gestión, debemos endurecer `/etc/ssh/sshd_config`:


```Plaintext
# /etc/ssh/sshd_config — Configuración endurecida de producción

# 1. Reducir ruido de bots (medida complementaria, no sustitutiva)
Port 2222

# 2. Prohibir acceso directo del superusuario (obligar a entrar como usuario nominal y usar sudo)
PermitRootLogin no

# 3. Forzar autenticación exclusiva por clave pública y desactivar contraseñas
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no

# 4. Principio de mínimo privilegio: restringir qué usuarios/grupos pueden entrar por SSH
AllowGroups ssh-admins

# 5. Mitigación de fuerza bruta y sesiones colgadas
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2

# 6. Deshabilitar reenvío gráfico innecesario
X11Forwarding no
```

> **Regla de oro del administrador remoto:** Antes de reiniciar el servicio tras editar `sshd_config`, ejecuta siempre **`sudo sshd -t`** para validar la sintaxis y **mantén abierta tu sesión SSH actual** mientras pruebas a entrar desde una segunda terminal. Un error tipográfico al reiniciar `sshd` en un servidor remoto puede dejarte fuera del sistema.

#### D. Servidor Bastión

Volviendo al diseño perimetral del Punto 1: si una empresa tiene 30 servidores en la red interna, **nunca abriremos 30 puertos SSH hacia Internet**. En su lugar, desplegamos un único servidor altamente endurecido en la DMZ denominado **Servidor Bastión** o **_Jump Host_**.

El administrador se conecta primero al bastión y, desde él, "salta" hacia los servidores internos. La forma moderna y segura de hacerlo en OpenSSH es mediante la opción **`ProxyJump` (`-J`)**:

``` Plaintext
[ Admin (WAN) ] ===(Túnel SSH 1)===> [ Bastión (DMZ) ] ===(Túnel SSH 2)===> [ Servidor BD (LAN) ]
 203.0.113.45                         172.16.10.5                            10.0.20.50
```


```Bash
# Salto directo en un solo comando sin dejar la clave privada en el bastión
ssh -J admin@172.16.10.5 dbadmin@10.0.20.50
```

Para el trabajo diario, esta topología se automatiza en el archivo local `~/.ssh/config` del administrador:


```Plaintext
Host bastion
    HostName 172.16.10.5
    User admin
    Port 2222
    IdentityFile ~/.ssh/id_ed25519

Host bd-interna
    HostName 10.0.20.50
    User dbadmin
    ProxyJump bastion
```

Con este archivo, basta escribir `ssh bd-interna`. **Ventaja crítica de seguridad:** Con `ProxyJump`, el túnel hacia el servidor interno se cifra de extremo a extremo desde el ordenador del administrador; el servidor bastión solo reenvía paquetes cifrados y **nunca tiene acceso a la clave privada ni al contenido de la sesión** (a diferencia de técnicas antiguas como copiar claves al bastión o abusar de _Agent Forwarding_).

#### E. Redirección de puertos (_Port Forwarding_ / Túneles SSH)

SSH no solo sirve para abrir terminales: permite encapsular cualquier conexión TCP dentro de un túnel cifrado. Existen tres modalidades clave:

1. **Redirección Local (_Local Port Forwarding_, `-L`):** Permite acceder desde nuestro equipo a un servicio interno que **no está expuesto al exterior** (por ejemplo, un panel web de monitorización o una base de datos que solo escucha en la LAN o en `127.0.0.1`). "Local" no se refiere a dónde está el servidor de destino, sino a dónde se abre la puerta de entrada del túnel.
    
    - **Sintaxis:** `ssh -L [puerto_local]:[ip_destino_final]:[puerto_destino_final] usuario@bastion`
        
    - **Ejemplo práctico:** Acceder al panel web interno `[http://10.0.20.50:8080](http://10.0.20.50:8080)` mapeándolo en nuestro puerto local `9000`:
        
        
        ```Bash
        ssh -N -L 9000:10.0.20.50:8080 admin@172.16.10.5
        ```
        
        _(La opción `-N` indica que no queremos abrir shell interactiva, solo mantener el túnel abierto)._ Al abrir `http://localhost:9000` en nuestro navegador, el tráfico entra por nuestro puerto 9000, viaja cifrado por SSH hasta el bastión y este lo entrega al puerto 8080 de `10.0.20.50`.
        
2. **Redirección Remota (_Remote Port Forwarding_, `-R`):** Funciona en sentido inverso: abre un puerto en el servidor remoto y reenvía todo el tráfico que llegue a él hacia un equipo de nuestra red local.
    
    - **Sintaxis:** `ssh -R [puerto_remoto]:[ip_local]:[puerto_local] usuario@servidor_remoto`
        
    - **Uso y riesgo:** Es útil para dar soporte temporal a un equipo detrás de un cortafuegos o NAT sin abrir puertos entrantes. Sin embargo, también es una técnica muy usada por atacantes para crear **túneles inversos** y saltar el cortafuegos perimetral; por ello, en producción suele deshabilitarse (`AllowTcpForwarding no` o `GatewayPorts no`) salvo en bastiones autorizados.
        
3. **Redirección Dinámica (_Dynamic Port Forwarding_, `-D`):** Convierte la conexión SSH en un **proxy SOCKS5** local (`ssh -N -D 1080 admin@172.16.10.5`). Al configurar el navegador para usar `localhost:1080` como proxy SOCKS5, toda la navegación web sale cifrada a través del bastión, permitiendo alcanzar múltiples servidores web internos sin tener que crear un túnel `-L` para cada uno.
    
![](../../Pasted%20image%2020261130084849.png)

### 2.3. Acceso gráfico seguro: RDP sobre túneles seguros y pasarelas de escritorio remoto

En entornos con servidores Windows Server o puestos de trabajo corporativos, la administración gráfica se realiza habitualmente mediante **RDP (Remote Desktop Protocol)**, que utiliza el puerto **3389 (TCP/UDP)**.

#### El riesgo crítico de exponer RDP directamente a Internet

Publicar el puerto `3389` directamente en el router o cortafuegos perimetral hacia Internet es una de las principales causas de infecciones por _ransomware_ en empresas:

- Los bots automatizados escanean constantemente el puerto 3389 en busca de objetivos para lanzar ataques masivos de fuerza bruta y _credential stuffing_.
- Históricamente, RDP ha sufrido vulnerabilidades críticas de ejecución remota de código previas a la autenticación (como _BlueKeep_, CVE-2019-0708).
    

#### Medidas obligatorias para asegurar el acceso gráfico remoto

1. **Endurecimiento del propio protocolo RDP (NLA y TLS):** Antes de permitir cualquier conexión RDP, incluso interna, debe estar habilitada la **Autenticación a Nivel de Red (NLA - _Network Level Authentication_)**. Sin NLA, el servidor Windows carga la pantalla de inicio de sesión gráfica completa antes de verificar quién es el usuario, consumiendo recursos (riesgo de DoS) y exponiendo la pila gráfica a vulnerabilidades. Con NLA, el cliente debe autenticarse previamente mediante CredSSP/TLS antes de iniciar la sesión remota.
    
2. **Encapsulación de RDP sobre túnel seguro (SSH o VPN):** Si un administrador necesita gestionar un Windows Server interno (`10.0.20.15:3389`) desde el exterior sin exponer el puerto 3389 en el perímetro, puede reutilizar exactamente el **Local Port Forwarding de SSH** visto en el apartado anterior:
    
    ```Bash
    # Abrir túnel cifrado hacia el puerto RDP del Windows Server interno
    ssh -N -L 13389:10.0.20.15:3389 admin@172.16.10.5
    ```
    
    A continuación, el administrador abre su cliente de Escritorio Remoto (`mstsc` en Windows o `Remmina` en Linux) y se conecta a **`localhost:13389`**. El tráfico RDP nunca toca Internet directamente; viaja protegido dentro del túnel SSH (o, como veremos en el Bloque 3, dentro de una VPN corporativa).
    
3. **Pasarelas de Escritorio Remoto (_RD Gateway_ y Bastiones Web):** Cuando el acceso gráfico no es solo para dos administradores, sino para decenas de teletrabajadores, gestionar túneles SSH manuales no escala. En entornos empresariales se despliegan **pasarelas en la DMZ**:
    
    - **Microsoft Remote Desktop Gateway (RD Gateway):** Se ubica en la DMZ y expone únicamente el puerto **HTTPS (443/TCP)**. Encapsula el tráfico RDP dentro de TLS/HTTPS, exige autenticación (integrable con Active Directory y MFA) y aplica políticas de autorización (_CAP_ para quién puede conectar y _RAP_ para a qué equipos internos puede llegar). Al usar el puerto 443, atraviesa sin problemas la mayoría de cortafuegos corporativos o redes de hoteles.
        
    - **Pasarelas Web _Clientless_ (ej. Apache Guacamole):** Se despliegan en la DMZ y permiten al usuario conectarse desde un simple navegador web mediante **HTTPS**. La pasarela traduce internamente la sesión a RDP, SSH o VNC hacia los equipos de la LAN, centralizando el control de acceso, la autenticación multifactor (MFA) y la grabación en vídeo de sesiones administrativas para auditoría.
        

![](../../Pasted%20image%2020261130085054.png)

## 3. Redes Privadas Virtuales (VPN) y Pasarelas de Acceso Remoto

Cuando un teletrabajador necesita acceder de forma transparente a decenas de recursos internos o cuando una empresa necesita interconectar de forma permanente dos sedes físicas separadas por cientos de kilómetros, abrir túneles SSH por cada puerto deja de ser viable.

Aquí entran en juego las **Redes Privadas Virtuales (VPN)**: tecnologías que extienden una red privada a través de una red pública e insegura (Internet), creando un túnel cifrado que permite a los equipos comunicarse como si estuvieran conectados físicamente al mismo _switch_ corporativo.

### 3.1. Concepto de VPN: modalidades y comparativa frente a líneas dedicadas

Una **VPN (_Virtual Private Network_)** encapsula y cifra paquetes de red originales dentro de nuevos paquetes que pueden viajar por Internet. Para lograrlo de forma segura, toda VPN profesional debe garantizar cuatro pilares criptográficos:

- **Confidencialidad:** Cifrado simétrico de los datos en tránsito (AES-GCM, ChaCha20) para impedir la lectura mediante _sniffing_.
    
- **Integridad:** Códigos de autenticación de mensajes (HMAC / Poly1305) que garantizan que ningún paquete ha sido alterado en el camino.
    
- **Autenticación:** Verificación estricta de la identidad de los extremos (certificados X.509, claves públicas o claves precompartidas).
    
- **Protección contra repetición (_Anti-Replay_):** Números de secuencia que impiden a un atacante capturar paquetes cifrados y reenviarlos más tarde.


**Modalidades de despliegue VPN**

|**Característica**|**Remote Access (Acceso Remoto / Roadwarrior)**|**Site-to-Site (Sitio a Sitio)**|
|---|---|---|
|**Escenario típico**|Teletrabajadores, comerciales o administradores conectándose desde casa, hoteles o redes móviles.|Interconexión permanente entre la sede central y delegaciones, almacenes o redes _cloud_ (AWS/Azure).|
|**Extremos del túnel**|Un **equipo cliente** (portátil/móvil con software cliente VPN) contra la **Pasarela VPN** de la empresa.|Dos **Pasarelas VPN / Routers perimetrales** conectados entre sí.|
|**Transparencia**|El usuario debe iniciar sesión manualmente (habitualmente con MFA) cada vez que necesita entrar.|**Totalmente transparente** para los usuarios finales: el tráfico se enruta automáticamente entre sedes.|
|**Direccionamiento**|El servidor asigna una IP virtual dinámica de un _pool_ VPN al cliente (ej. `10.8.0.6`).|Se enrutan subredes privadas completas entre sí (ej. `10.10.0.0/24` $\leftrightarrow$ `10.20.0.0/24`).|

**Comparativa: VPN sobre Internet frente a Líneas Dedicadas**

Históricamente, las empresas conectaban sus sedes alquilando **líneas dedicadas** o circuitos privados (como **MPLS**) a un operador de telecomunicaciones. Hoy en día, las VPN sobre Internet compiten directamente con ellas:

|**Criterio**|**VPN sobre Internet**|**Línea Dedicada / MPLS**|
|---|---|---|
|**Coste**|Muy bajo (aprovecha cualquier conexión a Internet existente).|Muy elevado (cuota mensual fija por enlace y distancia).|
|**Escalabilidad y rapidez**|Inmediata: desplegar una nueva sede o 50 teletrabajadores lleva horas.|Lenta: requiere obra civil o aprovisionamiento del operador (semanas/meses).|
|**Seguridad (Cifrado)**|**Nativa y obligatoria** de extremo a extremo.|Aislamiento lógico a nivel de operador, pero **sin cifrado por defecto** (requiere cifrado adicional si se exige confidencialidad estricta).|
|**Calidad de Servicio (QoS / Latencia)**|**Sin garantías (Best-Effort):** depende de la congestión de Internet.|**SLA garantizado:** ancho de banda dedicado, latencia baja y estable (crítico para VoIP o replicación síncrona).|

### 3.2. VPN a nivel de red (Capa 3): IPSec y WireGuard

Las VPN de Capa 3 operan directamente en el núcleo del sistema operativo (nivel IP), encapsulando paquetes IP completos. Son el estándar para enlaces _Site-to-Site_ y cada vez más populares en acceso remoto por su altísimo rendimiento.

**A. IPSec (Internet Protocol Security)**

IPSec no es un único protocolo, sino una **suite de estándares (IETF)** diseñada para asegurar comunicaciones IP. Su arquitectura se apoya en tres decisiones técnicas clave:

1. **Protocolos de seguridad (AH vs. ESP):**
    
    - **AH (_Authentication Header_, protocolo IP 51):** Proporciona autenticación e integridad de la cabecera IP y los datos, pero **no cifra** el contenido. Además, al firmar la cabecera IP original, **se rompe si hay NAT** en el camino. Apenas se usa hoy en día.
        
    - **ESP (_Encapsulating Security Payload_, protocolo IP 50):** Es el estándar actual. Proporciona **cifrado (confidencialidad)**, integridad y autenticación. Además, soporta **NAT Traversal (NAT-T)** encapsulando ESP dentro de **UDP puerto 4500**.
        
2. **Modos de operación (Transporte vs. Túnel):**
    
    - **Modo Transporte:** Solo cifra la carga útil (_payload_) del paquete IP, manteniendo intacta la cabecera IP original. Se usa únicamente en comunicaciones directas **host a host** (extremo a extremo).
        
    - **Modo Túnel:** Cifra el **paquete IP completo** (incluida su cabecera original con IPs privadas) y le antepone una **nueva cabecera IP externa** con las IPs públicas de las pasarelas. Es el modo obligatorio para **VPN Site-to-Site**.
        
3. **Negociación de claves: IKEv2 (_Internet Key Exchange v2_, UDP 500 / 4500):** Antes de enviar datos por ESP, los dos extremos deben autenticarse y acordar algoritmos y claves simétricas (creando las **Asociaciones de Seguridad o SA**). **IKEv2** realiza esta negociación en dos fases rápidas (intercambio `IKE_SA_INIT` con Diffie-Hellman e `IKE_AUTH` para autenticación), soportando además reconexión rápida en dispositivos móviles (_MOBIKE_).

**B. WireGuard: la VPN moderna de Capa 3**

**WireGuard** ha revolucionado las VPN en los últimos años y está integrado de forma nativa en el **kernel de Linux** (desde la versión 5.6). Frente a las cientos de miles de líneas de código de IPSec u OpenVPN, WireGuard ocupa apenas ~4.000 líneas, lo que facilita enormemente su auditoría de seguridad.

- **Criptografía fija y moderna (_Opinionated_):** No permite negociar algoritmos débiles o antiguos. Utiliza siempre **Curve25519** (intercambio de claves), **ChaCha20** (cifrado), **Poly1305** (autenticación) y **BLAKE2s** (hash).
    
- **Modelo de claves idéntico a SSH:** Cada nodo (_peer_) tiene una clave privada y una pública. No requiere una compleja infraestructura de certificados (PKI).
    
- **Silencioso por diseño (_Stealth_):** Opera sobre **UDP** (habitualmente `51820/UDP`). Si recibe un paquete de un equipo cuya clave pública no conoce, **no responde absolutamente nada** (ni siquiera un error), haciéndolo invisible ante escaneos de puertos.
    
- **_Cryptokey Routing_:** Asocia cada clave pública a las IPs internas permitidas (`AllowedIPs`).


```Ini, TOML
# Ejemplo de configuración en el servidor (/etc/wireguard/wg0.conf)
[Interface]
Address = 10.66.66.1/24
ListenPort = 51820
PrivateKey = <CLAVE_PRIVADA_DEL_SERVIDOR>

# Cliente 1 (Portátil del administrador)
[Peer]
PublicKey = <CLAVE_PUBLICA_DEL_CLIENTE>
AllowedIPs = 10.66.66.2/32
```

### 3.3. VPN a nivel de transporte/aplicación (Capa 4/7): SSL/TLS VPN y OpenVPN

Las VPN basadas en **SSL/TLS** operan en espacio de usuario sobre los protocolos **TCP o UDP**. Su gran ventaja histórica es la **compatibilidad con cortafuegos restrictivos**: si una VPN SSL/TLS escucha en el puerto **443/TCP**, su tráfico se asemeja al de una navegación HTTPS normal y atraviesa sin problemas redes de hoteles, aeropuertos o cortafuegos corporativos que bloquean IPSec o WireGuard.

**OpenVPN: arquitectura y modos de interfaz (`TUN` vs. `TAP`)**

**OpenVPN** es la implementación de código abierto más extendida en entornos empresariales. Crea una interfaz de red virtual en el sistema operativo que puede trabajar en dos modos:

- **Modo `TUN` (Capa 3 — Enrutado):** Crea un túnel IP punto a punto. Es el modo **recomendado en el 95 % de los casos** porque es mucho más eficiente y no propaga tráfico _broadcast_ innecesario por el túnel.
    
- **Modo `TAP` (Capa 2 — Puenteado / _Bridge_):** Emula una tarjeta Ethernet completa (tramas con direcciones MAC). Solo se usa si se necesitan protocolos antiguos no enrutables que dependan de _broadcast_ de capa 2.

>Nota: Aunque OpenVPN soporta TCP/443 para atravesar cortafuegos estrictos, siempre que sea posible se recomienda configurarlo sobre **UDP/1194** para evitar el problema conocido como **TCP Meltdown** —retransmisiones duplicadas cuando se encapsula TCP dentro de otro túnel TCP—)._


**Infraestructura de Clave Pública (PKI) y Certificados X.509**

A diferencia de WireGuard, el despliegue profesional de OpenVPN se apoya en una **PKI (_Public Key Infrastructure_)** propia (habitualmente gestionada con **Easy-RSA**):

1. **Autoridad de Certificación (CA):** Es la entidad raíz de confianza de la empresa (`ca.crt` y `ca.key`). Su clave privada **debe guardarse offline**; cualquiera que la posea podría emitir certificados válidos para entrar a la red.
    
2. **Certificado del Servidor (`server.crt` / `server.key`):** Firmado por la CA. Permite a los clientes verificar que realmente se están conectando al servidor VPN legítimo de la empresa.
    
3. **Certificados de Cliente (`empleado1.crt` / `empleado1.key`):** Cada usuario recibe su propio certificado único firmado por la CA.
    
4. **Lista de Revocación de Certificados (`CRL - crl.pem`):** Si un empleado abandona la empresa o le roban el portátil, el administrador revoca su certificado y actualiza la `CRL` en el servidor OpenVPN. El servidor rechazará instantáneamente ese certificado sin afectar al resto de trabajadores.

![](../../Pasted%20image%2020261203082825.png)

### 3.4. Diseño de una pasarela VPN (_VPN Gateway_): enrutamiento, NAT y control de acceso

Instalar WireGuard u OpenVPN y lograr que el cliente haga `ping` a la IP virtual del servidor VPN (`10.8.0.1`) es solo la mitad del trabajo. Para que el cliente VPN pueda alcanzar los servidores reales de la **LAN interna** (por ejemplo, `10.0.20.50`), el servidor Linux debe comportarse como un **router y cortafuegos** (_VPN Gateway_).

Esto exige configurar tres piezas fundamentales en el sistema operativo:

1. **Activación del enrutamiento (_IP Forwarding_)**

Por defecto, Linux descarta cualquier paquete que llegue por una interfaz (`wg0` o `tun0`) y vaya dirigido a una IP que no es suya (como la LAN en `eth1`). Debemos habilitar el reenvío de paquetes en el kernel:

```Bash
# Activación temporal inmediata
sudo sysctl -w net.ipv4.ip_forward=1

# Activación permanente en /etc/sysctl.d/99-vpn-forward.conf
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-vpn-forward.conf
sudo sysctl --system
```

2. **Enrutamiento de retorno o NAT (`MASQUERADE`)**

Cuando un paquete del cliente VPN (`10.66.66.2`) llega al servidor interno de la LAN (`10.0.20.50`), el servidor interno necesita saber **por dónde devolver la respuesta**. Existen dos soluciones arquitectónicas:

- **Opción A — Enrutamiento estático (Ideal en producción):** En el router principal de la LAN se añade una ruta estática indicando que la red `10.66.66.0/24` es alcanzable a través de la IP de la pasarela VPN. _Ventaja:_ Los logs de los servidores internos ven la IP VPN real de cada usuario (máxima trazabilidad).
    
- **Opción B — NAT de origen (`MASQUERADE`):** Si no tenemos control sobre el router de la LAN, la pasarela VPN traduce la IP del cliente VPN por su propia IP de la interfaz LAN (`eth1`):
    
    ```Bash
    # Enmascarar el tráfico procedente de la red VPN al salir hacia la LAN (eth1)
    sudo iptables -t nat -A POSTROUTING -s 10.66.66.0/24 -o eth1 -j MASQUERADE
    ```

3. **Control de acceso hacia la red interna (Política de Mínimo Privilegio)**

Un error gravísimo y muy común es dar acceso total a toda la LAN a cualquier usuario que se conecte por VPN. Una pasarela VPN bien diseñada aplica **filtrado estricto en la cadena `FORWARD`** del cortafuegos:

- **Split Tunneling vs. Full Tunneling:**
    
    - **_Full Tunnel_:** Todo el tráfico del cliente (incluida su navegación a Internet) pasa por la VPN corporativa. Mayor control y seguridad en Wi-Fis públicas, pero consume mucho ancho de banda en la sede.
        
    - **_Split Tunnel_:** Solo el tráfico dirigido a las subredes de la empresa (`10.0.20.0/24`) entra al túnel; el resto sale directamente por el Internet del usuario.
        
- **Reglas de cortafuegos (`FORWARD`):** Política por defecto `DROP` y apertura exclusiva por perfil de usuario/servicio:


```Bash
# 1. Permitir tráfico de retorno de conexiones ya establecidas
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# 2. Permitir al cliente VPN (10.66.66.2) acceder SOLO al servidor web interno (puerto 443)
sudo iptables -A FORWARD -i wg0 -o eth1 -s 10.66.66.2 -d 10.0.20.50 -p tcp --dport 443 -j ACCEPT

# 3. Bloquear cualquier otro intento hacia la LAN (si la política por defecto no es DROP)
sudo iptables -A FORWARD -i wg0 -o eth1 -j DROP
```

![](../../Pasted%20image%2020261203083057.png)


>[!NOTE] Ejercicio:
>Para cada uno de estos escenarios justifica qué tecnología (IPSec, WireGuard u OpenVPN) y qué modalidad elegiríais:
>
>1. **Un comercial que viaja por aeropuertos y hoteles con Wi-Fis muy restrictivas** que bloquean todo salvo puertos web.
>    
>2. **Dos delegaciones fijas con routers corporativos Cisco/pfSense** que necesitan compartir subredes de forma transparente para los empleados.
>    
>3. **Un equipo de 5 administradores de sistemas en Linux** que necesitan máximo rendimiento, mínima latencia y simplicidad sin mantener una PKI.


