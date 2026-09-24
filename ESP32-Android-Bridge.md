# 🔗 ESP32-Android Bridge

Conexión Bluetooth entre microcontroladores ESP32 y dispositivos Android.

> El puente que permite al gato robot Félix hablar con el cerebro conversacional que corre en la tablet.

## Visión general

```
┌─────────────┐   Bluetooth    ┌─────────────┐
│    ESP32    │◄──────────────►│   Android   │
│  MicroPython│   Serial SPP   │  Termux/Py  │
└─────────────┘                └─────────────┘
     sensores                     GatoGPT
     actuadores                   logs, voz
```

## Stack tecnológico

- **Firmware**: MicroPython
- **App Android**: Python + Kivy
- **Comunicación**: Bluetooth Serial (SPP)
- **Terminal**: Termux

## Firmware base (MicroPython)

```python
# ble_uart.py — servidor Bluetooth Serial para ESP32
from machine import UART
import bluetooth

uart = UART(0, baudrate=9600)

def on_rx():
    if uart.any():
        cmd = uart.read().decode().strip()
        respuesta = procesar(cmd)  # lógica del robot
        uart.write(respuesta + "\n")
```

## App Android (Kivy)

```python
# bridge_app.py — cliente Bluetooth desde Android
from jnius import autoclass
BluetoothAdapter = autoclass('android.bluetooth.BluetoothAdapter')

adapter = BluetoothAdapter.getDefaultAdapter()
socket = adapter.getRemoteDevice("XX:XX:XX:XX:XX:XX")\
    .createRfcommSocketToServiceRecord(UUID)
```

## Comandos del protocolo

| Comando | Origen | Acción |
|---|---|---|
| `MOOD:happy` | Android → ESP32 | Cambia expresión OLED |
| `SPEAK:hola` | Android → ESP32 | Reproduce voz |
| `SENSOR:temp` | ESP32 → Android | Reporta lectura |
| `BATTERY` | Android → ESP32 | Consulta batería |

## Issues abiertas relacionadas

- [#5: Sensor integration for ESP32](https://github.com/luciano2-web/Luciano-Sarmiento/issues/5)
- [#7: Firmware flashing guide](https://github.com/luciano2-web/Luciano-Sarmiento/issues/7)

---

[Volver al inicio](Home)
