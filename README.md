# Handwritten Character Recognition

## Overview

This project uses a Convolutional Neural Network (CNN) to recognize handwritten digits from 0 to 9.

The project is developed as part of the CodeAlpha Machine Learning Internship.

## Dataset

The project uses the MNIST handwritten digit dataset.

- Training images: 60,000
- Testing images: 10,000
- Image size: 28 x 28 pixels
- Classes: 10 digits (0-9)
- Image type: Grayscale

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Seaborn
- Google Colab

## Machine Learning Workflow

1. Load the MNIST dataset
2. Visualize sample handwritten digits
3. Normalize pixel values from 0-255 to 0-1
4. Reshape images for CNN input
5. Build a Convolutional Neural Network
6. Compile the model using Adam optimizer
7. Train the model for 5 epochs
8. Evaluate the model on the test dataset
9. Generate predictions
10. Analyze the confusion matrix
11. Generate a classification report
12. Perform sample digit predictions
13. Save the trained CNN model

## CNN Architecture

- Input: 28 x 28 x 1
- Conv2D: 32 filters
- MaxPooling2D
- Conv2D: 64 filters
- MaxPooling2D
- Flatten
- Dense: 128 neurons
- Dropout: 0.5
- Output: 10 neurons with Softmax activation

## Model Performance

| Metric | Result |
|---|---:|
| Training Accuracy | 99.25% |
| Validation Accuracy | 99.23% |
| Test Accuracy | 99.25% |
| Test Loss | 0.0262 |

The CNN achieved 99.25% test accuracy on the MNIST dataset after five training epochs.


## Prediction Demo

The trained model successfully predicted handwritten digits from the MNIST test dataset.

Example:

- Predicted Digit: 0
- True Digit: 0
- Confidence: 100.00%

## Project Structure

```text
CodeAlpha_Handwritten_Character_Recognition/
├── CodeAlpha_Handwritten_Character_Recognition.ipynb
├── handwritten_character_cnn.keras
├── requirements.txt
└── README.md
```
## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/misalpranav22-netizen/CodeAlpha_Handwritten_Character_Recognition.git
cd CodeAlpha_Handwritten_Character_Recognition
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the project

- Open the notebook using Jupyter Notebook or Google Colab.
- Execute the notebook cells to train, evaluate and test the CNN model.



## Internship

This project was developed as part of the CodeAlpha Machine Learning Internship.

## Author

Pranav Misal

B.E. Artificial Intelligence & Machine Learning
