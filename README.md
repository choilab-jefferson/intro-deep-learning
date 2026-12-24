# intro-deep-learning

## Introduction to Deep Learning with PyTorch

A hands-on, notebook-based open course taking learners from NumPy and Matplotlib through PyTorch tensors, autograd, gradient descent, multilayer perceptrons, CNNs, and transfer learning.

> **Copyright & Open License:** All text, Python code, exercises, and generated figures in this repository are **newly authored original works** prepared for open public release. No third-party textbook text, publisher figures, vendor lab manuals, or student records are included.
> - Code: **MIT License**
> - Narrative & diagrams: **CC BY 4.0**
> - Course page: [https://qradiomics.com/courses/deep-learning/](https://qradiomics.com/courses/deep-learning/)
> - *Historical curriculum reference: VSU CSCI 640 (Fall 2021)*

| Chapter | What you learn |
|---|---|
| [1. NumPy & Matplotlib](Chapter01_NumPy_and_Matplotlib.ipynb) | Vectorized math, matrix ops, feature-map plots |
| [2. Tensors & Autograd](Chapter02_Tensors_and_Autograd.ipynb) | PyTorch tensors, GPU detection, .backward() |
| [3. Linear Regression & GD](Chapter03_Linear_Regression_GD.ipynb) | MSE loss, batch gradient descent, loss curve |
| [4. MLP & Backpropagation](Chapter04_MLP_and_Backpropagation.ipynb) | Solving XOR with a 2-layer NumPy neural network |
| [5. CNN Image Classification](Chapter05_CNN_Image_Classification.ipynb) | Compact PyTorch nn.Module CNN & shape verification |
| [6. Transfer Learning](Chapter06_Transfer_Learning.ipynb) | Freezing ResNet-18 backbone & replacing head |
| [7. Regularization & Checkpointing](Chapter07_Regularization_and_Checkpointing.ipynb) | BatchNorm, Dropout, weight decay, state_dict save/load |

## Running the notebooks

**Google Colab is the primary target.** Click any badge below to open and run directly in your browser with no local setup.

| Chapter | |
|---|---|
| 1. NumPy & Matplotlib | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter01_NumPy_and_Matplotlib.ipynb) |
| 2. Tensors & Autograd | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter02_Tensors_and_Autograd.ipynb) |
| 3. Linear Regression & GD | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter03_Linear_Regression_GD.ipynb) |
| 4. MLP & Backpropagation | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter04_MLP_and_Backpropagation.ipynb) |
| 5. CNN Image Classification | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter05_CNN_Image_Classification.ipynb) |
| 6. Transfer Learning | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter06_Transfer_Learning.ipynb) |
| 7. Regularization & Checkpointing | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter07_Regularization_and_Checkpointing.ipynb) |

Local execution is also supported:

```bash
git clone https://github.com/choilab-jefferson/intro-deep-learning.git
cd intro-deep-learning
pip install -r requirements.txt
jupyter lab
```
