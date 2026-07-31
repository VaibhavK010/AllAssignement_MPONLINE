# 🌕 Autonomous Lunar Landing using Proximal Policy Optimization (PPO)

## Student Details

* **Name:** Vaibhav Kumar
* **Registration Number:** 23BCE11814
* **Application Number:** IN26010758
* **Batch:** 2B
* **Email:** [ursaring44@gmail.com](mailto:ursaring44@gmail.com)

---

## Overview

This project uses Deep Reinforcement Learning to train an autonomous spacecraft to land safely in the LunarLander-v3 environment. The agent is trained using the Proximal Policy Optimization (PPO) algorithm from Stable-Baselines3.

Instead of following predefined rules, the agent learns an optimal landing strategy by interacting with the environment and maximizing cumulative rewards.

---

## Environment

* **Environment:** LunarLander-v3
* **Framework:** Gymnasium
* **Physics Engine:** Box2D
* **Algorithm:** Proximal Policy Optimization (PPO)

### Observation Space

The environment provides an 8-dimensional state consisting of:

* Position (x, y)
* Velocity (x, y)
* Angle
* Angular Velocity
* Left Leg Contact
* Right Leg Contact

### Action Space

The agent can perform four discrete actions:

* Do Nothing
* Fire Left Engine
* Fire Main Engine
* Fire Right Engine

---

## Project Workflow

1. Create the LunarLander-v3 environment.
2. Initialize the PPO agent.
3. Train the agent using reinforcement learning.
4. Save the trained model.
5. Evaluate the trained policy.
6. Record gameplay videos.
7. Plot the training performance.

---

## Model Configuration

* **Algorithm:** PPO
* **Policy:** MLP Policy
* **Learning Rate:** 0.0003
* **Discount Factor (Gamma):** 0.99
* **Batch Size:** 64
* **Rollout Steps:** 2048
* **Training Timesteps:** 500,000

---

## Performance

The trained agent successfully learns to land the spacecraft while maintaining stable control during descent.

The project includes:

* Average Evaluation Score
* Episode Rewards
* Saved PPO Model
* Training Logs
* Learning Curve
* Recorded Landing Videos

---

## Technologies Used

* Python
* Stable-Baselines3
* Gymnasium
* Box2D
* PyTorch
* NumPy
* Matplotlib

---

## Repository Structure

```text id="6gpmko"
LunarLander-PPO/
│
├── train.py
├── evaluate.py
├── test.py
├── record_video.py
├── plot_training.py
├── requirements.txt
├── models/
├── logs/
├── graphs/
├── videos/
├── README.md
└── .gitignore
```

---

## How to Run

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Train the Agent

```bash
python train.py
```

### Evaluate the Model

```bash
python evaluate.py
```

### Test the Trained Agent

```bash
python test.py
```

### Record Gameplay

```bash
python record_video.py
```

### Plot Training Graph

```bash
python plot_training.py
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
