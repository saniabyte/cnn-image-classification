# CNN Handwritten Digit Classification (MNIST)

## 1. Project Overview

This project implements a Convolutional Neural Network (CNN) using TensorFlow and Keras to classify handwritten digits from the MNIST dataset.

The model recognizes handwritten digits from 0 to 9 using image classification techniques.

## 2. Dataset Description

The MNIST dataset contains 70,000 grayscale images of handwritten digits.

- Total images: 70,000
- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 × 28 pixels
- Number of classes: 10 (0–9)

## 3. Data Preprocessing

The following preprocessing steps were performed:

- Normalized pixel values from 0–255 to 0–1.
- Reshaped images to include a channel dimension.
- Used integer labels for digit classification.
- Divided training data into training and validation sets.

## 4. CNN Architecture

The CNN model consists of the following layers:

| Layer | Configuration |
|---|---|
| Conv2D | 32 filters, 3×3, ReLU |
| MaxPooling2D | 2×2 |
| Conv2D | 64 filters, 3×3, ReLU |
| MaxPooling2D | 2×2 |
| Flatten | Converts feature maps into a vector |
| Dense | 128 neurons, ReLU |
| Dropout | 0.5 |
| Output Dense | 10 neurons, Softmax |

**Total Parameters:** 225,034

## 5. Model Compilation

The model was compiled using:

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Evaluation Metric: Accuracy

## 6. Model Training

The CNN model was trained using the following configuration:

- Epochs: 5
- Batch Size: 64
- Validation Split: 10%

## 7. Model Evaluation

The trained model was evaluated using a separate testing dataset containing 10,000 images.

The following evaluation techniques were used:

- Accuracy
- Loss
- Confusion Matrix
- Precision
- Recall
- F1-Score
- Individual Image Predictions

## 8. Results

The model achieved the following performance:

| Metric | Result |
|---|---:|
| Training Accuracy | 98.72% |
| Validation Accuracy | 99.15% |
| Testing Accuracy | 99.04% |

The classification report showed approximately 99% precision, recall, and F1-score across all ten digit classes.

## 9. Visualization

The implementation includes:

- Sample handwritten digit images.
- Training and validation accuracy graphs.
- Training and validation loss graphs.
- Confusion matrix.
- Individual actual versus predicted digit comparisons.

## 10. Learning Outcomes

Through this implementation, the project demonstrates:

- Understanding Convolutional Neural Networks.
- Image preprocessing and normalization.
- Feature extraction using convolutional layers.
- Dimensionality reduction using pooling layers.
- Model training and optimization.
- Classification performance evaluation.
- Making predictions on unseen images.

## Conclusion

A CNN-based handwritten digit classification model was successfully implemented using the MNIST dataset.

The model achieved 99.04% testing accuracy, demonstrating effective image classification performance on unseen handwritten digit images.
