# Módulo 2: Análisis de tráfico propio con Wireshark y `tcpdump`

Analizar tu propio tráfico te permite ver en tiempo real qué envía y recibe tu computadora.

## 1. Instalación en Arch Linux

```bash
sudo pacman -S wireshark-qt tcpdump
```

Para poder capturar paquetes con tu usuario sin abrir Wireshark como `root`:

```bash
sudo usermod -aG wireshark $USER
```

*(Cierra sesión y vuelve a entrar para que el grupo se aplique).*

## 2. Cómo capturar solo tu tráfico

1. Abre **Wireshark**.
2. Selecciona tu interfaz activa (por ejemplo, `wlan0` para Wi-Fi o `lo` para tráfico local `localhost`).
3. Aplica un **filtro de visualización** arriba para ver solo lo que te interesa y no ruido de otros dispositivos.

## 3. Filtros esenciales de Wireshark

| Filtro | Qué muestra |
| :--- | :--- |
| `ip.addr == TU_IP` | Solo paquetes que entran o salen de tu IP local |
| `dns` | Consultas y respuestas DNS |
| `http` | Tráfico web sin cifrar (texto plano) |
| `tls` | Conexiones cifradas (HTTPS) |
| `tcp.port == 8080` | Tráfico en el puerto 8080 (útil para pruebas locales) |
| `arp` | Mensajes ARP en la red local |

## 4. Alternativa rápida en terminal (`tcpdump`)

```bash
# Ver consultas DNS de tu interfaz Wi-Fi (reemplaza wlan0 si tu interfaz se llama distinto)
sudo tcpdump -i wlan0 port 53 -n
```
