# Lab 04 — Overcoming Overfitting: Building a Robust CNN

## Overview

This graded assignment focuses on improving a Convolutional Neural Network (CNN) to address overfitting and improve generalization. Using a CIFAR-100 image-classification setup, the assignment upgrades the data pipeline, introduces a modular CNN architecture, and applies regularization techniques.

## What I Implemented

- Defined separate training and validation image-transformation pipelines.
- Applied data augmentation using random horizontal flips, vertical flips, and rotations.
- Converted images to tensors and normalized them using CIFAR-100 statistics.
- Implemented a reusable `CNNBlock` with convolutional and batch-normalization components.
- Assembled a modular CNN model using the custom building blocks.
- Implemented the training-epoch and validation-epoch logic.
- Configured the loss function and optimizer, including regularization through weight decay.
- Combined the training and validation steps into a training loop.

## Concepts and Tools

- **Convolutional Neural Networks:** convolutional feature extraction and modular architecture design.
- **Data augmentation:** random flips and rotations to increase training-data variation.
- **Batch Normalization:** stabilizing intermediate activations during training.
- **Regularization:** dropout and weight decay to help reduce overfitting.
- **Training and validation:** separate workflows for model fitting and performance monitoring.
- **Torchvision:** CIFAR-100 data transformations and loading.
- **PyTorch:** model modules, optimizers, loss functions and training loops.

## Notebook

[Open the graded assignment](./C1M4_Assignment.ipynb)

## Learning Focus

The lab demonstrates how data augmentation, modular architecture design, normalization layers, and regularization can be combined to build a more robust image-classification pipeline.

## Course

DeepLearning.AI — *PyTorch for Deep Learning*  
Instructor: Laurence Moroney

---

This repository documents my learning and implementation work. The original course assignment and its materials remain the property of their respective owners.
