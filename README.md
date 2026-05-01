# The Sovereign Quant (Algorithmic Trading Terminal)

![Sovereign Quant](https://img.shields.io/badge/Status-Active-brightgreen)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

**The Sovereign Quant** is a high-performance, single-file Risk Management & Algorithmic Predictive Dashboard. Built entirely with vanilla web technologies and zero external dependencies, it streams real-time cryptocurrency tick data directly from Binance and visualizes complex mathematical models on the fly.

[**🔗 View Live Demo**](https://mariakotov.github.io/algorithmic-trading-terminal/)

---

## 🚀 Key Features

*   **Zero-Dependency Architecture**: Entirely self-contained in a single HTML5 file. No React, no Chart.js—just pure performance.
*   **Real-Time Data Streaming**: Connects directly to Binance Public WebSockets (`wss://stream.binance.com`) for live BTC/USDT trade data with microsecond latency.
*   **Custom SVG Charting Engine**: A proprietary, lightweight SVG rendering engine built from scratch that dynamically draws price paths and linear regressions at 60FPS.
*   **Predictive Mathematics (VaR & Linear Regression)**: 
    *   Calculates 30-tick standard deviation (Volatility) and 95% Value at Risk (VaR).
    *   Projects future price corridors using Least Squares Linear Regression.
*   **Stress Test Simulator**: Real-time slider simulating sudden market crashes (up to -20%) and instantly recalculating risk exposure and updating SVG projections.
*   **Live Algorithmic Terminal**: A simulated terminal logging systemic events, WebSocket pings, and risk limit alerts.

---

## 🛠️ Tech Stack

*   **Frontend**: HTML5, Vanilla JavaScript (ES6+), CSS3
*   **Data Source**: Binance Public WebSockets API
*   **Design Language**: "Swiss Institutional" (Ultra-clean, dark mode, high contrast, #050505 backgrounds)
*   **Animations**: Custom CSS Transitions & Keyframes (GSAP-style micro-interactions)

---

## 🏁 Getting Started

To run this project locally:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/mariakotov/algorithmic-trading-terminal.git
    ```
2.  **Navigate to the directory:**
    ```bash
    cd algorithmic-trading-terminal
    ```
3.  **Run the application:**
    Open the `index.html` file in your browser. (No build step or local server required, thanks to the zero-dependency, WebSocket-based architecture).
    ```bash
    open index.html
    ```

---

## 👩‍💻 Author

Maria Kotov  
Information Systems & Business Administration Student | Tech Operations Professional  
Focusing on data-driven systems and functional digital solutions.

[LinkedIn](https://www.linkedin.com/in/maria-kotov-005116269/) | [GitHub](https://github.com/mariakotov)

---
*Crafted with precision for modern information systems.*
