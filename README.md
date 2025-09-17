# 🎨 PixClues – Reduced Image Generator

**PixClues** is a reduced image generator that transforms an original image into a simplified representation using only the colors obtained from random dots.  

The idea is that the new image becomes a visual *clue*, part of the guessing game where the user must identify what the original painting was.

---

## ✨ Features

- 📤 Uploading an image from the device.  
- 🎲 Selection of **N random points** in the original image.  
- 🎨 Obtaining the colors of those points.  
- 🧩 Generation of a new reduced image as a **grid of colored blocks**.  
- 📜 Ready to integrate with a future guessing game (PixClues).  

---

## 🛠 Technologies used

- **HTML5 Canvas API** – image processing in the browser.  
- **JavaScript (vanilla)** – main logic.  
- **CSS** – basic styles.  

---

## 🚀 Usage

1. Clone this repository:
   ```
   bash
   git clone https://github.com/rootdrigo/pixclues-generator.git
   cd pixclues-generator
   ```
2. Open the `index.html` file in a browser
3. Upload an image using the "Upload" button
4. The following will be displayed:
    - The original image on the first canvas
    - The reduced image (color grid) on the second canvas

---

## 📸 Example

*TODO*

---

## 🎯 About PixClues

This generator is the first piece of the PixClues project, an interactive game in which:
    - The system generates a reduced version of a famous painting.
    - The user receives that image as a clue and must guess which painting it is.
    - If you guess correctly, you earn points; if you give up, the system reveals the original painting and the selected points.

This module will be responsible for visual generation only, but will be integrated into a web and mobile app (React/React Native) with game logic and rankings.
