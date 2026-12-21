# 🐶🐱 Dogs vs. Cats Image Classification Using CNN

## 📌 Project Overview

This project uses **Deep Learning** to classify images of dogs and cats using a **Convolutional Neural Network (CNN)**.

The main goal is to train a deep learning model that can analyze an input image and predict whether it contains a dog or a cat.

## 🛠️ Technologies & Libraries

- **Python** – Programming language.
- **TensorFlow & Keras** – Building and training the deep learning model.
- **CNN (Convolutional Neural Network)** – Image classification architecture.
- **NumPy** – Numerical computations.
- **Google Colab** – Training and executing the model.
- **Kaggle** – Downloading the dataset.

### CNN Layers and Techniques

- `Conv2D` – Extracting important features from images.
- `BatchNormalization` – Normalizing activations to help stabilize and accelerate training.
- `MaxPooling2D` – Reducing feature map dimensions and computational complexity.
- `Flatten` – Converting feature maps into a one-dimensional vector.
- `Dense` – Learning patterns and making classification decisions.
- `Dropout` – Reducing overfitting by randomly disabling some neurons during training.
- `Sigmoid` – Producing an output probability for binary classification.

## 🧠 Model Architecture

I built a CNN model using the Keras Sequential API with multiple layers.

The architecture consists of:

1. **First Convolutional Block (32 Filters)**
   - Conv2D (32 filters)
   - BatchNormalization
   - MaxPooling2D

2. **Second Convolutional Block (64 Filters)**
   - Conv2D (64 filters)
   - BatchNormalization
   - MaxPooling2D

3. **Third Convolutional Block (128 Filters)**
   - Conv2D (128 filters)
   - BatchNormalization
   - MaxPooling2D

4. **Fully Connected Layers**
   - Flatten
   - Dense (128 neurons, ReLU)
   - Dropout (0.1)
   - Dense (64 neurons, ReLU)
   - Dropout (0.1)
   - Dense (1 neuron, Sigmoid)

### Model Configuration

- Input Image Size: `256 × 256 × 3`
- Convolution Filters: `32, 64, 128`
- Hidden Dense Layers: `128, 64`
- Output Layer: `1 neuron`
- Activation Functions: `ReLU` and `Sigmoid`
- Optimizer: As configured during training.
- Loss Function: As configured during training.

## ⚙️ Data Preprocessing

To prepare the dataset and improve computational efficiency, I used:

- **Image Generator:** To load and process images in batches instead of loading the entire dataset into memory.
- **Image Resizing:** Resizing images to `256 × 256` pixels.
- **Normalization:** Scaling pixel values to make computation and model training more efficient.

## 🚀 Model Training

- Used the `fit()` method to train the CNN model.
- Trained the model for **10 epochs**.
- Monitored the model's accuracy during training.
- Used image generators to handle the dataset efficiently.

## ☁️ Development Environment

I used **Google Colab** to build and train the model and connected Kaggle to Google Colab to download the Dogs vs. Cats dataset and access the images.

## 🎯 Project Objectives

- Understand how CNNs work in image classification.
- Learn how convolutional layers extract visual features.
- Build a deep learning model using TensorFlow and Keras.
- Apply image preprocessing and normalization techniques.
- Train a model to distinguish between dogs and cats.

## 📚 What I Learned

Through this project, I gained practical experience in:

- Building CNN architectures from scratch.
- Understanding convolutional and pooling layers.
- Working with image generators.
- Applying batch normalization and dropout.
- Preparing image datasets for deep learning.
