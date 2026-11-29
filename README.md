[README (3).md](https://github.com/user-attachments/files/35569353/README.3.md)
<div align="center">

# 📐 Software Modelling Studio

### Learn UML diagrams: theory, drawings, and worked examples

**ICT-3107: Software Engineering and Project Management**
Mawlana Bhashani Science and Technology University (MBSTU)

[![Live Demo](https://img.shields.io/badge/Live-Demo-38BDF8?style=for-the-badge&logo=githubpages&logoColor=white)](https://kobir079.github.io/Software-Modelling-Studio/)
![UML](https://img.shields.io/badge/UML-4%20Diagrams-A78BFA?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Canvas](https://img.shields.io/badge/Background-Live%20Node%20Network-34D399?style=for-the-badge)

</div>

---

## 🌐 Live Website

**[https://kobir079.github.io/Software-Modelling-Studio/](https://kobir079.github.io/Software-Modelling-Studio/)**

---

## 📖 About

Software Modelling Studio is a single-page study website about the four most used UML diagrams. For each diagram it gives a full theory section, a set of drawings, and a step-by-step worked example. Every diagram is drawn as SVG, so it stays sharp on any screen and needs no images.

---

## 🧭 What You Will Find

| # | Diagram | Type | Used in | Worked example |
|:-:|---|---|---|---|
| 1 | **Class** | Structural | Analysis and design | Daraz: customers, orders, products |
| 2 | **Use case** | Behavioural | Requirements | Pathao: requesting a ride |
| 3 | **Package** | Structural | Architecture | Storefront, order, inventory, gateway |
| 4 | **Sequence** | Interaction | Design | bKash: sending money |

---

## ✨ Features

Each diagram has three tabs:

| Tab | What it contains |
|---|---|
| 📘 **Theory** | Six numbered sections: what it is, background and purpose, main parts, notation at a glance, how to draw it step by step, and good practice with common mistakes |
| 📐 **Diagram** | A notation sheet, the classic textbook figures redrawn as SVG, and a worked example diagram |
| ✏️ **Example** | A written requirement, then the steps that turn it into the finished diagram |

### 🌌 New Background: "Living Diagram"

The plain grid background has been replaced with a three-layer animated background:

| Layer | What it does |
|---|---|
| 🌈 **Aurora glow** | Soft blue, violet, and green light that slowly drifts behind the page |
| ⚫ **Dot matrix** | A fine dot pattern that fades out toward the edges |
| 🕸️ **Live node network** | Small nodes (dots and tiny class boxes) float and link to each other like a UML diagram; move the mouse and nearby nodes connect to the pointer |

The animation pauses when the tab is hidden and stays still for users who turn on *reduced motion* in their system settings.

### Also included

- Dark theme with the new animated background
- Collapsible sections and shareable links for every tab (for example `#sequence-diagram`)
- Responsive layout that works on phones
- Keyboard-friendly, with visible focus
- Footer with author details and GitHub link
- One `index.html` file: no framework, no build step, no dependencies

---

## 🖼️ Diagrams Drawn in This Project

| Diagram | Drawings |
|---|---|
| **Class** | Five levels of class notation; associations and multiplicity; relationship symbols; Daraz example with inheritance, composition, and multiplicity |
| **Use case** | Mail order system; ATM notation sheet; Pathao example with `«include»` and `«extend»` |
| **Package** | AddressBook packages and dependencies; layered architecture; storefront example with an external gateway |
| **Sequence** | Login scenario with an `opt` fragment; bKash money transfer with activation bars, return messages, and an `alt` fragment |

The classic figures are redrawn from the course textbook and slides for study purposes.

---

## 🚀 Run Locally

No installation is needed.

```bash
git clone https://github.com/kobir079/Software-Modelling-Studio.git
cd Software-Modelling-Studio
```

Open `index.html` in any modern browser.

---

## ☁️ Deploy on GitHub Pages

1. Put `index.html` in the root of the repository.
2. Open **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
4. Click **Save**. The site goes live in a minute or two.

---

## 🗂️ Project Structure

```text
Software-Modelling-Studio/
├── index.html   # the whole website (HTML, CSS, JavaScript, SVG diagrams, canvas background)
└── README.md    # this file
```

---

## 🛠️ Built With

- HTML5, CSS3, and vanilla JavaScript
- Inline SVG for all diagrams
- HTML5 Canvas for the animated node-network background
- Google Fonts: Playfair Display, Inter, JetBrains Mono

---

## 👤 Author

**Md Kobir Hosen**
Student ID: IT24030
Department of Information and Communication Technology (ICT)
Mawlana Bhashani Science and Technology University

GitHub: [@kobir079](https://github.com/kobir079)

---

<div align="center">

Made for the Software Engineering and Project Management course, 2026

</div>
