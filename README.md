# Sign Language Gesture Recognition

This project implements a real-time sign language gesture recognition system using computer vision and machine learning. The system can recognize hand gestures corresponding to letters A, B, and C using a webcam.

## Project Structure

```
project5/
├── data/              # Directory containing training images
│   ├── 0/            # Images for gesture 'A'
│   ├── 1/            # Images for gesture 'B'
│   └── 2/            # Images for gesture 'C'
├── create.py         # Script to process images and create training data
├── data.py           # Script to collect training data using webcam
├── train.py          # Script to train the machine learning model
├── interface.py      # GUI application for real-time gesture recognition
├── data.pickle       # Processed training data
└── model.p           # Trained machine learning model
```

## Requirements

- Python 3.x
- OpenCV (cv2)
- MediaPipe
- NumPy
- scikit-learn
- Tkinter
- PIL (Python Imaging Library)

## Installation

1. Clone this repository
2. Create and activate a virtual environment (recommended):
   ```bash
   python -m venv venv
   # On Windows
   .\venv\Scripts\activate
   # On Unix or MacOS
   source venv/bin/activate
   ```
3. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

## Initial Setup

1. Create the data directory structure:
   ```bash
   python data.py
   ```
2. Collect training data using your webcam for gestures A, B, and C
3. Process the collected data:
   ```bash
   python create.py
   ```
4. Train the model:
   ```bash
   python train.py
   ```

## Usage

The project consists of four main steps:

### 1. Data Collection (data.py)
- Captures images from your webcam for training the model
- Creates a dataset of hand gestures for three different classes (A, B, C)
- Run:
  ```bash
  python data.py
  ```
- Follow the on-screen instructions to capture images for each gesture
- Press 'Q' to start capturing images for each class

### 2. Data Processing (create.py)
- Processes the collected images using MediaPipe Hands
- Extracts hand landmarks and creates training data
- Run:
  ```bash
  python create.py
  ```

### 3. Model Training (train.py)
- Trains a Random Forest Classifier on the processed data
- Saves the trained model
- Run:
  ```bash
  python train.py
  ```
- Displays classification accuracy on the test set

### 4. Real-time Recognition (interface.py)
- Launches a GUI application for real-time gesture recognition
- Uses the trained model to predict hand gestures
- Run:
  ```bash
  python interface.py
  ```
- Shows the webcam feed with hand landmark detection and gesture predictions

## How It Works

1. The system uses MediaPipe to detect hand landmarks in real-time
2. These landmarks are processed and fed into a trained Random Forest Classifier
3. The classifier predicts the corresponding gesture (A, B, or C)
4. Results are displayed in a user-friendly GUI interface

## Features

- Real-time hand gesture recognition
- User-friendly graphical interface
- Visual feedback with hand landmark detection
- Support for three different gestures (A, B, C)
- High accuracy using Random Forest Classification

## Model Details

- Uses Random Forest Classifier from scikit-learn
- Trained on hand landmark coordinates
- Data split into 80% training and 20% testing
- Model performance metrics displayed after training

## Limitations

- Currently supports only three gestures (A, B, C)
- Requires good lighting conditions
- Single hand detection only
- Webcam required for data collection and recognition

## Future Improvements

- Add support for more gestures
- Implement multiple hand detection
- Improve model accuracy with more training data
- Add support for dynamic gestures
- Implement real-time gesture-to-text conversion
