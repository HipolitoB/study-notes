# Elements of AI — Chapter 5: Neural Networks

## Core Building Blocks
- **Artificial Neuron (Perceptron):** Computes a weighted sum of inputs plus a bias term, then passes the result through an activation function.
- **Weights & Biases:** Parameters adjusted during training to minimize prediction error.
- **Layers:** Input layer → one or more hidden layers (deep learning) → output layer.

## Training & Generalization
- **Loss Function & Gradient Descent:** Measures prediction error and updates weights step by step in the direction that reduces loss.
- **Backpropagation:** Efficiently propagates error gradients backward from the output layer through hidden layers.
- **Overfitting Guard:** Use validation splits and regularization so networks generalize beyond training examples.
