# Lab 03 — Building a Robust Data Pipeline

## Overview

This graded assignment focuses on building a reusable PyTorch data pipeline for a plant-image dataset containing **30 plant categories**. The emphasis is on understanding the dataset structure, implementing a custom Dataset class, preparing image transformations, and creating data loaders for model development.

## What I Implemented

- Explored the dataset directory structure and its image-label metadata.
- Read class names and image labels from the provided files.
- Implemented a custom `PlantsDataset` class using `torch.utils.data.Dataset`.
- Implemented dataset length and indexed sample retrieval.
- Explored image samples to understand variation in image dimensions and appearance.
- Implemented image-statistics and transformation-related preparation.
- Created data loaders for training, validation, and testing.

## Concepts and Tools

- **PyTorch Dataset API:** custom datasets, `__init__`, `__len__`, and `__getitem__`.
- **Data loading:** batching and separating training, validation, and test data.
- **Image preprocessing:** transformations and preparation for model input.
- **Pandas:** reading and inspecting image-label metadata.
- **PIL and Torchvision:** image handling and transformations.
- **Dataset organization:** mapping image paths and class labels.

## Notebook

[Open the graded assignment](./C1M3_Assignment.ipynb)

## Learning Focus

This lab develops the data-engineering foundation required for computer-vision projects. It demonstrates how to turn a folder-based image collection and its metadata into a structured dataset that can be consumed by PyTorch training workflows.

## Course

DeepLearning.AI — *PyTorch for Deep Learning*  
Instructor: Laurence Moroney

---

This repository documents my learning and implementation work. The original course assignment and its materials remain the property of their respective owners.
