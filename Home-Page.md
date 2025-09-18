# ModularMLP Wiki

Welcome to the **ModularMLP** Wiki! This wiki provides detailed documentation for building, training, and experimenting with modular Multi-Layer Perceptrons (MLPs) implemented entirely **from scratch** in Java.  

---

## Overview

**ModularMLP** is designed to provide:

- **Full modularity**: Build networks with any number of layers, neurons, and activation functions.  
- **Ease of use**: End-user-friendly API with builder patterns for MLPs, trainers, and matrices.  
- **From-scratch implementation**: No heavy dependencies, everything is implemented in pure Java.  
- **Flexible matrix operations**: Core matrix library supporting mutable, immutable, intermediate, and terminal operations.  
- **Batch processing**: Activation matrices and datasets are designed to handle multiple inputs simultaneously.  

---

## Quick Start

```java
// Build a simple MLP for MNIST
Trainer trainer = Trainer.builder()
    .setLossFunction(CE)
    .setOptimizer(new Adam(0.001, 0.99, 0.999))
    .setDataset(mnistDataset)
    .setEpoch(30)
    .setBatchSize(7_000)
    .build();

MLP mnistMLP = MLP.builder(784)
    .addLayer(256, ReLU)
    .addLayer(128, ReLU)
    .addLayer(10, SoftMax)
    .build()
    .train(trainer);
```

This snippet shows how to quickly create and train a modular MLP on MNIST.  

---

## Wiki Structure

This wiki is organized by package and functionality:

1. **[MLPs](MLPs)** – Building networks, layers, trainers, optimizers, regularizations.  
2. **[Trainers](MLPs)** – Build a "Trainer" object to specify how training should behave (Batch, Dataset, Optimizers...).
3. **[Matrices](Matrices)** – Core matrix classes, activation/weight/gradient matrices, and operations.  
4. **[Functions](Functions)** – Activation, loss, and initialization functions.   
5. **[Tests](Tests)** – Unit tests and performance benchmarks.  
6. **[MNIST Dataset](MNIST)** – Loading and preprocessing the dataset.  
7. **[Contributing](Contributing)** – Guidelines for extending the library and adding new features.  

---

## Goals

The goal of **ModularMLP** is to combine **powerful flexibility** with **ease of use**, allowing users to:

- Build complex neural networks with minimal boilerplate.  
- Experiment with new layers, activations, or regularizations easily.  
- Understand the inner workings of MLPs through a clean OOP design. 

---

Start exploring the wiki by selecting a package or topic from the navigation above!
