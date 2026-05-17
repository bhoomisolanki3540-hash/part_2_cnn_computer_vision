# Part 2: Computer Vision Problem Formulation and CNN Prototype

# Project Overview

This project focuses on building a basic Convolutional Neural Network (CNN) model for an image-based computer vision problem.

The dataset used in this project is a **Synthetic Manufacturing Defect Image Dataset** containing product surface images from four categories:

* Normal
* Scratch
* Dent
* Stain

The goal of the project is to train a CNN model that can classify a product surface image into the correct defect category.

---

# Task 1: Problem Identification

## Selected Problem Type: Image Classification

This is an **Image Classification** problem because each image belongs to one complete class label.

The CNN model analyzes the entire image and predicts whether the product surface belongs to one of the following classes:

* Normal
* Scratch
* Dent
* Stain

---

## Why This is Not Other Computer Vision Tasks

### Not Object Detection

The dataset does not contain:

* Bounding boxes
* Object coordinates

Therefore, object detection is not applicable.

---

### Not Semantic Segmentation

The dataset does not contain:

* Pixel-level masks
* Per-pixel class labels

Therefore, semantic segmentation is not applicable.

---

### Not Instance Segmentation

The dataset does not contain:

* Individual object masks
* Multiple segmented instances

Therefore, instance segmentation is not applicable.

---

## Final Problem Type

The correct computer vision problem type for this dataset is:

```text id="zqjlwm"
Image Classification
```

---

# Task 2: Dataset Exploration

## Dataset Name

```text id="4h2s8n"
Synthetic Manufacturing Defect Image Dataset
```

---

## Dataset Classes

The dataset contains four classes:

* `normal`
* `scratch`
* `dent`
* `stain`

---

## Class Descriptions

| Class   | Description                           |
| ------- | ------------------------------------- |
| Normal  | Product surface without major defects |
| Scratch | Surface with scratch-like marks       |
| Dent    | Surface with dent-like patterns       |
| Stain   | Surface with stain-like patches       |

---

## Number of Images per Class

| Class   | Number of Images |
| ------- | ---------------- |
| Dent    | 120              |
| Normal  | 120              |
| Scratch | 120              |
| Stain   | 120              |

---

## Total Images

```text id="m4vj98"
480 Images
```

The dataset is balanced because all classes contain the same number of images.

There is no major class imbalance.

---

## Image Dimensions

### Original Image Size

```text id="b4pk3m"
96 × 96 pixels
```

### Model Input Size After Resizing

```text id="iys7rm"
64 × 64 × 3
```

The value `3` represents RGB color channels.

---

## Sample Images

Sample images from each class were inspected in the notebook to visually understand the differences between:

* Normal surfaces
* Scratches
* Dents
* Stains

---

# Task 3: Image Preprocessing

The following preprocessing steps were applied before training the CNN model.

---

## Preprocessing Steps

1. Image file paths and labels were loaded from `labels.csv`
2. Class labels were converted into numerical values
3. Images were decoded as RGB images
4. Images were resized from `96 × 96` to `64 × 64`
5. Pixel values were normalized from `0–255` to `0–1`
6. Dataset was split into training and testing sets
7. TensorFlow Dataset pipelines were created for efficient loading and prefetching

---

## Train-Test Split

| Dataset      | Percentage |
| ------------ | ---------- |
| Training Set | 80%        |
| Testing Set  | 20%        |

---

## Data Augmentation

Data augmentation was not used in this basic CNN prototype because the dataset is:

* Synthetic
* Balanced
* Uniform across classes

However, future improvements may include:

* Random flipping
* Random rotation
* Random zooming

to improve model generalization.

---

# Task 4: CNN Model Creation

A Convolutional Neural Network (CNN) was created using TensorFlow/Keras.

---

## CNN Architecture

The model contains the following layers:

1. Input Layer
2. Convolution Layer with ReLU Activation
3. Max Pooling Layer
4. Second Convolution Layer with ReLU Activation
5. Second Max Pooling Layer
6. Flatten Layer
7. Dense Hidden Layer with ReLU Activation
8. Output Layer with Softmax Activation

---

## Role of CNN Layers

### Convolution Layers

Learn visual features such as:

* Edges
* Textures
* Scratches
* Dents
* Stains
* Shapes

---

### ReLU Activation

Helps the model learn complex non-linear visual patterns.

---

### Max Pooling

Reduces feature map size while preserving important visual information.

---

### Flatten Layer

Converts feature maps into a one-dimensional vector.

---

### Dense Layer

