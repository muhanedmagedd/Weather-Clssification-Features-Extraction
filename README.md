# Image Classification using Feature Extraction and Random Forest

## Overview
A Computer Vision project for image classification using deep feature extraction and machine learning.

The project uses:
- `Img2Vec` for feature extraction
- `RandomForestClassifier` for classification

Images are converted into feature vectors and then classified into categories using a Random Forest model.

---

## Features
- Automatic feature extraction using pretrained embeddings
- Image classification using Random Forest
- Train and validation dataset support
- Model saving using Pickle
- Accuracy evaluation

---

## Technologies Used
- Python
- OpenCV
- PIL
- Img2Vec
- Scikit-learn
- Pickle

---

## Project Structure

```bash
image-classification/
│
├── Data/
│   ├── train/
│   └── val/
│
├── main.py
├── RandomForestModel.pickle
└── README.md
```

---

## Installation

### Clone the repository

```bash
git clone <your-repo-url>
cd image-classification
```

### Install dependencies

```bash
pip install opencv-python pillow scikit-learn torch torchvision img2vec-pytorch
```

---

## How It Works

### 1. Dataset Loading
The project loads images from:
- `train/`
- `val/`

Each folder contains subfolders representing image categories.

---

### 2. Feature Extraction
Images are converted into feature vectors using:

```python
Img2Vec()
```

The extracted vectors are numerical representations of image content.

---

### 3. Model Training
The extracted features are used to train:

```python
RandomForestClassifier()
```

---

### 4. Model Evaluation
The model predicts validation images and calculates accuracy using:

```python
accuracy_score()
```

---

### 5. Model Saving
The trained model is saved as:

```bash
RandomForestModel.pickle
```

---

## Run the Project

```bash
python main.py
```

---

## Example Output

```text
Accuracy : 95.3%
```

---

## Notes
- Dataset folders should be organized by category.
- All images are converted to RGB format before feature extraction.
- Feature extraction improves classification performance compared to raw pixels.

---

## Future Improvements
- Add CNN-based classification
- Data augmentation
- Real-time image prediction
- Web interface
- Support for more classifiers

---
