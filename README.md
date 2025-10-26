# Cat vs Dog Image Classification using CNN

This project implements a Convolutional Neural Network (CNN) to classify images of cats and dogs. The model is built using TensorFlow and Keras, demonstrating the power of deep learning in computer vision tasks.

## Project Overview

The CNN model is trained to distinguish between images of cats and dogs, making it a binary classification problem. The architecture is designed to effectively learn features from the image data through multiple convolutional and pooling layers.

## Dataset Structure

```
dataset/
├── single_prediction/     # Contains images for individual predictions
├── test_set/             # Test dataset
│   ├── cats/            
│   └── dogs/            
└── training_set/         # Training dataset
    ├── cats/            
    └── dogs/            
```

## Model Architecture

The CNN architecture consists of the following layers:

1. **First Convolutional Layer**
   - 35 filters with 3x3 kernel size
   - ReLU activation function
   - Input shape: 64x64x3 (RGB images)
   - Followed by MaxPooling (2x2)

2. **Second Convolutional Layer**
   - 35 filters with 3x3 kernel size
   - ReLU activation function
   - Followed by MaxPooling (2x2)

3. **Flattening Layer**
   - Converts 2D feature maps to 1D feature vector

4. **Fully Connected Layer**
   - 140 units with ReLU activation

5. **Output Layer**
   - Single unit with sigmoid activation for binary classification

## Features

- Image preprocessing using ImageDataGenerator
- Data augmentation (shear, zoom, horizontal flip) for training set
- Batch processing with size of 32
- Adam optimizer
- Binary cross-entropy loss function
- Support for single image predictions

## Requirements

- TensorFlow
- Keras
- NumPy
- Python Imaging Library (PIL)

## Training

The model is trained for 25 epochs using:
- Training data from `dataset/training_set`
- Validation data from `dataset/test_set`
- Real-time data augmentation for training images

## Making Predictions

The model can make predictions on new images:
1. Load the image and resize to 64x64
2. Convert to array and expand dimensions
3. Use the trained model to predict
4. Output classification: 'cat' or 'dog'

## Usage

To train the model and make predictions, run the Jupyter notebook `convolutional_neural_network.ipynb`.

## Model Performance

The model's performance can be monitored during training through:
- Training accuracy
- Validation accuracy
- Training loss
- Validation loss

## Future Improvements

Potential enhancements for the project:
1. Increase the model's complexity with additional layers
2. Experiment with different architectures
3. Implement data preprocessing techniques
4. Add model checkpointing
5. Implement cross-validation
