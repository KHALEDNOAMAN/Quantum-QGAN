# Quantum QGAN - Model Guide

## Overview
Quantum Generative Adversarial Network implementation in Python.

## Architecture
```
Latent Noise --> Quantum Generator (Parameterized Circuit) --> Fake Samples
                                                                   |
Real Data --------------------------------------------------> Discriminator --> Loss Feedback
```

## Setup
```bash
git clone https://github.com/inii-sayaa/Quantum-QGAN.git
cd Quantum-QGAN
pip install -r requirements.txt
```