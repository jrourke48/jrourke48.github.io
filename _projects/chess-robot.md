---
title: "Chess Robot"
subtitle: "Autonomous chess-playing robotic arm"
order: 1
date: 2026-07-24
collection: projects
tech: "Python, OpenCV, python-chess, WebSockets"
github: "https://github.com/jrourke48/chess_robot"
# thumbnail: /images/projects/chess-robot.png   # square image, ~720x720
# header:: 
#   image: /images/projects/chess-robot-hero.png
---
A 4-DOF robotic arm that plays chess autonomously, built as a mechanical
engineering senior capstone project (Cal Poly ME 423). The robot watches the
board through a camera, works out what move the opponent played, validates the
resulting game state, plans a trajectory, and physically moves the piece with
an electromagnetic gripper.

## How it works

The system ties together five subsystems:

- **Computer vision** — ArUco marker board detection plus a neural network for
  classifying pieces
- **Robotics** — 4-DOF arm driven by servos with an electromagnetic gripper
- **Control** — real-time servo control and 5th-order spline trajectory planning
- **Game logic** — board state management and move validation via `python-chess`
- **Interface** — a WebSocket dashboard for live control, visualization and
  calibration

## Highlights

- Move detection from camera input, with manual entry as a fallback
- Real-time trajectory visualization on both a 2D board and a 3D workspace view
- Two-stage servo calibration with offset adjustment
- Handles checkmate, stalemate and pawn promotion
