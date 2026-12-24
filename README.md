# intro-deep-learning

## Introduction to Deep Learning with PyTorch

NumPy, PyTorch tensors, autograd, gradient descent, MLPs, CNNs, transfer learning, regularization, and Transformers, GPT & LLMs.

> **Copyright & Open License:** All text, Python code, exercises, and generated figures in this repository are **newly authored original works** prepared for open public release. No third-party textbook text, publisher figures, vendor lab manuals, or student records are included.
> - Code: **MIT License** · Narrative & diagrams: **CC BY 4.0**
> - Web Lecture Notes: [https://qradiomics.com/courses/deep-learning/#lecture-notes](https://qradiomics.com/courses/deep-learning/#lecture-notes)
> - *Historical curriculum reference: VSU CSCI 640 (Fall 2021)*


### Module 1: Tensors & Optimization

| Chapter | What you learn |
|---|---|
| [NumPy & Matplotlib](Chapter01_NumPy_and_Matplotlib.ipynb) | Vectorized math, matrix ops, plots |
| [PyTorch Tensors & Autograd](Chapter02_Tensors_and_Autograd.ipynb) | GPU detection & `.backward()` |
| [Linear Regression & GD](Chapter03_Linear_Regression_GD.ipynb) | MSE loss, batch gradient descent, loss curve |

### Module 2: Neural Network Architectures

| Chapter | What you learn |
|---|---|
| [MLP & Backpropagation](Chapter04_MLP_and_Backpropagation.ipynb) | Solving XOR with a 2-layer NumPy net |
| [CNNs & Training Loop](Chapter05_CNN_Image_Classification.ipynb) | `nn.Module` CNN & 15-epoch synthetic fit |

### Module 3: Modern Practices

| Chapter | What you learn |
|---|---|
| [Transfer Learning](Chapter06_Transfer_Learning.ipynb) | Freezing ResNet-18 & replacing classifier head |
| [Regularization & Checkpointing](Chapter07_Regularization_and_Checkpointing.ipynb) | BatchNorm, Dropout, weight decay, `state_dict` |
| [Transformers, GPT & LLMs](Chapter08_Transformers_GPT_and_LLMs.ipynb) | Tokens, self-attention, causal masking, next-token prediction |

## Running the notebooks

**Google Colab is the primary target.** Click any badge below to open and run directly in your browser with no local setup.

| Chapter | |
|---|---|
| Module 1: NumPy & Matplotlib | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter01_NumPy_and_Matplotlib.ipynb) |
| Module 1: PyTorch Tensors & Autograd | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter02_Tensors_and_Autograd.ipynb) |
| Module 1: Linear Regression & GD | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter03_Linear_Regression_GD.ipynb) |
| Module 2: MLP & Backpropagation | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter04_MLP_and_Backpropagation.ipynb) |
| Module 2: CNNs & Training Loop | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter05_CNN_Image_Classification.ipynb) |
| Module 3: Transfer Learning | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter06_Transfer_Learning.ipynb) |
| Module 3: Regularization & Checkpointing | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter07_Regularization_and_Checkpointing.ipynb) |
| Module 3: Transformers, GPT & LLMs | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-deep-learning/blob/main/Chapter08_Transformers_GPT_and_LLMs.ipynb) |

Local execution:

```bash
git clone https://github.com/choilab-jefferson/intro-deep-learning.git
cd intro-deep-learning
pip install -r requirements.txt
jupyter lab
```
