# Módulo 1: Fundamentos de redes (Guía detallada)

Para entender cómo funciona un **ataque de intercepción** (y cómo defenderte), necesitas dominar cómo se identifican los equipos, cómo viajan los datos y qué protocolos los protegen o los dejan expuestos.

---

## 1. Dirección IP: qué es y cómo extraerla

Una **dirección IP** (*Internet Protocol*) es el identificador lógico que permite que los paquetes de datos sepan **de dónde salen y a dónde van**.

### Tipos de IP que debes distinguir
- **IP privada (local):** Solo existe dentro de tu red doméstica o universitaria (por ejemplo, `192.168.1.15`, `10.0.0.8` o `172.16.0.5`). Tu router la asigna mediante **DHCP**.
- **IP pública:** Es la dirección con la que tu router sale a Internet (la asigna tu proveedor de Internet, como Movistar, Claro, Win, etc.).
- **IPv4 vs. IPv6:** IPv4 usa 4 números separados por puntos (`192.168.1.15`); IPv6 usa grupos hexadecimales más largos (`2800:200:...`).

### ¿Cómo se puede extraer / obtener una IP en Linux?

```bash
# 1. Ver tu IP privada (local) y tus interfaces de red (Wi-Fi, Ethernet, loopback)
ip -brief a

# 2. Ver la IP de tu router (puerta de enlace / gateway)
ip route | grep default

# 3. Ver tu IP pública (la que ven los servidores en Internet)
curl -s https://ifconfig.me && echo ""

# 4. Extraer la IP pública de un dominio web (resolución DNS)
dig +short example.com
# Alternativas si no tienes 'dig' instalado:
getent hosts example.com
ping -c 1 example.com
```

> **¿Cómo se relaciona con la intercepción?** Todo paquete lleva una IP de origen y una IP de destino. En redes locales, conocer las IPs activas y la IP del router es el primer paso para diagnosticar o auditar tu propia red.

---

## 2. Dirección MAC: qué es (no es una "red MAC")

Una **dirección MAC** (*Media Access Control*) **no es una red**, sino el **identificador físico único** asignado de fábrica a cada tarjeta de red (tu chip Wi-Fi, tu puerto Ethernet o tu Bluetooth).

- **Formato:** 6 pares de dígitos hexadecimales separados por dos puntos, por ejemplo: `a4:5e:60:c8:1f:3b`.
  - Los primeros 3 pares (`a4:5e:60`) son el **OUI** e identifican al fabricante (Intel, Apple, Realtek, etc.).
  - Los últimos 3 pares identifican a esa tarjeta específica.
- **Diferencia clave con la IP:**
  - **Dirección MAC (Capa 2 — Enlace):** Solo sirve **dentro de tu red local** (entre tu laptop y tu router/switch). No viaja por Internet.
  - **Dirección IP (Capa 3 — Red):** Sirve para enrutar paquetes **entre distintas redes** a través de todo Internet.

### Comandos en Linux para ver direcciones MAC

```bash
# Ver la dirección MAC de tus propias tarjetas de red (busca 'link/ether')
ip link show

# Ver la tabla ARP: qué IP corresponde a qué MAC en tu red local
ip neigh show
```

> **Relación con intercepción:** El protocolo **ARP** pregunta en tu Wi-Fi *"¿qué MAC tiene la IP del router?"*. Como ARP no tiene autenticación, en ataques de laboratorio (*ARP spoofing*) un atacante puede responder con su propia MAC para hacerse pasar por el router.

---

## 3. Puertos: ¿existen puertos cifrados y no cifrados? ¿Cómo sé cuáles existen?

Un **puerto** es un número del **`0` al `65535`** que identifica a qué programa o servicio dentro de una computadora va dirigido un paquete. Si la **IP** es la dirección de un edificio, el **puerto** es el número de departamento.

