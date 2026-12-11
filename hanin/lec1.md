simply implements backpropagation.

backpropagation - evaluate gradient of a loss func wrt its weights -> iteratively tune the weights  to minimize the loss -> improve accuracy of neural network.

```python
a=-4; b=2;
h = (3*a + 4*b + 3 - (12*(a*b + b**3) + 4*max(a+b, 0) + max(b-a, 0)))
g = (h**2 / 2) + 10 / (h**2)
print(g) # 24.70408163265306
```
^forward-pass

```python
g.backward()
print(f'{a.grad:.4f}') # 138.8338 = dg/da
print(f'{b.grad:.4f}') # 645.5773 = dg/db
```
^backward-pass

a neural network is js a less crazier mathematical expression
inp: data + weights ->  out-predictions/loss function

>"everything above micrograd (100 lines) is just efficiency" 

**chain rule:**
>dfgx/dx = dgx/dx \* dfgx/dgx

>*multivariable?* the gradients accumulate!

i ---> x -> y --->o : x.grad = local_grad(x,y) \* y.grad

`+`(x, y) = z -> o : do/dx = 1 * do/dz = do/dy

`*`(x, y) = z -> o : do/dx = y * do/dz ; do/dy = x * do/dz

`tanh`(x) = z -> o : do/dx = (1-z^2) * do/dz 

`e`^x = z -> o : do/dx = z * do/dz

`x`^k = z -> o : do/dx = (k*x^{k-1}) * do/dz

> **micrograd: scalars :: pytorch: tensors**

Neuron -> input \* weghts + bias -> activation fn -> output

MultiLayerperceptron -> Layers of Neurons

gradient descent:
1. init params
2. forward pass (make predictions)
3. evaluate loss
4. backward pass (FLUSH and compute gradients)
5. update params
6. R3P34T

NeuralNetworks : math exprns, really simple exprns incase of MLP, that take input as the data and input the weights+parameters -> forward pass ; followed by a loss function, which tries to measure the accuracy of the predictions ;  back-propagation to get the graident and tune the parameters to decrease the loss fn ; iterate the process many tiems (gradient descent) 

common activation fns: tanh, relu, sigmoid, softmax

common loss fns: mean square, binary cross entropy

L2 Regularization: prevent overfitting by adding penalty to loss function or smth ; large weights get penalized more heavily than smaller ones or smth idk

Learning Rate Decay: graducally shrink learning rate over time
