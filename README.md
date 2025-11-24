Lunar Lander — Deep Q-Learning (PyTorch)

This project trains an AI agent to land a spacecraft safely in the LunarLander-v2 environment using Deep Q-Learning (DQN) with PyTorch.

The agent learns by trial and error—receiving rewards for good landings and penalties for crashing or wasting fuel.
This README guides you through installation, concepts, training, and running the trained agent.

📘 Table of Contents

Overview

How DQN Works

Project Structure

Dependencies

How to Run

Hyperparameters

Training Results

Video Rendering

Credits

🌙 Overview

LunarLander-v2 (from OpenAI Gym) gives an 8-dimensional state describing the lander’s position, velocity, angle, and leg contacts.
There are 4 actions:

do nothing

fire left engine

The goal is to train a DQN agent that achieves an average score of 200+ over 100 episodes, meaning the environment is considered solved.
fire main engine

fire right engine
