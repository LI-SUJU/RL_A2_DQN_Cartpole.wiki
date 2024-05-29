# DQN
Deep Q-Networks (DQN) represent a significant advancement in the field of reinforcement learning (RL), combining traditional Q-learning with deep neural networks to tackle environments with high-dimensional state spaces. Introduced by Mnih et al. in their groundbreaking paper ”Playing Atari with Deep Reinforcement Learning” (2013), DQN was the first successful attempt to apply deep learning to solve complex RL problems directly from high-dimensional sensory inputs.
# Experience Replay
Before introducing experience replay, let’s take a look at the drawbacks of the original DQN algorithm:
* After using a transition (st, at, rt, st+1), it is discarded, leading to wastage of experiences.
* Using transitions sequentially leads to high correlation between consecutive transitions, which is detrimental to learning the Q-network.

Experience replay can overcome these drawbacks in the following ways:

* Experience replay shuffles the sequences, eliminating correlation and making the data independent and identically distributed. This reduces the variance of parameter updates and speeds up convergence.
* Experience replay allows for the reuse of experiences, resulting in higher data utilization rates, particularly beneficial in scenarios where acquiring new data is challenging.

During reinforcement learning, the most time-consuming step is often interacting with the environment, while training the network tends to be faster, especially with GPU acceleration. Using a replay buffer can reduce the number of interactions with the environment. Experiences do not need to be exclusively from a single policy; instead, experiences obtained from past policies can be reused multiple times in the replay buffer. Experience replay constructs a replay buffer to store n transitions, referred to as experiences. A policy π interacts with the environment, collecting many transitions, which are placed into the replay buffer. The experiences in the replay buffer may come from different policies. The replay buffer only discards old data when it becomes full. During training, a batch of transitions is randomly sampled from the buffer, and multiple random gradients are computed. The network parameters w of the Q-network are then updated by averaging these gradients.

# Target Network
The key concept of target network is bootstrapping. In reinforcement learning, bootstrapping refers to using estimated values of subsequent states to update the estimated value of the current state.

# Learning Rate Scheduling
Learning rate scheduling is a strategy used in training neural networks that involves adjusting the learning rate over time. The goal of learning rate scheduling is to dynamically find a balance that allows for both efficient and effective model training. There are several strategies for learning rate scheduling, including: time-based decay, step decay, exponential decay and Cosine annealing.

We would love to use CosineAnnealingWarmRestarts as the learning rate scheduling for our model training. The fundamental principle behind is to start with a relatively high learning rate and decrease it following a half-cosine curve to a minimum value, before ”restarting” the learning rate back to the high value. This process is repeated several times, with each cycle called a ”restart”. The length of these cycles can either be kept constant or increased after each restart.