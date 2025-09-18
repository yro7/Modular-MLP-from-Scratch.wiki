# MLP

The `MLP` (Multi-Layer Perceptron) class provides an easy-to-use interface for building, training, and evaluating feedforward neural networks. It abstracts layers, activation functions, loss functions, and optimizers, allowing users to train networks with minimal setup.

---

## Creating a Network

To initialize a network, the easiest way is to use the MLPBuilder object :
```java
MLP mnistMLP = MLP.builder(784) # Specify the input dimension of the MLP
    .setRandomSeed(42)
    .addLayer(256, ReLU) # Specify the input dimension of the layer and it's Activation Function.
    .addLayer(128, ReLU)
    .addLayer(10, SoftMax) 
    .build() # Get the final built MLP object
```

You can add any arbitrary number of layers with any activation function.
The random seed is facultative and will determine how the weights are initialized (see InitializationFunction).
