# facial

A real-time facial emotion detection application using computer vision and deep learning.

## Overview

This project detects human faces from a live webcam feed and classifies the facial emotions into one of several predefined categories. It uses OpenCV's Haar Cascade for face detection and a pre-trained Keras deep learning model for emotion recognition.

## Features

- Real-time face detection from webcam input.
- Classification of detected faces into seven emotion categories: Angry, Disgust, Fear, Happy, Neutral, Sad, Surprise.
- Display of predicted emotion labels on the video feed.
- Simple interface with exit option by pressing 'q'.

## Tech Stack

- Python
- OpenCV (for image processing and face detection)
- TensorFlow/Keras (for loading and running the deep learning model)
- NumPy (for numerical operations)

## Folder Structure

- `main.py` — Main script that captures video, detects faces, predicts emotions, and displays results.
- `haarcascade_frontalface_default.xml` — Pre-trained Haar Cascade XML file used for frontal face detection.
- `model.h5` — Pre-trained Keras deep learning model file for emotion classification (referenced but not included in this listing).

## Setup

1. Ensure Python 3.x is installed on your system.
2. Install required dependencies:
   ```bash
   pip install tensorflow keras opencv-python numpy
   ```
3. Place `model.h5` (trained emotion recognition model) in the project directory.
4. Confirm that `haarcascade_frontalface_default.xml` is present in the project directory.

## Usage

Run the application via command line:

```bash
python main.py
```

The webcam window will open, showing the detected faces with bounding boxes and their predicted emotions. Press `q` to quit the application.

## Status

This project is under active development.