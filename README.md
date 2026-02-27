## Creator/Dev: tubahxn

# Real-Time Stress Detection

This project is a real-time stress detection application that uses your webcam and facial landmark analysis to estimate your stress level based on facial expressions. It displays your stress level as Calm, Mild, or High, and updates every few seconds as your face changes.

## What is this project about?
- Uses your webcam to capture live video.
- Detects facial landmarks using MediaPipe.
- Calculates stress metrics (eyebrow raise, lip tension, head nod, symmetry, blink rate).
- Shows your current stress level (Calm, Mild, High) in real time.
- Visualizes metrics and stress level in a simple GUI.

## How to fork and run it
1. **Fork this repository** on GitHub (click the "Fork" button at the top right of the repo page).
2. **Clone your fork** to your computer:
   ```
   git clone https://github.com/YOUR-USERNAME/stress.git
   cd stress
   ```
3. **Set up a Python virtual environment (recommended):**
   ```
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```
4. **Install dependencies:**
   ```
   pip install -r requirements.txt
   ```
5. **Run the app:**
   ```
   python app/main.py
   ```

## Requirements
- Python 3.8+
- Webcam
- See requirements.txt for Python packages

---
Made with ❤️ by tubakhxn

