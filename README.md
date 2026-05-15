# Deep Learning Project - CIFAR-10 Image Classification

## Problem Description
This project focuses on image classification using the CIFAR-10 dataset.  
We compare different deep learning architectures and training strategies to analyze their performance.

We implemented and evaluated:
- Simple Convolutional Neural Network (CNN)
- ResNet-like architecture
- GoogLeNet-like architecture

We also studied:
- Optimizer comparison (Adam vs SGD)
- Impact of different learning rates

---

## Dataset
The CIFAR-10 dataset is used in this project:
https://www.cs.toronto.edu/~kriz/cifar.html

In this implementation:
- Training set: 10,000 images
- Test set: 2,000 images
- Images resized to 64x64 during preprocessing

---

## Technologies Used
- Python
- PyTorch
- Torchvision
- Matplotlib

---

## Project Structure
```
AI_PROJECTS/
│
├── src/
│   └── cifar10_deeplearning_FINAL_PROJECT.ipynb
│
├── results/
│   ├── exp1_architecture.png
│   ├── exp2_optimizer.png
│   ├── exp3_learning_rate.png
│   ├── final_comparison.png
│   └── sample_images.png
│
├── data/
├── README.md
├── requirements.txt
```

---

## Experiments

### Experiment 1: Architecture Comparison
We compared:
- Simple CNN
- ResNet-like model
- GoogLeNet-like model

---

### Experiment 2: Optimizer Comparison
We compared:
- Adam optimizer
- SGD optimizer

---

### Experiment 3: Learning Rate Impact
We tested different learning rates:
- 0.01
- 0.001
- 0.0001

Using the same ResNet-like architecture to analyze stability and performance.

---

## Results

| Model | Test Accuracy | Test Loss |
|------|--------------|----------|
| Simple CNN (Adam) | 66.25% | 0.9359 |
| ResNet-like (Adam) | 65.40% | 0.9718 |
| GoogLeNet-like (Adam) | 65.50% | 0.9591 |
| Simple CNN + SGD | 58.15% | 1.1803 |
| ResNet (LR = 0.01) | 66.85% | 0.9532 |
| ResNet (LR = 0.001) | 64.15% | 0.9987 |
| ResNet (LR = 0.0001) | 60.35% | 1.1333 |

---

## Discussion

- Best model: **ResNet (LR = 0.01)** with 66.85% accuracy.
- Adam generally performed better than SGD.
- Learning rate had a strong impact:
  - 0.01 gave best performance
  - Too small LR caused underfitting
- Reducing dataset size (10k train / 2k test) made training faster but slightly reduced generalization.
- Overall performance between architectures was close.

---

## How to Run

### 1. Clone repository
```bash
git clone https://github.com/USERNAME/REPO.git
cd AI_PROJECTS
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run notebook
Open:
```
src/cifar10_deeplearning_FINAL_PROJECT.ipynb
```

---

## Notes
- Training was done on Google Colab GPU
- Results may vary due to randomness
- Seed is fixed for reproducibility
- Dataset was subsampled for faster experimentation

---

## Author
Mai Ehab