### Rangos oficiales de puertos (definidos por IANA)
- **0 – 1023 (Well-Known / Bien conocidos):** Reservados para servicios estándar del sistema (HTTP, HTTPS, SSH, DNS, etc.).
- **1024 – 49151 (Registered / Registrados):** Usados por aplicaciones específicas (bases de datos, servidores de juegos, proxies).
- **49152 – 65535 (Dynamic / Efímeros):** Puertos temporales que tu sistema operativo abre automáticamente cuando tú inicias una conexión saliente.

### ¿Existen puertos cifrados y no cifrados?
Técnicamente **el puerto en sí es solo un número**; lo que va cifrado o en texto plano es el **protocolo** que suele escuchar en ese puerto por convención:

| Servicio | Puerto sin cifrar (texto plano) | Puerto cifrado (seguro) | Riesgo si se intercepta sin cifrar |
| :--- | :--- | :--- | :--- |
| **Web** | `80` (HTTP) | `443` (HTTPS / TLS) | Se ven contraseñas, cookies y formularios |
| **Acceso remoto** | `23` (Telnet) | `22` (SSH) | Se ven usuario, contraseña y cada tecla escrita |
| **Transferencia de archivos** | `21` (FTP) | `22` (SFTP) / `990` (FTPS) | Se ven credenciales y archivos transferidos |
| **Correo (envío)** | `25` (SMTP) | `465` / `587` (SMTPS / STARTTLS) | Se lee el contenido del correo |
| **Correo (recepción)** | `110` (POP3) / `143` (IMAP) | `995` (POP3S) / `993` (IMAPS) | Se leen credenciales y mensajes |
| **DNS** | `53` (DNS clásico) | `853` (DoT) / `443` (DoH) | Se ven todos los sitios web que visitas |

### ¿Cómo saber qué puertos existen y cuáles están abiertos en tu equipo?

```bash
# 1. Ver la lista oficial de puertos conocidos instalada en tu propio Linux
less /etc/services
# Ejemplo: buscar el puerto de ssh o https
grep -E '^(http|https|ssh|dns|domain)\b' /etc/services

# 2. Ver qué puertos están escuchando AHORA MISMO en tu propia PC
# -t (TCP), -u (UDP), -l (listening/escuchando), -n (números), -p (proceso)
ss -tulnp
```

- **Registro oficial mundial en la web:** [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml).

---

## 4. HTTP vs. HTTPS: diferencia y cómo saber cuál se está usando

### Diferencia principal
- **HTTP (*Hypertext Transfer Protocol*):** Envía peticiones y respuestas en **texto plano** (puerto `80` por defecto). Si alguien intercepta el tráfico en la red, puede leer exactamente qué página abriste, qué escribiste en un formulario y tus cookies de sesión.
- **HTTPS (*HTTP Secure*):** Es el mismo protocolo HTTP, pero envuelto dentro de una capa de cifrado llamada **TLS** (*Transport Layer Security*, puerto `443` por defecto).
  - **Confidencialidad:** Cifra los datos para que un interceptor solo vea bytes ilegibles.
  - **Integridad:** Detecta si alguien intenta modificar el mensaje en el camino.
  - **Autenticidad:** Usa **certificados digitales** para confirmar que realmente hablas con el servidor legítimo y no con un impostor.

### ¿Cómo saber cuál se está usando?

1. **En el navegador:** Mira la barra de direcciones (`http://` vs. `https://`) y el icono de información/candado junto a la URL, donde puedes inspeccionar el certificado TLS.
2. **Desde la terminal con `curl`:**

```bash
# Ver las cabeceras de una respuesta HTTPS (incluye redirecciones con -L)
curl -I https://example.com

# Ver si un sitio HTTP redirige automáticamente a HTTPS (busca '301' o '302' y 'Location: https://...')
curl -I http://example.com
```

3. **Inspeccionar el certificado TLS de un servidor con `openssl`:**

```bash
# Muestra el certificado, quién lo emitió y la versión de TLS negociada
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | head -n 25
```

4. **En Wireshark:** El tráfico HTTP aparece etiquetado como `HTTP` (legible), mientras que HTTPS aparece como `TLSv1.2` o `TLSv1.3` (datos de aplicación cifrados).

