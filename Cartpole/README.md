# 🎯 PPO CartPole-v1 Reinforcement Learning

## Student Details

* **Name:** Vaibhav Kumar
* **Registration Number:** 23BCE11814
* **Application Number:** IN26010758
* **Batch:** 2B
* **Email:** [ursaring44@gmail.com](mailto:ursaring44@gmail.com)

---

## Overview

This project implements the Proximal Policy Optimization (PPO) algorithm to solve the CartPole-v1 environment using Stable-Baselines3.

The objective is to train an agent that learns how to balance a pole on a moving cart by maximizing the total reward through reinforcement learning.

---

## Environment

* **Environment:** CartPole-v1
* **Framework:** Gymnasium
* **Algorithm:** Proximal Policy Optimization (PPO)

### Observation Space

The environment provides four continuous values:

* Cart Position
* Cart Velocity
* Pole Angle
* Pole Angular Velocity

### Action Space

The agent can perform two actions:

* Move Left
* Move Right

---

## Project Workflow

1. Create the CartPole-v1 environment.
2. Initialize the PPO agent.
3. Train the agent for multiple timesteps.
4. Save the trained model.
5. Evaluate the trained policy.
6. Visualize the agent balancing the pole.
7. Plot the learning curve.

---

## Model Configuration

* **Algorithm:** PPO
* **Policy:** MLP Policy
* **Training Timesteps:** 50,000

---

## Performance

The trained agent learns to balance the pole for long durations by maximizing the cumulative reward.

The project includes:

* Trained PPO Model
* Evaluation Report
* Learning Curve
* Visual Testing

---

## Technologies Used

* Python
* Stable-Baselines3
* Gymnasium
* PyTorch
* Matplotlib

---

## Repository Structure

```text id="nmyhde"
CartPole-PPO/
│
├── train.py
├── evaluate.py
├── test.py
├── ppo_model.zip
├── learning_curve.png
├── evaluation_report.txt
├── README.md
└── .gitignore
```

---

## How to Run

### Install Dependencies

```bash id="xv9jot"
pip install "stable-baselines3[extra]" gymnasium matplotlib
```

### Train the Agent

```bash id="hyl88z"
python train.py
```

### Evaluate the Model

```bash id="b2c0vq"
python evaluate.py
```

### Test the Trained Agent

```bash id="w2cfu6"
python test.py
```

---

## Author

**Vaibhav Kumar**

B.Tech Computer Science and Engineering

VIT Bhopal University

Registration No.: 23BCE11814

Batch: 2B

---

⭐ This project was developed as part of the AI & ML coursework using Python, Stable-Baselines3, and Reinforcement Learning.
