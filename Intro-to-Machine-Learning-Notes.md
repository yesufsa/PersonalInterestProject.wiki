[(Source: freecodecamp video)](https://www.youtube.com/watch?v=VtRLrQ3Ev-U)

What is it?

- Algorithms that help a computer learn from data without explicit programming

AI vs ML vs DS

- AI is CS where the goal is to simulate human behavior
- ML is a subset of AI that tries to solve a problem and make predictions through data
- DS attempts to find patterns in data

ML 

- Supervised learning: uses labeled inputs (input has corresponding output label) to train models and learn outputs
- Unsupervised learning: unlabeled data to find patterns in the data
- Reinforcement learning: agent learning in interactive environments where it is given rewards and penalties

Features

- Qualitative: categorical data (finite number of categories or groups)
- nominal data have no inherent ordering
- Ordinal data have an ordering
- Quantitative data: Numerical data that is discrete or continuous
- Use one-hot encoding to turn categories into vectors

Supervised Learning Tasks

- Classification: multiclass/binary classification
- Regression: predict continuous values

Model 

- Training dataset: fed into the model and measure loss and feedback into the model
- Validation set: fed into the model makes sure it can handle unseen data
- Test set: check how generalizable the final model is

Loss functions

- L1 and L2 loss (absolute value vs quadratic)
- Loss decreases as performance gets better

Neural Nets

- Each feature vector is multiplied by a weight, the neuron sums weight times input values, adds a bias, adds into an activation function, and then returns an output
- Many neurons is a neural network

Activation function

- Without activations, it becomes a linear model
- Sigmoid (0,1), Tanh(-1, 1), RELU(0+)

Backpropagation

- Smaller loss, better
- Gradient descent measuring a slope
- For each weight, a gradient can be calculated
- Set a new weight w = w+a (take a set closer to less loss), alpha to be small changes at a time

Machine learning Libraries

- Tensorflow

Recurrent Neural Nets

- Weights act as a memory between a series of data points
- End up being a deep network
- Same term over and over and over
- Exploding gradients and vanishing gradients

Neurons

- GRU (Gated Recurrent Unit)
- LSTM( Long Short-Term Memory)
