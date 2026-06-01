# 🌌 Sistema de Partículas 3D Interactivo en Tiempo Real

> Control por gestos de mano • Efectos visuales dinámicos • Formas animadas en Three.js

---

## ✨ Descripción

Un sistema de partículas 3D completamente interactivo construido con **Three.js**, que usa la **cámara web** del dispositivo para detectar y rastrear gestos de mano en tiempo real. El usuario puede controlar miles de partículas simplemente moviendo sus manos frente a la cámara: expandirlas, cambiar sus colores y alternar entre espectaculares plantillas de formas.

Todo funciona desde un único archivo **HTML autocontenido**, sin necesidad de instalación ni servidor.

---

## 🎮 Características Principales

- 🖐️ **Control por gestos de mano** — Detección en tiempo real usando la cámara web (MediaPipe Hands)
- 🌀 **Expansión dinámica** — Aleja o acerca las partículas con el movimiento de tus manos
- 🎨 **Cambio de color en vivo** — La posición y velocidad de tus gestos modulan el color del sistema
- 💡 **Renderizado 3D con Three.js** — Miles de partículas con iluminación y profundidad
- 📁 **Un solo archivo HTML** — Sin dependencias locales, sin frameworks, sin instalación

---

## 🌸 Plantillas de Formas

Cambia entre formas con gestos o teclas rápidas:

| Forma | Descripción |
|-------|-------------|
| ❤️ Corazón | Partículas que forman un corazón pulsante |
| 🌸 Flor | Pétalos generativos en espiral 3D |
| 🪐 Saturno | Planeta con anillos orbitales de partículas |
| 🎆 Fuegos artificiales | Explosiones con trayectorias físicas |
| ⭐ Estrella | Geometría estelar en rotación |
| 🌀 Galaxia | Espiral galáctica animada |
| 🌊 Ola | Campo de onda sinusoidal en 3D |
| 🔮 Esfera | Distribución esférica aleatoria |

---

## 🚀 Cómo Usar

### 1. Abrir el archivo

```bash
# Simplemente abre el archivo en tu navegador:
open index.html
```

> ⚠️ Asegúrate de permitir el acceso a la cámara cuando el navegador lo solicite.

### 2. Controles por Gestos

| Gesto | Acción |
|-------|--------|
| ✋ Palma abierta | Expande las partículas |
| ✊ Puño cerrado | Contrae las partículas |
| 👆 Un dedo hacia arriba | Cambia a la siguiente plantilla |
| 🤏 Pellizco | Ajusta el tamaño de partículas |
| ↔️ Mover mano horizontalmente | Cambia el color (tono) |
| ↕️ Mover mano verticalmente | Cambia el brillo |

### 3. Controles de Teclado (alternativos)

| Tecla | Acción |
|-------|--------|
| `Espacio` | Cambiar plantilla de forma |
| `←` / `→` | Plantilla anterior / siguiente |
| `R` | Restablecer posición de partículas |
| `C` | Cambiar esquema de color |
| `+` / `-` | Aumentar / reducir cantidad de partículas |

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Uso |
|------------|-----|
| [Three.js](https://threejs.org/) | Motor de renderizado 3D WebGL |
| [MediaPipe Hands](https://mediapipe.dev/) | Detección y seguimiento de gestos de mano |
| [WebGL](https://www.khronos.org/webgl/) | Aceleración gráfica por GPU |
| HTML5 + CSS3 + JavaScript | Sin frameworks adicionales |

---

## 📋 Requisitos

- Navegador moderno con soporte **WebGL** (Chrome, Firefox, Edge, Safari reciente)
- **Cámara web** funcional
- Permiso de acceso a la cámara concedido al navegador
- Conexión a internet (para cargar librerías desde CDN)

> 💡 Se recomienda usar **Google Chrome** para el mejor rendimiento de WebGL y MediaPipe.

---

## ⚙️ Configuración y Personalización

Dentro del archivo `index.html`, puedes ajustar las siguientes variables al inicio del script:

```javascript
const CONFIG = {
  particleCount: 5000,        // Cantidad de partículas
  particleSize: 2.5,          // Tamaño base de cada partícula
  animationSpeed: 1.0,        // Velocidad de animación global
  gestureSmoothing: 0.15,     // Suavizado del rastreo de mano (0–1)
  defaultTemplate: 'heart',   // Plantilla inicial al cargar
  colorScheme: 'rainbow',     // 'rainbow' | 'monochrome' | 'fire' | 'ocean'
};
```

---

## 📁 Estructura del Proyecto

```
/
└── index.html     # Aplicación completa (HTML + CSS + JS en un solo archivo)
└── README.md      # Este archivo
```

---

## 🖥️ Capturas de Pantalla

> *(Agrega aquí imágenes o GIFs del proyecto en acción)*

---

## 🐛 Solución de Problemas

**La cámara no se activa:**
- Verifica que el navegador tenga permiso para acceder a la cámara
- Intenta abrir el archivo desde `localhost` si hay problemas de seguridad CORS

**El rendimiento es bajo:**
- Reduce `particleCount` en la configuración
- Cierra otras pestañas que usen la GPU
- Usa Chrome para mejor aceleración WebGL

**Los gestos no se detectan bien:**
- Asegúrate de tener buena iluminación
- Mantén la mano a una distancia de 30–60 cm de la cámara
- Evita fondos con muchos colores similares al tono de piel

---

## 📜 Licencia

Este proyecto está disponible bajo la licencia **MIT**. Puedes usarlo, modificarlo y distribuirlo libremente.

---

## 🙌 Créditos

- Motor 3D: [Three.js](https://threejs.org/) — mrdoob & colaboradores
- Detección de manos: [MediaPipe](https://mediapipe.dev/) — Google

---

<p align="center">Hecho con ✨ partículas y gestos</p>