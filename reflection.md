# Lab Reflection – Simple Neural Network

Author: Isata Dionne Koroma

## 1. Neural Network Basics

A neural network consists of an input layer, hidden
layers, an output layer, weights, biases and
activation functions.

In my image classification model, the input contained
3,072 pixel values. The hidden layers used ReLU
activation, while the output layer used sigmoid
activation to distinguish cats from dogs.

## 2. Training Process

During training, the neural network makes predictions,
calculates the loss and adjusts its weights through
backpropagation and optimization.

I used the Adam optimizer and binary cross-entropy.
The model gradually learned patterns from the
training images.

## 3. Hyperparameters

I experimented with the number of epochs, batch size
and number of neurons.

Increasing the number of neurons produced the best
validation accuracy of 59.80% among my experiments.

The selected model achieved a final test accuracy
of 61.20%.

This showed me that hyperparameter selection can
influence model performance, although more
experiments would be necessary to confirm the effect.

## 4. Pretrained Models

Pretrained models already contain learned patterns.
They can reduce training time, computational costs
and the amount of training data required.

For audio classification, I used a pretrained
Wav2Vec2 transformer without training it from scratch.

Training from scratch may be appropriate when
existing models are unsuitable for a specialized
task and sufficient data and computing resources
are available.

## 5. Different Data Types

Images are represented by pixel values, while audio
is represented by sequences of waveform samples.

My image classifier used flattened RGB images.
The audio classifier processed waveforms at 16 kHz.

Both models learn numerical patterns, but their
architectures and preprocessing requirements differ.

## 6. Model Understanding

Image models learn statistical patterns associated
with colors, shapes, textures and other visual features.

Audio transformers learn acoustic and temporal
patterns associated with speech and customer intents.

My audio model correctly classified five out of
six selected recordings, achieving a sample accuracy
of 83.33%.

These models do not understand information in the
same way humans do. They identify learned patterns
and generate predictions based on their training.
