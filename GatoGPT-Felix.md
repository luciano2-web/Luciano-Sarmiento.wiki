# 🐱 GatoGPT Félix

Gato robot con asistente de IA integrado. También conocido como **GatoGPT**.

> Félix es un gato robot basado en ESP32 que conversa, escucha y expresa estados de ánimo. Nació como proyecto personal desarrollado íntegramente desde una tablet Android con Termux.

## Estado actual

| Aspecto | Estado |
|---|---|
| Diseño de personalidad | ✅ Completado (`felix/personality.py`) |
| Simulador HTML | ✅ Funcionando (`felix_robot_simulator.html`) |
| Versión Colab | ✅ Disponible (`gatogpt_felix_colab.py`) |
| App móvil | ✅ Código listo (`gatogpt_felix_mobile.py`) |
| Hardware físico | ⏳ Materiales pendientes de compra |

## Componentes del robot

| Componente | Especificación | Cantidad |
|---|---|---|
| ESP32 DevKit | Microcontrolador principal | 1 |
| Pantalla OLED 0.96" 128×64 I2C | Expresiones de Félix | 2 |
| Cables Dupont hembra-hembra | Conexiones | 20 |
| Parlante 4 Ω – 3 W | Voz | 1 |
| Protoboard | Prototipado | 1 |
| Power Bank USB | Alimentación móvil | 1 |
| Micrófono INMP441 I2S | Escucha | 1 |
| Cables USB | Alimentación/conexión | — |
| Dupont macho-macho | Extras (opcional) | 1 juego |
| Dupont macho-hembra | Extras (opcional) | 1 juego |

## Personalidad

Félix tiene 4 estados de ánimo implementados en `felix/personality.py`:

- **Feliz** — ronronea, quiere jugar
- **Curioso** — investiga, hace preguntas
- **Dormido** — bosteza, pide cinco minutos más
- **Tímido** — se esconde, mira de reojo

Cada estado tiene respuestas propias y caritas para las pantallas OLED (`=^.^=`, `=-.-=`).

## Arquitectura

```
┌─────────────┐     I2C      ┌──────────────┐
│   ESP32     │◄────────────►│ 2x OLED 0.96"│  expresiones
│  DevKit     │              └──────────────┘
│             │     I2S      ┌──────────────┐
│  (cerebro)  │◄─────────────│  INMP441     │  escucha
│             │              └──────────────┘
│             │   PWM/DAC    ┌──────────────┐
│             │─────────────►│ Parlante 4Ω  │  voz
└─────────────┘              └──────────────┘
      │
      │ Bluetooth Serial
      ▼
┌─────────────┐
│   Android   │  GatoGPT (Termux/Kivy)
│  (tablet)   │  cerebro conversacional
└─────────────┘
```

## Probar sin hardware

1. **Simulador HTML** — abre `felix_robot_simulator.html` en cualquier navegador
2. **Python** — `python3 felix/personality.py` (modo interactivo por terminal)
3. **Google Colab** — copia `gatogpt_felix_colab.py` en una celda

## Enlaces

- [Issue #8: Simulador Python](https://github.com/luciano2-web/Luciano-Sarmiento/issues/8)
- [Issue #10: Diseño de logo](https://github.com/luciano2-web/Luciano-Sarmiento/issues/10)
- [Issue #11: Comparativa de micrófonos](https://github.com/luciano2-web/Luciano-Sarmiento/issues/11)

---

[Volver al inicio](Home)