Learns final classification patterns.

---

### Softmax Output Layer

Used because this is a multi-class classification problem with four classes.

---

# Task 5: Model Training and Evaluation

The CNN model was trained for:

```text id="w8kjxg"
15 Epochs
```

The model was trained using training data and evaluated using testing data.

---

# Evaluation Result Files

## Accuracy and Loss Curves

```text id="mjlwmv"
results/accuracy_loss_curves.png
```

---

## Confusion Matrix

```text id="dxhkt8"
results/confusion_matrix.png
```

---

## Sample Predictions

```text id="kjlwmx"
sample_predictions/prediction_outputs.png
```

---

# Evaluation Metrics Included

The project includes:

* Training Accuracy
* Training Loss
* Validation Accuracy
* Validation Loss
* Testing Performance
* Classification Report
* Confusion Matrix
* Sample Predictions

---

## Confusion Matrix Purpose

The confusion matrix shows:

* Correct classifications
* Incorrect classifications
* Per-class prediction performance

for each defect category.

---

## Sample Predictions

The prediction output image displays:

* Test images
* True labels
* Predicted labels

to visually evaluate model performance.

---

# Task 6: CNN Concept Explanation

## What is Convolution?

Convolution is a process where a small filter or kernel moves across an image and detects patterns.

The filter scans small image regions and learns features such as:

* Edges
* Lines
* Corners
* Scratches
* Dents
* Textures
* Shapes

The result of convolution is called a:

```text id="2g8vlw"
Feature Map
```

---

## Why is Pooling Used?

Pooling reduces the size of feature maps.

### Max Pooling

Max pooling keeps the highest value from a small image region such as:

```text id="cjlwm7"
2 × 2
```

Pooling helps:

* Reduce computation
* Reduce memory usage
* Improve training speed
* Preserve important features
* Improve spatial invariance

---

## Why is ReLU Commonly Used?

ReLU stands for:

```text id="cjlwm9"
Rectified Linear Unit
```

ReLU:

* Converts negative values to `0`
* Keeps positive values unchanged

Benefits include:

* Faster training
* Non-linearity
* Better learning capability
* Reduced vanishing gradient problem

---

## Why are CNNs Better than Feed-Forward Networks for Images?

CNNs preserve spatial relationships between nearby pixels.

Traditional feed-forward networks flatten images immediately and lose image structure.

CNNs instead:

* Learn local image patterns
* Use shared weights
* Require fewer parameters
* Learn edges, textures, and shapes efficiently

This makes CNNs highly effective for image-related tasks.

---

# Task 7: Business Use Case Mapping

## Domain: Manufacturing

This computer vision solution can be used for:

> Automated Manufacturing Quality Inspection

In a factory environment:

* Cameras capture product images on assembly lines
* The CNN model classifies each product as:

  * Normal
  * Scratch
  * Dent
  * Stain

If a defect is detected:

* The quality control team can be alerted
* The product can be removed automatically

---

## Business Benefits

* Reduced manual inspection effort
* Faster defect detection
* Improved product quality
* Reduced defective shipments
* Lower operational costs
* Better scalability
* More consistent inspection quality

This type of system is commonly used in:

* Smart factories
* Industry 4.0 systems
* Automated quality control pipelines

---

# Results Files

The project includes the following required result files:

| File                                        | Purpose                         |
| ------------------------------------------- | ------------------------------- |
| `results/accuracy_loss_curves.png`          | Accuracy and loss visualization |
| `results/confusion_matrix.png`              | CNN confusion matrix            |
| `sample_predictions/prediction_outputs.png` | Sample CNN predictions          |

---

# Tools and Libraries Used

The project uses:

* Python
* TensorFlow/Keras
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

# Repository Structure

```text id="jlwmf8"
part_2_cnn_computer_vision/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
├── labels.csv
├── data_dictionary.md
├── images/
├── results/
│   ├── accuracy_loss_curves.png
│   └── confusion_matrix.png
└── sample_predictions/
    └── prediction_outputs.png
```

---

# Conclusion

This project demonstrates how Convolutional Neural Networks (CNNs) can be used for image classification tasks.

The CNN model learns visual patterns from manufacturing surface images and classifies them into four categories:

* Normal
* Scratch
* Dent
* Stain

The project includes:

* Dataset exploration
* Image preprocessing
* CNN architecture design
* Model training
* Model evaluation
* Confusion matrix analysis
* Sample predictions

This solution can be applied in manufacturing environments to automate quality inspection and improve production efficiency through AI-powered defect detection systems.
