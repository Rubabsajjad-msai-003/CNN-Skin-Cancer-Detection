# CNN-Skin-Cancer-Detection
Skin Cancer Classification using CNN, featuring image processing, deep learning model training, and prediction using Python and TensorFlow
# CNN-Based Skin Cancer Detection

## Project Overview
This project uses Deep Learning and Convolutional Neural Networks (CNN) to classify skin cancer images. The model is developed using Python and TensorFlow/Keras.

## Objectives
- Develop a CNN model for skin cancer image classification.
- Preprocess and analyze skin lesion images.
- Train and evaluate the deep learning model.
- Predict skin cancer categories from input images.

## Technologies Used
- Python
- Google Colab
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Project Files
- `CNN_Skin_Cancer.ipynb` – Jupyter Notebook containing data preprocessing, CNN model development, training, and evaluation.
- `skin_cancer_cnn_model.keras` – Trained CNN model.
- `requirements.txt` – Required Python libraries.

## Model
The CNN model is trained on a skin cancer image dataset and saved in Keras format for future predictions.

## How to Use
1. Clone or download this repository.
2. Install the required dependencies.
3. Load the trained model.
4. Provide a skin lesion image for prediction.

## Load the Trained Model

```python
from tensorflow.keras.models import load_model

model = load_model("skin_cancer_cnn_model.keras")
```

## Disclaimer
This project is developed for educational and research purposes only. Its predictions are not a substitute for professional medical diagnosis.

## Author
Student Project – CNN Skin Cancer Detection
