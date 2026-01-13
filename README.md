# Leukemia Classification

This project implements deep learning models to classify Leukemia images into four categories: **Benign**, **Early**, **Pre**, and **Pro**.

## Dataset

The dataset is organized into four classes and is split as follows:
- **Train**: 70%
- **Validation**: 15%
- **Test**: 15%

## Models and Performance

The following models were trained and evaluated. The best validation accuracy achieved for each is:

| Model | Best Validation Accuracy |
|-------|--------------------------|
| **DenseNet121** | **98.36%** |
| **ResNet34** | 98.16% |
| **InceptionV3** | 95.91% |
| **EfficientNetB7** | 94.67% |

## Prerequisites

To run the notebooks, you need the following libraries:
- Python 3.x
- PyTorch (`torch`, `torchvision`)
- Scikit-learn (`sklearn`)
- NumPy (`numpy`)
- Matplotlib (`matplotlib`)
- Jupyter Notebook environment

## Usage

Each notebook corresponds to a specific model architecture. You can run them independently to train and evaluate the specific model.

1.  **DenseNet121.ipynb**: Trains a DenseNet121 model.
2.  **res34.ipynb**: Trains a ResNet34 model.
3.  **Inception_v3.ipynb**: Trains an InceptionV3 model.
4.  **EfficientNetB7.ipynb**: Trains an EfficientNetB7 model.

Ensure the dataset is located at `drive/MyDrive/leukemia/Original` or update the path in the notebooks accordingly.
