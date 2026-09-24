# 📋 Preguntas frecuentes

## ¿Necesito saber programar para contribuir?

No. Hay issues de traducción (#9), diseño (#10) y documentación que no requieren código. Y las issues `good first issue` de código vienen con mentoría en comentarios.

## ¿Necesito comprar el ESP32 y los componentes?

No todavía. Todo el desarrollo actual (personalidad, simulador, app móvil) corre **sin hardware**. Los componentes se compran en la Fase 3 — mientras tanto, el simulador HTML y Python son suficientes.

## ¿Puedo contribuir desde el celular?

Sí — es la esencia del proyecto. El creador trabaja desde una tablet Android con Termux. Mira [Inicio Rápido](Inicio-Rápido) para los niveles.

## ¿Qué es exactamente GatoGPT vs Félix?

- **Félix** — el nombre del robot completo (hardware + software)
- **GatoGPT** — el cerebro conversacional (la parte de IA/chat)
- Ambos nombres refieren al mismo proyecto integral

## ¿Por qué un gato?

Por qué no 😼 — la personalidad felina (estados de ánimo, ronroneo, timidez) hace la interacción más natural y divertida que un asistente genérico. Y los gatos son el espíritu de internet.

## ¿Qué modelo de IA usa?

La versión Colab usa modelos de Hugging Face (transformers). El diseño es agnóstico: cualquier API compatible puede alimentar a Félix.

## ¿Cómo compilo la app Android?

Con Buildozer (ver `buildozer.spec` en el repo). Requiere Linux o WSL para compilar el APK — o puedes probar el código con Kivy Launcher en Android sin compilar.

## ¿Puedo usar partes del proyecto en mi propio robot?

Sí — revisa la licencia del repo. La personalidad y el protocolo Bluetooth son reutilizables.

## Encontré un bug, ¿qué hago?

1. Busca en [Issues](https://github.com/luciano2-web/Luciano-Sarmiento/issues) si ya está reportado
2. Si no, abre una issue con: qué esperabas, qué pasó, cómo reproducirlo

## ¿Cómo contacto al mantenedor?

- Discussions: presentaciones y preguntas
- Issues: bugs y funcionalidades
- La respuesta puede tardar — esto se mantiene desde una tablet 😅

---

[Volver al inicio](Home)
