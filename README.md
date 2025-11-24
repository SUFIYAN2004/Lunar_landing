🚀 Lunar Lander — Deep Q-Learning (PyTorch)

This project demonstrates how to train an AI agent to safely land a spacecraft in the LunarLander-v2 environment using Deep Q-Learning (DQN) implemented with PyTorch.

The agent interacts with the environment, learns from experience, and gradually improves its landing skills through trial-and-error reinforcement learning.

🌙 Overview

LunarLander-v2 is a physics-based environment from the OpenAI Gymnasium toolkit.
The lander starts at a random point above the Moon surface, and the agent must control it using discrete actions:

Action	Meaning
0	Do nothing
1	Fire left orientation engine
2	Fire main engine (upwards)
3	Fire right orientation engine

The environment provides an 8-dimensional state vector, which includes:

x position

y position

x velocity

y velocity

lander angle

angular velocity

left leg contact (0 or 1)

right leg contact (0 or 1)

Each episode ends when the lander crashes or lands safely.

Rewards are given for:

moving towards the landing pad

reducing speed

landing softly

keeping the lander upright

deploying landing legs at the right time

Penalties are given for:

crashing

flying outside the screen

wasting fuel

🎯 Objective

The goal is to train a Deep Q-Network (DQN) agent that can consistently land the spacecraft safely and efficiently.

A run is considered successful or “solved” when:

The agent achieves an average score of 200+ over 100 consecutive episodes.

This means the model has learned stable and reliable landing behavior.
