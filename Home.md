# Bearing Classification using Deep Learning for Quality Assessment

## Description
This project aims to classify bearings into different categories based on their quality using deep learning techniques. The primary objective is to automate the quality assessment process, ensuring high accuracy and efficiency.

## Problem Statement
Bearing classification is crucial in various industrial applications to ensure the reliability and performance of machinery. Manual inspection is time-consuming and prone to errors. This project addresses the need for an automated solution to classify bearings accurately.

## Technologies Used
- **Python**
- **TensorFlow**
- **Keras**
- **OpenCV**
- **Pandas**
- **NumPy**
- **Seaborn**
- **Matplotlib**
- **Google Colab**
- **Raspberry Pi**
- **Web Camera**
- **DC motor**
- **L298N motor driver**

## Project Workflow

### Data Collection
- The dataset used for this project consists of images of bearings classified into 'defective' and 'non-defective' categories.
- Data is stored in Google Drive and accessed via Google Colab for processing and model training.

### Data Preprocessing
- Images are resized to 300x300 pixels and converted to grayscale.
- Data augmentation techniques are applied using the `ImageDataGenerator` class from Keras to improve model generalization.

### Model Architecture
- The model is a Convolutional Neural Network (CNN) built using Keras.
- It consists of multiple convolutional layers followed by max-pooling layers.
- The final layers include a dense layer and a sigmoid activation function for binary classification.

### Training
- The model is trained using binary cross-entropy loss and the Adam optimizer.
- Early stopping is used to prevent overfitting.

### Evaluation
- The model is evaluated on a separate test set, and performance metrics such as accuracy, precision, recall, and F1-score are calculated.
- Confusion matrix and classification reports are generated to analyze the model's performance.

## Deployment
- After creating the model, deployment is done using Raspberry Pi.
- Real-time assessment of bearings is performed by capturing images through the Raspberry Pi camera.
- The images are tested using the trained model to determine if the bearings are defective or non-defective.
- Based on the model’s prediction, the system controls the conveyor using a motor driver to sort the bearings accordingly.

## Key Features
- **Model Training:** Users can train the model using the provided dataset or their own dataset.
- **Model Evaluation:** The application provides comprehensive evaluation metrics and visualizations.
- **Real-time Prediction:** Users can upload images for real-time bearing classification.
- **Deployment on Raspberry Pi:** Real-time assessment and conveyor control based on classification results.
