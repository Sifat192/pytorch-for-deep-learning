# Lab 02 — EMNIST Letter Detective

## Overview

This graded assignment builds a neural-network image classifier for the **EMNIST Letters** dataset. The objective is to classify handwritten letters across 26 classes and use the trained model to decode a handwritten message.

## What I Implemented

- Loaded and explored the EMNIST Letters training and test datasets.
- Inspected image samples and handled image orientation during preprocessing.
- Converted images into tensors and applied normalization.
- Built PyTorch DataLoaders to process the dataset in batches.
- Implemented a multi-layer neural network for 26-class letter classification.
- Implemented the training and evaluation workflow.
- Used the trained model to predict letters and decode a handwritten message.

## Concepts and Tools

- **PyTorch:** neural-network modules, loss functions, optimizers and device handling.
- **Torchvision:** EMNIST dataset access and image transformations.
- **Data preprocessing:** orientation correction, tensor conversion and normalization.
- **DataLoader:** batching and loading training and test samples.
- **Multi-class classification:** predicting one of 26 letter classes.
- **Model evaluation:** assessing performance on unseen test data.

## Notebook

[Open the graded assignment](./C1M2_Assignment.ipynb)

## Learning Focus

The lab covers the end-to-end workflow of an image-classification task: preparing image data, building a neural network, training and evaluating it, and applying the model to a practical prediction task.

## Course

DeepLearning.AI — *PyTorch for Deep Learning*  
Instructor: Laurence Moroney

---

This repository documents my learning and implementation work. The original course assignment and its materials remain the property of their respective owners.
