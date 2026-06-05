# Face Detection using OpenCV

## Overview

This project implements a simple face detection system using OpenCV and Haar Cascade Classifiers. The model detects human faces in an image and highlights them with bounding boxes.

The project was developed in Google Colab using Python and OpenCV.

## Features

- Detects multiple faces in an image
- Uses Haar Cascade Classifier for face recognition
- Draws bounding boxes around detected faces
- Displays the total number of faces detected
- Simple and lightweight implementation

## Technologies Used

- Python
- OpenCV
- Google Colab
- Haar Cascade Classifier

## Project Structure

```
Face-Detection/
│
├── FaceDetectipon.ipynb
├── default.xml
├── people.jpg
└── README.md
```

## How It Works

1. Load the Haar Cascade XML classifier.
2. Read the input image.
3. Convert the image to grayscale.
4. Detect faces using OpenCV's `detectMultiScale()` function.
5. Draw rectangles around detected faces.
6. Display the output image and face count.

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/face-detection.git
cd face-detection
```

### Install Dependencies

```bash
pip install opencv-python
```

## Usage

Run the Jupyter Notebook:

```bash
jupyter notebook FaceDetectipon.ipynb
```

Or execute the Python code directly.

## Sample Output

The application identifies all visible faces in the image and displays:

```text
Faces found: N
```

where `N` represents the number of detected faces.

## Learning Outcomes

- Understanding Computer Vision fundamentals
- Working with OpenCV in Python
- Using Haar Cascade Classifiers
- Image preprocessing with grayscale conversion
- Object detection using pre-trained models

## Future Improvements

- Real-time face detection using webcam
- Face recognition and identification
- Emotion detection
- Age and gender prediction
- Deep learning-based face detection models

