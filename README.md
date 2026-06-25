# Happy Face Detection using CNN

## Overview

This project focuses on binary image classification using Convolutional Neural Networks (CNNs) to detect happy facial expressions. Two different architectures were implemented and compared.

## Dataset

The dataset contains facial images labeled as happy or not happy.

## Data Preprocessing

* Image normalization
* Label reshaping
* Training and testing split

## Models

### Shallow CNN

* Single Convolution Layer
* Max Pooling Layer
* Fully Connected Layer
* Sigmoid Output

### Deep CNN

* Multiple Convolution Layers
* Multiple Pooling Layers
* Increased feature extraction capability
* Fully Connected Layer
* Sigmoid Output

## Technologies

* Python
* TensorFlow
* Keras
* NumPy
* Matplotlib
* Scikit-learn

## Training Configuration

* Optimizer: Adam
* Loss Function: Binary Crossentropy
* Epochs: 10
* Batch Size: 32

## Evaluation

Model performance was evaluated using test accuracy and loss curves. Predictions on unseen images were visualized to analyze model behavior.

## Future Improvements

* Larger Dataset
* Data Augmentation
* Transfer Learning
* Hyperparameter Optimization
