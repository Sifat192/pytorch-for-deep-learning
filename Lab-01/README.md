# Lab 01 — Deeper Regression, Smarter Features

## Overview

This graded assignment applies PyTorch regression to a delivery-time prediction problem using multiple input features. Instead of relying on a single variable, the task uses delivery distance, dispatch time, and weekend status to estimate delivery duration.

## What I Implemented

- Loaded and explored a delivery dataset from a CSV file using Pandas.
- Engineered a **rush-hour feature** from the dispatch-time information.
- Prepared the multi-feature data, including normalization and tensor transformations.
- Built a feed-forward neural network with multiple hidden layers.
- Implemented the model training workflow in PyTorch.
- Evaluated the trained model and generated a prediction for a new, unseen delivery order.

## Concepts and Tools

- **PyTorch:** tensors, neural-network modules, model training and prediction.
- **Regression:** predicting a continuous target variable.
- **Feature engineering:** deriving an additional feature from existing data.
- **Data preparation:** loading, normalization and tensor manipulation.
- **Pandas and Matplotlib:** data inspection and visualization.

## Notebook

[Open the graded assignment](./C1M1_Assignment.ipynb)

## Learning Focus

The lab demonstrates how feature preparation and neural-network design work together in a practical regression pipeline, from raw tabular data to an unseen prediction.

## Course

DeepLearning.AI — *PyTorch for Deep Learning*  
Instructor: Laurence Moroney

---

This repository documents my learning and implementation work. The original course assignment and its materials remain the property of their respective owners.
