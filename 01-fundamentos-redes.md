# Módulo 1: Fundamentos de redes

Para entender cómo ocurre una intercepción y cómo evitarla, primero hay que saber cómo viajan los datos desde tu equipo hasta un servidor.

## 1. Conceptos clave

- **Dirección IP:** Identificador lógico de un dispositivo en la red (por ejemplo, `192.168.1.15` en tu red local).
- **Dirección MAC:** Identificador físico de la tarjeta de red (Wi-Fi o Ethernet), usado dentro de la red local (LAN).
- **Puertos:** "Puertas" numeradas que distinguen servicios en un mismo equipo:
  - `80` → HTTP (sin cifrar)
  - `443` → HTTPS (cifrado con TLS)
  - `53` → DNS (resolución de nombres de dominio)
  - `22` → SSH (acceso remoto cifrado)
- **TCP vs. UDP:**
  - **TCP:** Conexión fiable con confirmación de entrega (web, SSH, correo).
  - **UDP:** Más rápido, sin confirmación previa (DNS, streaming, videojuegos).

## 2. Protocolos importantes para intercepción

- **ARP (Address Resolution Protocol):** Traduce una dirección IP a una dirección MAC dentro de tu red local. Es clave porque en ataques *Man-in-the-Middle* en LAN suele explotarse el *ARP spoofing*.
- **DNS (Domain Name System):** Traduce nombres como `ejemplo.com` a direcciones IP. Si no usas DNS cifrado (DoH/DoT), cualquiera en la red puede ver qué dominios consultas.
- **HTTP vs. HTTPS:**
  - **HTTP** envía los datos en **texto plano** (legible si se intercepta).
  - **HTTPS** envuelve HTTP dentro de **TLS**, cifrando el contenido para que un interceptor solo vea datos ilegibles.

## 3. Comandos básicos en Linux para ver tu propia red

```bash
# Ver tus interfaces de red y tu IP local
ip a

# Ver tu puerta de enlace (router)
ip route

# Ver la tabla ARP de tu equipo
ip neigh
```
