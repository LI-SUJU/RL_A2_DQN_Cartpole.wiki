# Quick Start
We designed a total of four experiments. The first experiment is to observe the effect of model parameters on DQN performance. We picked the number of hidden layers and the dimension of the hidden layers as the two hyperparameters to be tuned. The second experiment is to compare the
effects of ϵ-greedy and softmax strategies on the training process of DQN. In addtion to this experiment, we will discuss the tuning of ϵ in detail. The third experiment is to discuss the effect of learning rates on the learning of the model. The fourth one is to compare the performance difference between DQN with DQN-ER1, DQN-TN, DQN-ER-TN.

Our experiment codes and detailed instructions could be found in this GitHub repo. For whoever wants to try it out, please download it and type these commands in the terminal:

* run DQN:
python dqn.py
* run DQN-ER:
python dqn.py --experience replay
* run DQN-TN:
python dqn.py --target network
* run DQN-ER-TN:
python dqn.py --experience replay
--target network

# Network Parameters
Adjusting the neural network’s depth (LAYER COUNT) and width (HIDDEN DIM) critically influences the agent’s learning efficacy and performance.

# Exploration Policy

# Learning Rate

# DQN-ER, DQR-TN, DQR-ER-TN