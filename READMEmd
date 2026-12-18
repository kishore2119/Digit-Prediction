# Digit Prediction Using SVM

This project predicts handwritten digits from 0 to 9 using a Support Vector Machine (SVM).

## How it works

- OpenCV reads each image in grayscale and resizes it to **28 × 28 pixels**.
- The pixel values are scaled and flattened into a list of features for the model.
- An SVM with an **RBF kernel** learns to recognize the digits.
- The model uses a **one-vs-one (OvO)** strategy: it compares pairs of digits and combines those decisions to make a prediction.
- The data is split into training and testing sets to evaluate the model.

The images are organized in `dataset` folders named `0` through `9`, with each folder containing images of that digit.
