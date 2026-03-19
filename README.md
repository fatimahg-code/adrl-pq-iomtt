# Adaptive DRL-Based Post-Quantum Authentication for IoMT

This repository contains the implementation of an adaptive authentication framework for Internet of Medical Things (IoMT) environments using Deep Reinforcement Learning (DRL).

## Overview
The framework dynamically selects between classical, post-quantum, and hybrid authentication schemes within TLS 1.3 based on real-time device context such as battery level, latency, and device criticality.

## Features
- Adaptive authentication using DRL (PPO)
- Support for classical (ECDSA), post-quantum (Dilithium, SPHINCS+), and hybrid schemes
- Simulation with stochastic adversarial injection
- Evaluation of latency, energy, and success rate
- Deployment on Raspberry Pi edge device

## Requirements
- Python 3.12
- Stable-Baselines3
- Gym
- PyTorch
- NumPy, Pandas, Matplotlib

## Training
The model is trained for 300,000 timesteps in a custom IoMT environment.

## Reproducibility
All experiments were conducted in a Google Colab environment.  
Hardware validation was performed on Raspberry Pi 5.

## Usage
Run the main training script:

```bash
python train.py
