# Autonomous Robot Car with Reinforcement Learning

A robot car that learns to drive and avoid obstacles through deep Q-learning, trained live on the physical car.

Course project for Robotics, Kuwait University (2025).

![Training progress](training_logs/Figure_1.png)

*Over about 420 training episodes, the average episode score rose from roughly −270 to around +400.*

## Overview

The car is built on a KUONGSHUN AD118 smart car kit. An Arduino reads the sensors and drives the motors, and a Raspberry Pi runs the learning agent and talks to the Arduino over serial.

Instead of hand-coding the driving logic, a **deep Q-network (DQN)** learns which action to take (forward, back, left, right) from sensor readings and a reward signal.

## How the learning works

**State:** what the agent sees at each step
- Ultrasonic distance, bucketed into 4 categories (very close, close, far, very far) and one-hot encoded
- 3 infrared line sensors (left, middle, right)
- Recent action and sensor history

**Reward:** two hand-designed reward matrices that score each transition from the previous state to the next
- Distance matrix: rewards moving away from obstacles and penalizes getting closer, with heavy penalties near collision
- IR matrix: rewards staying clear of boundary lines and penalizes crossing them

**Agent:** a small PyTorch network (two linear layers) trained with experience replay and an epsilon-greedy exploration schedule. The agent is adapted from [SnakeGameAI](https://github.com/vedantgoswami/SnakeGameAI) by V. Goswami and modified for real hardware and sensor input.

## Control interface

A Gradio web app (`GradioApp.py`) runs on the Pi:

- **Normal tab:** manual driving, line-follow mode, obstacle-avoid mode, motor calibration and speed control
- **ML tab:** start, pause and stop training, run inference, and create, load or delete saved models
- Training runs are logged to `training_logs/` as CSV files

When no Arduino is connected, the app switches to a **simulated serial** mode (`simulatedSerial.py`) that generates realistic sensor readings, so the training loop can be tested without hardware.

## Project structure

```
GradioApp.py          Main app: serial control, RL agent, reward logic and Gradio UI
model.py              Q-network and trainer (PyTorch)
simulatedSerial.py    Fake Arduino for testing without hardware
model/                Saved model checkpoints
training_logs/        Training run logs and plots
KUONGSHUN AD118.../   Car kit documentation and Arduino code
```

## Running it

```
./setup_env.sh        # Windows: setup_env.bat
pip install -r requirements.txt
./run_project.sh      # Windows: run_project.bat
```

Then open the Gradio link printed in the terminal.

## Tech

Python, PyTorch, Gradio, pySerial, Arduino (C), Raspberry Pi
