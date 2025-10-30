# Flower Classification using VGG19

A deep learning project for classifying flower images into 5 categories (dandelion, daisy, tulip, sunflower, rose) using VGG19 transfer learning and a custom CNN model.

## 🌸 Project Overview

This project implements and compares two deep learning approaches for flower image classification:
1. **VGG19 Transfer Learning** - Using pre-trained ImageNet weights
2. **Custom CNN Model** - Built from scratch with BatchNormalization

## 📊 Dataset

The dataset contains images of 5 flower types:
- Daisy
- Dandelion
- Rose
- Sunflower
- Tulip

**Image Specifications:**
- Input size: 224x224x3
- Train/Test split: 80/20
- Normalized pixel values: 0-1

## 🏗️ Model Architectures

### VGG19 Transfer Learning
- Pre-trained on ImageNet
- Frozen base layers
- Custom classification head:
  - GlobalAveragePooling2D
  - Dense(512) + Dropout(0.5)
  - Dense(256) + Dropout(0.3)
  - Dense(5, softmax)

### Custom CNN
- 3 Convolutional Blocks
- BatchNormalization after each Conv2D
- MaxPooling2D after each block
- Dropout for regularization
- GlobalAveragePooling2D
- Dense classifier

## 🚀 Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/flower-classification.git
cd flower-classification
```

### 2. Create Virtual Environment
```bash
python -m venv .venv
.venv\Scripts\activate  # On Windows
# or
source .venv/bin/activate  # On Linux/Mac
```

### 3. Install Dependencies
```bash
pip install numpy pandas matplotlib seaborn keras tensorflow scikit-learn opencv-python
```

## 📁 Project Structure

```
classification/
├── .venv/                      # Virtual environment
├── dataset/
│   └── flowers/
│       ├── daisy/
│       ├── dandelion/
│       ├── rose/
│       ├── sunflower/
│       └── tulip/
├── flower.ipynb                # Main Jupyter notebook
├── .gitignore
└── README.md
```

## 🎯 Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook flower.ipynb
```

2. Run the cells sequentially to:
   - Load and preprocess the dataset
   - Build VGG19 model
   - Train VGG19 model
   - Build Custom CNN model
   - Train Custom CNN model
   - Compare model performances
   - Visualize results
   - Save trained models

## 📈 Results

The notebook includes comprehensive visualizations:
- Training & Validation Accuracy/Loss curves
- Confusion Matrices (side-by-side comparison)
- Classification Reports
- Correctly & Incorrectly classified images

## 🔧 Key Features

- ✅ Data augmentation ready (ImageDataGenerator)
- ✅ Early stopping to prevent overfitting
- ✅ Learning rate reduction on plateau
- ✅ Model checkpointing
- ✅ Comprehensive performance metrics
- ✅ Side-by-side model comparison
- ✅ Visual error analysis

## 📊 Model Performance

Results vary based on dataset size and training epochs. VGG19 typically achieves higher accuracy due to pre-trained features.

## 🛠️ Technologies Used

- Python 3.13
- TensorFlow/Keras
- OpenCV
- NumPy & Pandas
- Matplotlib & Seaborn
- scikit-learn

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

**Your Name**
- GitHub: [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)

## 🙏 Acknowledgments

- VGG19 architecture from Visual Geometry Group, Oxford
- Dataset: Flowers Recognition Dataset
- Transfer learning approach inspired by deep learning best practices

---
⭐ If you found this project helpful, please give it a star!
