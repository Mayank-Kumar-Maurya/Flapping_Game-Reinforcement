# 🤖 Flappy Bird Reinforcement Learning

<div align="center">

**Train a Deep Q-Network (DQN) agent to master the classic Flappy Bird game through reinforcement learning.**

</div>

## 📖 Overview

This project implements a Deep Q-Network (DQN) agent designed to learn how to play the iconic Flappy Bird game. Utilizing the principles of reinforcement learning, the agent autonomously discovers optimal strategies for navigating through the pipes. The project features a custom-built Flappy Bird environment, a PyTorch-based DQN model, and an interactive Jupyter Notebook for training and evaluation. It serves as an excellent educational resource for understanding fundamental concepts in deep reinforcement learning.

## ✨ Features

-   **Deep Q-Network (DQN) Architecture:** Implements a neural network to estimate Q-values, enabling intelligent decision-making for the agent.
-   **Experience Replay Buffer:** Incorporates a replay buffer to store and sample past experiences, stabilizing and improving the learning process.
-   **Target Network:** Utilizes a separate target network to further enhance training stability by providing consistent Q-value targets.
-   **Epsilon-Greedy Exploration:** Employs an epsilon-greedy policy for balancing exploration (trying new actions) and exploitation (using learned actions).
-   **Custom Flappy Bird Environment:** A lightweight game environment, built with Pygame, designed for seamless integration with the RL agent.
-   **Configurable Hyperparameters:** Easily adjust training parameters and agent settings via a `parameters.yaml` configuration file.
-   **Interactive Training & Evaluation:** A comprehensive Jupyter Notebook (`All_in_One.ipynb`) guides users through the entire process, from setup and training to demonstrating the trained agent's performance.

## 🖥️ Demonstration

Watch the trained agent in action!
<div align="center">

![Flappy Bird Reinforcement Learning Demo](flappy.mp4)

</div>

## 🛠️ Tech Stack

**Reinforcement Learning:**

[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)

[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)

**Game Environment:**

[![Pygame](https://img.shields.io/badge/Pygame-FF1C1C?style=for-the-badge&logo=pygame&logoColor=white)](https://www.pygame.org/news)

**Development & Configuration:**

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

[![YAML](https://img.shields.io/badge/YAML-cb1727?style=for-the-badge&logo=yaml&logoColor=white)](https://yaml.org/)

## 🚀 Quick Start

Follow these steps to get the Flappy Bird RL project up and running on your local machine.

### Prerequisites

-   **Python 3.8+**: Recommended version for compatibility with PyTorch.
-   **pip**: Python package installer.

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/Mayank-Kumar-Maurya/Flapping_Game-Reinforcement.git
    cd Flapping_Game-Reinforcement
    ```

2.  **Install dependencies**
    It is recommended to create a virtual environment first:
    ```bash
    python -m venv venv
    source venv/bin/activate # On Windows: `venv\Scripts\activate`
    ```
    Then, install the required packages:
    ```bash
    pip install torch numpy pygame pyyaml jupyter
    ```

3.  **Launch Jupyter Notebook**
    ```bash
    jupyter notebook All_in_One.ipynb
    ```
    This will open the Jupyter interface in your browser.

4.  **Run the notebook**
    Once the Jupyter Notebook is open, execute the cells in `All_in_One.ipynb` sequentially to train and evaluate the agent.

## 📁 Project Structure

```
Flapping_Game-Reinforcement/
├── All_in_One.ipynb       # This file contains all code in one place, A Jupyter Notebook to run on google Colab
├── agent.py               # Implements the DQN agent logic
├── dqn.py                 # Defines the Deep Q-Network (neural network) model
├── experience_replay.py   # Implements the experience replay buffer
├── flappy.mp4             # Video demonstration of the trained agent
├── game_flappy_bird.py    # Custom Flappy Bird game environment using Pygame
├── parameters.yaml        # Configuration file for hyperparameters
└── runs/                  # Directory for storing training logs, checkpoints (automatically created during training)
```

## ⚙️ Configuration

The project's hyperparameters and training settings are managed through `parameters.yaml`.

### Configuration File
`parameters.yaml`
```yaml

# Agent Parameters
MINI_BATCH_SIZE: 32        # Number of experiences to sample for training
GAMMA: 0.99                # Discount factor for future rewards
network_sync_rate: 10      # parameter for target network

# Epsilon Decay
EPSILON_START: 1.0         # Starting value of epsilon for exploration
EPSILON_END: 0.01          # Minimum value of epsilon
EPSILON_DECAY: 0.995       # Decay rate for epsilon per episode

# Game Parameters (if applicable, or inferred from game_flappy_bird.py)

# Example:

# SCREEN_WIDTH: 400

# SCREEN_HEIGHT: 600

# FPS: 30
```
You can modify these values to experiment with different training dynamics and agent behaviors.

## 🔧 Development & Training

The `All_in_One.ipynb` notebook is the primary interface for development and training.

### Training Workflow
1.  **Load Parameters:** The notebook loads parameters from `parameters.yaml`.
2.  **Initialize Environment & Agent:** Sets up the `FlappyBirdGame` and the `Agent` with the configured DQN model and replay buffer.
3.  **Training Loop:** Iterates through a specified number of episodes, where the agent interacts with the environment, collects experiences, and learns from them using the DQN algorithm.
4.  **Model Saving:** During training, checkpoints of the agent's policy network are typically saved (e.g., to the `runs/` directory) allowing you to resume training or evaluate specific models.

## 🧪 Evaluation

To evaluate a trained agent:

1.  **Load a Trained Model:** Within `All_in_One.ipynb`, you can load a pre-trained model checkpoint (e.g., from the `runs/` directory) into the agent's policy network.
2.  **Run in Evaluation Mode:** Disable exploration (set `epsilon` to 0 or a very small value) and run the agent in the environment to observe its learned behavior. The game environment will render the agent's performance.

## 🤝 Contributing

We welcome contributions to enhance this project! If you have ideas for improvements, new features, or bug fixes, please feel free to:

1.  **Fork the repository.**
2.  **Create a new branch** for your feature or fix.
3.  **Make your changes** and ensure the code adheres to existing style.
4.  **Submit a pull request** with a clear description of your changes.

## 🙏 Acknowledgments

-   **PyTorch**: For providing a powerful and flexible deep learning framework.
-   **Pygame**: For enabling the creation of the custom Flappy Bird game environment.
-   **Reinforcement Learning Community**: For the foundational research and open-source contributions that make projects like this possible.

## 📞 Support & Contact

-   🐛 Issues: [GitHub Issues](https://github.com/Mayank-Kumar-Maurya/Flapping_Game-Reinforcement/issues)

---

<div align="center">

**⭐ Star this repo if you find it helpful!**

Made with ❤️ by <i>[Mayank Kumar Maurya](https://github.com/Mayank-Kumar-Maurya)</i>

</div>

