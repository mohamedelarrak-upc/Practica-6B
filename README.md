# Práctica 6B — Lectura y escritura en tarjeta SD con ESP32

## Descripción

Este ejercicio implementa la comunicación con una **tarjeta microSD** a través del bus **SPI** del ESP32. El programa crea un archivo de texto en la SD, escribe una línea en él y, a continuación, lo abre en modo lectura e imprime su contenido por el puerto serie.

## Hardware necesario

| Componente | Cantidad |
|---|---|
| ESP32 (DevKit) | 1 |
| Módulo lector microSD (SPI) | 1 |
| Tarjeta microSD (formateada en FAT32) | 1 |
| Cables jumper | 6 |

## Conexionado

| Módulo SD | ESP32 |
|---|---|
| CS | GPIO 5 |
| SCK | GPIO 18 |
| MOSI | GPIO 23 |
| MISO | GPIO 19 |
| GND | GND |
| VCC | 5V o 3.3V (según módulo) |

> ⚠️ Formatear la tarjeta SD en **FAT32** antes de usarla.

## Software y dependencias

- **PlatformIO** con framework Arduino
- Librería `SD` (incluida en el core de Arduino para ESP32)

```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 9600
```

## Funcionamiento del código

1. Se inicializa el módulo SD con `SD.begin(CS_PIN)`, donde `CS_PIN = 5`.
2. Si la inicialización falla, se imprime un error y se detiene la ejecución.
3. Se abre `archivo.txt` en modo escritura (`FILE_WRITE`). Si no existe, se crea automáticamente; si ya existe, el texto se añade al final.
4. Se escribe una línea de texto y se cierra el archivo para asegurar que los datos se guardan físicamente.
5. Se vuelve a abrir el mismo archivo en modo lectura y se imprime su contenido byte a byte por el puerto serie.
6. El `loop()` queda vacío: toda la acción ocurre una única vez en `setup()`.

## Salida esperada por el puerto serie

```
Iniciando SD ...
✅ Inicializacion exitosa.
Creando/Escribiendo en archivo.txt...
✅ Archivo escrito y guardado correctamente.

Leyendo el contenido de archivo.txt:
-------------------------
¡Hola! Este archivo ha sido creado directamente por el ESP32.
-------------------------
```

Si el programa se ejecuta varias veces, la línea de texto se acumula en el archivo porque `FILE_WRITE` abre en modo *append*.


## Explicación del bus SPI en este ejercicio

El módulo SD actúa como **esclavo SPI**. El ESP32 baja el pin CS (GPIO 5) a LOW para seleccionarlo y envía/recibe datos por las líneas MOSI/MISO sincronizadas con la señal de reloj SCK. La librería `SD` gestiona internamente los comandos del protocolo SD y el sistema de archivos FAT32, ofreciendo una API de alto nivel similar a la de un sistema de archivos convencional.