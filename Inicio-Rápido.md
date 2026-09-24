# 🚀 Guía de inicio rápido

Cómo empezar a contribuir al proyecto **sin PC, sin hardware y sin experiencia previa**.

> Este proyecto se desarrolla 100% desde una tablet Android con Termux. Si tú también tienes solo un dispositivo móvil, estás en el lugar correcto.

## Nivel 0: solo un navegador

¿Ni siquiera tienes Termux? Empieza aquí:

1. Abre `felix_robot_simulator.html` (descárgalo del repo) en tu navegador
2. Juega con Félix: acarícialo, sorpréndelo, dúermele
3. Lee el código — es Python comentado en español

## Nivel 1: Termux en Android

```bash
# 1. Instala Termux (F-Droid, no Play Store)
# 2. Dentro de Termux:
pkg update && pkg install python git

# 3. Clona el repo
git clone https://github.com/luciano2-web/Luciano-Sarmiento.git
cd Luciano-Sarmiento

# 4. Corre el simulador de personalidad
python felix/personality.py
```

## Nivel 2: Google Colab (gratis)

1. Entra a [colab.research.google.com](https://colab.research.google.com)
2. Crea un notebook nuevo
3. Copia el contenido de `gatogpt_felix_colab.py` en una celda
4. Ejecuta — Colab da GPU gratis

## Nivel 3: contribuir código

1. Haz fork del repo
2. Crea tu rama:
```bash
git checkout -b feature/mi-mejora
```
3. Elige una issue con etiqueta `good first issue`
4. Escribe tu código
5. PR con descripción clara

**Mentoría real:** pregunta en los comentarios de la issue. Respondemos todas.

## Convenciones

- Comentarios en español o inglés (como te sientas cómodo)
- Tests para lógica nueva (`pytest`)
- Un PR = una funcionalidad

## ¿Te atascaste?

- Abre una discusión en [Discussions](https://github.com/luciano2-web/Luciano-Sarmiento/discussions)
- Comenta en la issue
- No existe la pregunta tonta

---

[Volver al inicio](Home)
