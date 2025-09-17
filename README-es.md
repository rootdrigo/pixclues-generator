# 🎨 PixClues – Reduced Image Generator

**PixClues** es un generador de imágenes reducidas que transforma una imagen original en una representación simplificada usando únicamente los colores obtenidos de puntos aleatorios.  

La idea es que la nueva imagen se convierta en una pista visual (un *clue*), parte del juego de adivinanza donde el usuario debe identificar cuál era la pintura original.

---

## ✨ Funcionalidades

- 📤 Carga de una imagen desde el dispositivo.  
- 🎲 Selección de **N puntos aleatorios** en la imagen original.  
- 🎨 Obtención de los colores de esos puntos.  
- 🧩 Generación de una nueva imagen reducida como un **grid de bloques de colores**.  
- 📜 Preparado para integrarse con un futuro juego de adivinanza (PixClues).  

---

## 🛠 Tecnologías usadas

- **HTML5 Canvas API** – procesamiento de imágenes en el navegador.  
- **JavaScript (vanilla)** – lógica principal.  
- **CSS** – estilos básicos.  

---

## 🚀 Uso

1. Clona este repositorio:
   ```
   bash
   git clone https://github.com/rootdrigo/pixclues-generator.git
   cd pixclues-generator
   ```
2. Abra el archivo `index.html` en un navegador
3. Suba una imágen con el botón "Cargar"
4. Se mostrarán:
    - La imagen original en el primer canvas
    - La imagen reducida (grid de colores) en el segundo canvas

---

## 📸 Ejemplo

*TODO*

---

## 🎯 Sobre PixClues

Este generador es la primera pieza del proyecto PixClues, un juego interactivo en el que:
    - El sistema genera una versión reducida de una pintura famosa.
    - El usuario recibe esa imagen como pista y debe adivinar de qué pintura se trata.
    - Si acierta, gana puntos; si se rinde, el sistema revela la pintura original y los puntos seleccionados.

Este módulo se encargará únicamente de la generación visual, pero será integrado en una app web y móvil (React/React Native) con lógica de juego y rankings.
