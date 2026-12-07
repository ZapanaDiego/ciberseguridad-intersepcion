# Módulo 3: Práctica local segura (HTTP vs. HTTPS)

En esta práctica vas a comprobar en tu propia computadora (`localhost`, sin tocar el Wi-Fi de nadie) la diferencia entre tráfico sin cifrar y tráfico cifrado.

## Paso 1: Levantar un servidor HTTP de prueba en tu PC

En una terminal, ejecuta:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Esto crea un servidor web temporal que solo escucha en tu propia máquina (`127.0.0.1:8080`).

## Paso 2: Capturar en la interfaz `lo` (loopback)

1. Abre **Wireshark** y selecciona la interfaz **`lo`** (Loopback).
2. En la barra de filtro escribe: `http`

## Paso 3: Generar tráfico de prueba

En otra terminal, haz una petición simple:

```bash
curl "http://127.0.0.1:8080/?usuario=prueba&mensaje=hola_mundo"
```

## Paso 4: Observar el resultado

- En Wireshark verás el paquete `GET /?usuario=prueba&mensaje=hola_mundo HTTP/1.1` completamente legible en **texto plano**.
- Haz clic derecho sobre el paquete → **Follow** → **HTTP Stream** para ver toda la conversación tal como la vería un atacante.

## Paso 5: Comparar con HTTPS

1. Cambia la interfaz de Wireshark a tu Wi-Fi (por ejemplo, `wlan0`) y filtra por `tls`.
2. Abre cualquier sitio HTTPS en tu navegador.
3. Haz clic derecho → **Follow** → **TLS Stream**: verás que el contenido está completamente cifrado y no se puede leer.

> Al terminar, detén el servidor Python con `Ctrl + C`.
