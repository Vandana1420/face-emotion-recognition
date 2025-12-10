# Face Emotion Recognition Using CNN

This project implements a simple and effective real-time facial emotion recognition system using Convolutional Neural Networks (CNNs) and OpenCV. The model detects faces from video frames or images and predicts emotions such as happy, sad, angry, fear, surprise, neutral, and disgust.

# Features

Real-time face detection using OpenCV
Emotion classification using a trained CNN model
Supports both webcam input and image files
Lightweight and easy to extend for advanced applications

# How It Works

Detects faces using Haar Cascade classifiers
Preprocesses the detected face region (crop → grayscale → resize → normalize)
Feeds the processed face into a CNN-based classifier
Displays the predicted emotion label on the image/frame

# Technologies Used

Python, OpenCV, TensorFlow/Keras, CNN (Convolutional Neural Networks), NumPy

# Acknowledgment

This project is adapted from an open-source implementation for learning and demonstration purposes.
