# GYMA — Edge-AI Fitness & Form Coach

**GYMA** comes from the Megrelian word *"Jima"*, meaning **brother**. The goal is simple: act like a reliable gym brother watching your form so you don't get injured—without needing to pay for a personal trainer.

## The Problem
Most people working out at home or in local gyms can't afford a personal trainer. Training alone with bad form leads to real joint and back injuries, while existing fitness apps mostly just show pre-recorded videos instead of actually watching how you move.

## What GYMA Does
GYMA uses a standard smartphone or webcam to run real-time computer vision and pose estimation directly on the device:
- **Real-Time Joint Angle Tracking:** Measures key body angles during exercises (deadlifts, squats, push-ups, etc.) frame by frame.
- **Instant Form Feedback:** Detects form deviations early and flags corrections in real time.
- **Edge-First & Lightweight:** Runs directly in the browser on regular, budget smartphones without sending video feeds to the cloud.

## Tech Stack
- **Frontend:** HTML5, CSS3, JavaScript (`app.js`)
- **Pose Estimation / CV:** MediaPipe (on-device browser inference)

## Getting Started

1. Clone the repository:
   ```bash
   git clone [https://github.com/Lukacho08/GYMA.git](https://github.com/Lukacho08/GYMA.git)
   cd GYMA