---

## 5. TCP y UDP: qué son, diferencias y comandos en Linux

Ambos son protocolos de la **Capa 4 (Transporte)** encargados de llevar datos entre aplicaciones usando puertos, pero funcionan de forma muy distinta:

### TCP (*Transmission Control Protocol*)
- **Orientado a conexión:** Antes de enviar datos, establece una conexión formal llamada ***Three-Way Handshake*** (`SYN` → `SYN-ACK` → `ACK`).
- **Fiable y ordenado:** Confirma que cada paquete llegue, reenvía los que se pierdan y los ordena si llegan desordenados.
- **Usos típicos:** Web (HTTP/HTTPS), SSH, correo, descargas de archivos.

### UDP (*User Datagram Protocol*)
- **Sin conexión:** Envía los paquetes directamente sin saludo previo (*fire and forget*).
- **Rápido y ligero:** No reenvía paquetes perdidos ni verifica el orden, lo que reduce la latencia al mínimo.
- **Usos típicos:** Consultas DNS, videollamadas, streaming en vivo, videojuegos en línea, VPNs rápidas (WireGuard) y HTTP/3 (QUIC).

### Comandos en Linux para inspeccionar TCP y UDP

```bash
# Ver todas las conexiones TCP activas en tu equipo (con estado: LISTEN, ESTAB, etc.)
ss -tanp

# Ver todos los sockets UDP activos en tu equipo
ss -uanp

# Probar si un puerto TCP responde (ejemplo: puerto 443 de example.com)
nc -zv example.com 443

# Hacer una consulta DNS usando UDP (comportamiento por defecto de dig)
dig @1.1.1.1 example.com +short

# Hacer la misma consulta DNS forzando TCP
dig @1.1.1.1 example.com +tcp +short

# Capturar solo tráfico TCP o solo UDP en tu interfaz Wi-Fi (cambia wlan0 si es necesario)
sudo tcpdump -i wlan0 tcp -c 10 -n
sudo tcpdump -i wlan0 udp -c 10 -n
```

---

## 6. Páginas web públicas y repositorios de GitHub recomendados

### Documentación y guías web públicas
- **IANA — Registro oficial de puertos:** [iana.org/assignments/service-names-port-numbers](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml) — Fuente oficial para consultar cualquier número de puerto y protocolo.
- **Cloudflare Learning Center (Redes y Seguridad):**
  - [¿Qué es HTTPS?](https://www.cloudflare.com/learning/ssl/what-is-https/)
  - [¿Qué es DNS?](https://www.cloudflare.com/learning/dns/what-is-dns/)
  - [¿Qué es TCP/IP?](https://www.cloudflare.com/learning/ddos/glossary/tcp-ip/)
- **MDN Web Docs (en español):** [Documentación oficial de HTTP](https://developer.mozilla.org/es/docs/Web/HTTP) — Excelente referencia sobre cabeceras, códigos de estado y seguridad web.
- **Wireshark Docs:** [wireshark.org/docs](https://www.wireshark.org/docs/) — Manual oficial para aprender a leer paquetes y filtros.

### Repositorios públicos en GitHub para estudiar redes
- [iam-veeramalla/a-to-z-of-networking](https://github.com/iam-veeramalla/a-to-z-of-networking) — Guía paso a paso desde cero (IP, subnetting, OSI/TCP-IP, DNS, HTTP/HTTPS, VPN, proxies).
- [mikeroyal/Networking-Guide](https://github.com/mikeroyal/Networking-Guide) — Guía extensa sobre protocolos, redes cableadas/Wi-Fi, seguridad y herramientas.
- [nyquist/awesome-networking](https://github.com/nyquist/awesome-networking) — Lista curada de recursos, herramientas y simuladores de redes.
- [rohandeb2/Networking](https://github.com/rohandeb2/Networking) — Apuntes estructurados orientados a fundamentos sólidos (nivel CCNA / Network+).
