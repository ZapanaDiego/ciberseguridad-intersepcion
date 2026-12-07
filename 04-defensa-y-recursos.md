# Módulo 4: Defensa, detección y recursos

## 1. Cómo defenderse de ataques de intercepción

- **HTTPS / TLS siempre:** Verifica el candado y evita ingresar credenciales en sitios HTTP.
- **HSTS:** Mecanismo que obliga al navegador a usar siempre HTTPS y evita ataques de degradación (*SSL stripping*).
- **DNS cifrado (DoH / DoT):** Evita que terceros en la red vean qué dominios consultas.
- **VPN en redes públicas:** Cifra todo tu tráfico antes de salir por un Wi-Fi abierto o desconocido.
- **Wi-Fi seguro:** Usar WPA2-AES o WPA3 en tu router, con contraseña fuerte y firmware actualizado.
- **2FA (Autenticación en dos pasos):** Protege tus cuentas incluso si una contraseña llegara a filtrarse.

## 2. Cómo seguir practicando de forma legal y segura

- **TryHackMe:** Rutas guiadas de *Pre Security*, *Networking* y *Wireshark*.
- **Cisco Skills for All:** Curso gratuito de *Networking Basics* e *Introduction to Cybersecurity*.
- **OverTheWire:** Retos prácticos de Linux y redes.
- **Laboratorio local con VMs:** Usar VirtualBox o QEMU con una red interna aislada (*Internal Network*) para practicar escenarios de detección y defensa sin salir a tu red real.

## 3. Notas personales de avance

- [ ] Completar Módulo 1 (Fundamentos de redes)
- [ ] Instalar Wireshark y capturar tráfico propio (Módulo 2)
- [ ] Hacer práctica `localhost` HTTP vs. HTTPS (Módulo 3)
- [ ] Probar filtros y documentar hallazgos propios aquí
