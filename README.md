# CNN: Dog and Cat Image Classification

## 📌 Project Overview

This project implements a **Convolutional Neural Network (CNN)** to classify images into two categories: **Dogs** and **Cats**.

The model is developed using TensorFlow and Keras and trained on the Cats vs Dogs dataset. The project demonstrates the complete deep learning workflow, from dataset exploration and preprocessing to model training and performance evaluation.

## 🎯 Objectives

- Explore and understand an image classification dataset.
- Perform image preprocessing and data augmentation.
- Build and train a CNN model.
- Visualize training and validation performance.
- Evaluate the model using standard classification metrics.
- Analyze predictions using a confusion matrix.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Deep Learning Framework:** TensorFlow
- **API:** Keras
- **Dataset:** TensorFlow Datasets – Cats vs Dogs
- **Data Processing:** NumPy, Pandas
- **Visualization:** Matplotlib
- **Evaluation:** Scikit-learn
- **Platform:** Google Colab

## 📂 Project Structure

```text
CNN-Dog-Cat-Classification/
│
├── CNN_Dog_Cat_Image_Classification.ipynb
└── README.md
```

## 📊 Dataset

The project uses the **Cats vs Dogs** dataset available through TensorFlow Datasets.

The dataset contains labeled images belonging to two classes:

- Cat
- Dog

The dataset is divided into three subsets:

| Dataset Split | Percentage |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

## ⚙️ Project Workflow

### 1. Dataset Exploration
- Inspect image dimensions and data types.
- Examine pixel value ranges.
- Visualize sample images.
- Analyze class distribution.

### 2. Data Preprocessing
- Resize images to 160 × 160 pixels.
- Normalize pixel values to the range [0, 1].
- Divide the dataset into batches.
- Apply data augmentation to training images.

### 3. CNN Model Development

The CNN architecture consists of:

- Convolutional layers for feature extraction.
- ReLU activation functions.
- Batch normalization.
- Max pooling layers.
- Global average pooling.
- Dropout for regularization.
- Dense layers for classification.
- Sigmoid activation for binary prediction.

### 4. Model Training

The model is trained using:

- **Optimizer:** Adam
- **Loss Function:** Binary Crossentropy
- **Evaluation Metric:** Accuracy
- **Callbacks:** Early Stopping and ReduceLROnPlateau

### 5. Model Evaluation

The trained model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Classification Report
- Confusion Matrix

Training and validation accuracy/loss graphs are also generated to understand model performance.

## 🚀 How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/RathiVarshiniR/CNN-Dog-Cat-Classification.git
   ```

2. Navigate to the project directory:

   ```bash
   cd CNN-Dog-Cat-Classification
   ```

3. Open [Google Colab](https://colab.research.google.com/).

4. Upload `CNN_Dog_Cat_Image_Classification.ipynb`.

5. Select **Runtime → Run all**.

6. Wait for dataset loading, model training, and evaluation to complete.

**Note:** A GPU runtime is recommended for faster training, if available.

## 📈 Evaluation Metrics

The model's performance is evaluated using the following metrics:

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall correct predictions |
| Precision | Measures the correctness of positive predictions |
| Recall | Measures how many actual positive samples are identified |
| F1-score | Balances precision and recall |
| Confusion Matrix | Visualizes correct and incorrect classifications |

Actual evaluation scores are generated after executing the notebook.

## 🔍 Expected Outcome

The project aims to develop a CNN model capable of distinguishing between cat and dog images.

The final evaluation helps assess the model's classification performance and identify potential areas for improvement.

## 🔮 Future Enhancements

- Experiment with deeper CNN architectures.
- Implement transfer learning using MobileNetV2 or VGG16.
- Tune hyperparameters to improve performance.
- Increase image resolution and experiment with augmentation techniques.
- Develop a simple web application for image classification.

## 👩‍💻 Author

**Rathi Varshini R**

GitHub: [RathiVarshiniR](https://github.com/RathiVarshiniR)

---

⭐ If you find this project useful, consider giving the repository a star!
