# digitiq
DigitIQ is a pattern recognition program for math learning and building skills to more quickly process simple, everyday math equations. 


# ⚡ DigitIQ

**DigitIQ** is a high-performance, static web application designed to boost mental arithmetic speed and numerical fluidity. By leveraging **Rapid Serial Visual Presentation (RSVP)** and **Subitizing** techniques, DigitIQ trains the brain to recognize quantities and equations as singular "shapes" rather than sequential strings of data.

## 🌙 The Aesthetic: Midnight Luxury
DigitIQ features a high-contrast, distraction-free interface designed for deep focus:
- **Primary Background:** `#000000` (Pitch Black)
- **Primary Text:** `#FFFFFF` (Crisp White)
- **Accent Highlight:** `#8B0000` (Darker Red) — used for focal points and the "Shutter" effect.

---

## 🧠 The Science
The app is built on two core cognitive principles:
1. **Subitizing:** The ability to instantly "see" a quantity without counting. By flashing dot patterns for milliseconds, DigitIQ forces the brain to move from sequential counting to instant pattern recognition.
2. **Optimal Recognition Point (ORP):** Borrowing from speed-reading science, the app anchors every equation or pattern to a central focal point, reducing eye movement (saccades) and increasing processing speed.

---

## 🚀 Core Features

### 1. Pattern Recognition (Subitizing Mode)
- **Ten-Frame Logic:** Uses a 2x5 grid to flash random dot patterns (1-10).
- **Shutter Engine:** The visual disappears after a set duration (e.g., 800ms down to 200ms), challenging the user to "capture" the image.
- **Adaptive Difficulty:** Successive correct answers automatically decrease the shutter speed.

### 2. Flash Arithmetic (RSVP Mode)
- **Equation Anchoring:** Flashes addition/subtraction equations centered on the operator (+/-).
- **Speed Ramping:** Pushes the user to solve equations faster as the session progresses.

### 3. Smart Controls & Analytics
- **The "X" Key:** A physical or digital "Miss" button that instantly recalibrates speed if the user loses momentum.
- **Performance Mapping:** Uses **Chart.js** to generate a session recap, including a progress chart of your fastest recognition speeds.
- **Full-Screen Support:** Distraction-free mode for maximum focus.

---

## 🛠️ Technical Stack
- **Architecture:** Static Web App (SPA)
- **Frontend:** Vanilla JavaScript, HTML5, CSS3
- **Visualization:** [Chart.js](https://www.chartjs.org/) for session analytics.
- **Hosting:** Optimised for [Dreamhost](https://www.dreamhost.com/) or similar static hosting environments.
- **Development Tool:** Built via **Antigravity**.

---

## 📂 Installation & Deployment
Since DigitIQ is a static application, no backend or database is required.

1. **Clone the Repo:**
   ```bash
   git clone [https://github.com/yourusername/digitiq.git](https://github.com/yourusername/digitiq.git)
