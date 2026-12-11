# Building Makemore(Bigram)

Makemore is a neural network model that learns patterns from a dataset of names to generate similar names.

The bigram model is a basic language model that predicts the next character using only the previous character. We build it in two different ways.

## 1. Counting Based Approach

We count how many times a character is followed by another character and convert these counts into probabilities by dividing each count by its row sum.

we add a small value to every cell in the count matrix. This is called smoothing and prevents zero probabilities.

We then use the multinomial function to randomly sample the next character based on its probability and generate new names. 

We measure the model's performance using the mean negative log-likelihood.

## 2. Neural Network Approach

We build a simple neural network with one layer and no hidden layers.

First, we use one-hot encoding to convert each character into a numerical vector containing one 1 and the remaining values as 0.

Initializing weights with random values.

We multiply this input by a weight matrix to get logits. We then apply the softmax function, which converts the logits into probabilities by exponentiating and normalizing them.

Use backpropagation to calculate gradients and Updates the weights in the opposite direction of the gradients using a small learning rate.

We repeat this process to gradually reduce the loss and improve the model's predictions.

we add a small factor of the squared weights to the loss. This is called regularization.

Finally, like before, we use the multinomial function to sample the next character and generate names. We measure the model's performance using the mean negative log-likelihood.


## Limitations

Both approaches perform the same task: predicting the next character. However, the counting based model uses character frequencies, whereas the neural network learns weights to produce probabilities.

Neural networks are more flexible and can be scaled to handle more complex tasks.