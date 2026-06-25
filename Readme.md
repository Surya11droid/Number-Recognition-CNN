# CNN Digit Classification: Perceptron vs ANN vs CNN

A deep learning project that compares three different neural network approaches for handwritten digit classification:

* Perceptron (single-layer neural network)
* Artificial Neural Network (ANN)
* Convolutional Neural Network (CNN)

The models are trained and evaluated on the MNIST-style dataset containing 28×28 grayscale images of handwritten digits.

## Project Overview

This project demonstrates how image classification performance improves as we move from simple neural networks to convolutional architectures.

The workflow includes:

* Data loading and preprocessing
* Image normalization
* Train-test splitting
* Building multiple neural network architectures
* Model training and evaluation
* Accuracy comparison
* Prediction visualization

## Models Implemented

### 1. Perceptron Model

A simple neural network with:

* Flatten layer
* Softmax output layer

Architecture:

```
Input (28x28)
      |
   Flatten
      |
 Dense(10)
      |
 Softmax Output
```

Purpose:

* Acts as a baseline model
* Shows limitations of simple linear classification for image data

### 2. Artificial Neural Network (ANN)

A fully connected neural network:

Architecture:

```
Input (28x28)

Flatten

Dense(128) + ReLU

Dense(64) + ReLU

Dense(10) + Softmax
```

Features:

* Multiple hidden layers
* Learns complex patterns
* Better performance than perceptron

### 3. Convolutional Neural Network (CNN)

A CNN designed for image feature extraction.

Architecture:

```
Input (28x28x1)

Conv2D(32) + ReLU

MaxPooling

Conv2D(32) + ReLU

MaxPooling

Flatten

Dense(128) + ReLU

Dropout(0.5)

Dense(10) + Softmax
```

Advantages:

* Detects spatial features
* Learns edges and patterns automatically
* Best suited for image classification

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* TensorFlow
* Keras
* Scikit-learn

## Dataset

The project uses a handwritten digit dataset similar to MNIST.

Dataset details:

* Image size: 28 × 28 pixels
* Channels: Grayscale
* Classes: 10 (digits 0-9)

Data preprocessing:

* Pixel values scaled from `0-255` to `0-1`
* Labels converted using one-hot encoding
* Images reshaped for CNN input

## Training Details

Common configuration:

* Optimizer: Adam
* Loss function: Categorical Crossentropy
* Batch size: 32
* Epochs: 5

## Results

The project compares validation accuracy between models:

| Model      | Performance       |
| ---------- | ----------------- |
| Perceptron | Baseline accuracy |
| ANN        | Improved accuracy |
| CNN        | Highest accuracy  |

CNN performs best because convolution layers are able to extract important visual features from images.

## Visualizations

The notebook includes:

* Training vs validation accuracy plots
* Training vs validation loss plots
* Model accuracy comparison
* Prediction comparison between models
* Accuracy bar chart

## How to Run

### Install dependencies

```bash
pip install numpy pandas matplotlib seaborn tensorflow scikit-learn
```

### Run the notebook

Open:

```
cnn_1.ipynb
```

Execute all cells sequentially.

## Project Structure

```
CNN-Digit-Classification/

│
├── cnn_1.ipynb
├── train.csv
└── README.md
```

## Future Improvements

* Increase training epochs
* Add data augmentation
* Use Batch Normalization
* Tune CNN architecture
* Add model saving/loading
* Deploy using Flask or Streamlit

## Author

Created by Surya Dutta as a deep learning practice project exploring neural networks and CNNs.
