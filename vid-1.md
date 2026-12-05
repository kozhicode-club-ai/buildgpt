# Neural Networks and Backpropagation - Micrograd

### 1. How does a neuron work?

A neuron takes multiple inputs, which are the outputs of the previous nodes, along with their respective weights and a bias.

The previous inputs are multiplied by their respective weights. These products are summed together, and the bias is added to the result. This value is then passed through an activation function to produce the neuron's output.

Activation functions introduce non-linearity into the network, allowing it to learn complex patterns.

### 2. Computational Graphs in Micrograd

In Micrograd, we keep track of all the operations we perform. We do this by creating a computational graph that remembers how each value was produced and which previous values contributed to it.

This is important because, during backpropagation, we need to calculate the gradient of each value. Keeping track of intermediate values helps us apply the chain rule and calculate these gradients.

### 3. Derivatives and Backpropagation

A derivative helps us find the factor by which an output changes when we change a particular parameter.

During backpropagation, we start with the gradient of the final output as 1 and propagate it backwards through the computational graph.

We use the chain rule to calculate the gradients of the previous values. By doing this, we can understand how each individual parameter contributes to the final output.

### 4. Building a Neural Network (MLP)

Using individual neurons, we create layers, and by combining these layers, we create a Multilayer Perceptron (MLP).

An MLP is a collection of layers, and each layer is a collection of neurons. The outputs of one layer become the inputs of the next layer.

We pass the input data through the MLP to obtain a prediction.

### 5. Loss Function

The predicted output is compared with the desired output using a loss function.

The purpose of the loss function is to measure how far our prediction is from the desired output. In the video, squared error is used to calculate this difference.

Our objective is to reduce the loss function so that the model produces better predictions.

### 6. Gradient Descent and Learning

We reduce the loss function by first calculating the gradients using backpropagation.

We then update the model's parameters (weights and biases) by moving them a tiny amount in the opposite direction of their gradients.

The learning rate determines how big these updates are. If the learning rate is too high, we may overshoot the minimum and increase the loss instead of reducing it.

By repeatedly performing the forward pass, calculating the loss, performing backpropagation and updating the parameters, the neural network gradually learns to produce better predictions.
