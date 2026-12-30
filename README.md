# CNN-Based Skin Cancer Detection

## Project Overview

This project focuses on skin cancer image classification using Deep Learning and Convolutional Neural Networks (CNN). The model is developed using Python and TensorFlow/Keras in Google Colab to classify skin lesion images.

The main purpose of this project is to apply deep learning techniques to medical image classification and explore the use of CNNs in skin cancer detection.

## Project Objectives

- Develop a CNN model for skin cancer image classification.
- Perform image preprocessing and preparation.
- Train a deep learning model using skin lesion images.
- Evaluate the model's classification performance.
- Save the trained model for future predictions.

## Technologies and Tools Used

- Python
- Google Colab
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Drive
- GitHub

## Dataset

The project uses a skin cancer image dataset for training and evaluation of the CNN model.

The dataset contains skin lesion images used for image classification.


## Project Notebook

The complete implementation, including data preprocessing, CNN architecture, model training, and evaluation, is available in Google Colab.

**[Open CNN Skin Cancer Detection Notebook](https://colab.research.google.com/drive/1MMtA3lyhHcKEipoZYZuPRl-se_3ROmwY?usp=drive_link)**

## Trained CNN Model

The trained CNN model is saved in Keras format and hosted on Google Drive due to its file size.

- **Model File:** `skin_cancer_cnn_model.keras`
- **Model Format:** Keras (.keras)
- **Model Size:** Approximately 58 MB

**[Download Trained CNN Model]((https://colab.research.google.com/drive/1MMtA3lyhHcKEipoZYZuPRl-se_3ROmwY?usp=drive_link))

## How to Load the Trained Model

Install the required TensorFlow library:

```bash
pip install tensorflow
```

Load the trained model using:

```python
from tensorflow.keras.models import load_model

model = load_model("skin_cancer_cnn_model.keras")

print("CNN model loaded successfully!")
```

## Model Development Workflow

1. Dataset collection and loading.
2. Image preprocessing.
3. Data preparation for CNN training.
4. CNN architecture development.
5. Model training.
6. Model evaluation.
7. Saving the trained model.
8. Future prediction using the saved model.

## Repository Structure

```text
CNN-Skin-Cancer-Detection/
│
├── CNN_Skin_Cancer.ipynb
├── README.md
└── requirements.txt
```

The trained model is hosted separately on Google Drive.

## Future Improvements

- Develop an interactive web application for skin cancer classification.
- Improve model accuracy through hyperparameter tuning.
- Apply data augmentation techniques.
- Evaluate the model on additional unseen images.
- Deploy the model using Streamlit.

## Disclaimer

This project is developed for educational and academic purposes only. The model is not intended to replace professional medical advice, diagnosis, or treatment. Its predictions should not be used as the sole basis for medical decisions.

## Author

**Student Academic Project**

**Project Title:** CNN-Based Skin Cancer Detection

**Tools:** Python, TensorFlow, Keras, Google Colab, GitHub
