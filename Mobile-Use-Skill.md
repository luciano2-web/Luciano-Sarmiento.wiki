# 📱 Mobile Use Skill

Automatización de la interfaz gráfica de tablets Android directamente desde Termux.

> Permite que Hermes (o cualquier agente) controle la tablet: capturar pantallas, simular toques, navegar entre apps.

## Capacidades

| Función | Herramienta | Uso |
|---|---|---|
| Captura de pantalla | `termux-api` | Ver qué hay en pantalla |
| Simular toques | `input tap x y` | Clic en coordenadas |
| Deslizar | `input swipe` | Scroll, gestos |
| Texto | `input text` | Escribir en campos |
| Notificaciones | `termux-notification-list` | Leer avisos |
| Apps | `am start` | Abrir actividades |

## Requisitos

1. **Termux** (F-Droid o GitHub)
2. **Termux:API** app instalada
3. Permisos concedidos:
```bash
termux-setup-storage
```

## Ejemplo: abrir YouTube y buscar

```bash
# 1. Abrir la app
am start -n com.google.android.youtube/.HomeActivity

# 2. Esperar carga
sleep 3

# 3. Tocar el buscador (coordenadas aproximadas)
input tap 650 150

# 4. Escribir búsqueda
input text "gato robot"

# 5. Enter
input keyevent 66
```

## Ejemplo: capturar y analizar pantalla

```bash
# Captura
termux-camera-photo -c 0 foto.jpg

# O del framebuffer (sin cámara):
screencap /sdcard/pantalla.png

# El agente puede verla con visión
```

## Integración con agentes

Esta skill forma parte del conjunto de habilidades de Hermes Agent. El agente puede:

1. Ver la pantalla (captura → visión)
2. Decidir dónde tocar
3. Ejecutar el toque
4. Verificar el resultado

Bucle percepción → decisión → acción, sin root.

## Límites conocidos

- Coordenadas varían entre dispositivos (resolución/DPI)
- Apps bancarias bloquean `input` por seguridad
- Algunos elementos no exponen coordenadas estables

---

[Volver al inicio](Home)
