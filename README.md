## Dataset

This project uses an image dataset for **alphabet sign language classification**.
Each class is stored in a separate folder, where the folder name represents the alphabet label.

Original dataset structure:

```text
Dataset/
├── A/
│   ├── image_001.jpg
│   ├── image_002.jpg
│   └── ...
├── B/
│   ├── image_001.jpg
│   ├── image_002.jpg
│   └── ...
├── C/
│   └── ...
└── ...
```

After splitting, the dataset is organized into training, validation, and testing sets:

```text
split_dataset/
├── train/
│   ├── A/
│   ├── B/
│   ├── C/
│   └── ...
├── valid/
│   ├── A/
│   ├── B/
│   ├── C/
│   └── ...
└── test/
    ├── A/
    ├── B/
    ├── C/
    └── ...
```

The dataset is split using the following ratio:

```text
Train:      70%
Validation: 15%
Test:       15%
```

Only the training set is augmented. The validation and test sets are kept unchanged to make evaluation more realistic.

Augmented training dataset structure:

```text
split_dataset/
└── train_augmented/
    ├── A/
    │   ├── original_image_001.jpg
    │   ├── A_aug_0.jpg
    │   ├── A_aug_1.jpg
    │   └── ...
    ├── B/
    │   ├── original_image_001.jpg
    │   ├── B_aug_0.jpg
    │   ├── B_aug_1.jpg
    │   └── ...
    └── ...
```

Each class is augmented until it reaches a target number of images, for example:

```text
900 images per class
```

The augmentation includes:

```text
- Small rotation
- Small shifting
- Small scaling
- Brightness and contrast changes
- Slight blur
- Gaussian noise
```

These transformations help the model become more robust to different hand positions, lighting conditions, camera quality, and small movement variations.

---

## Project Folder Structure

```text
Sign_language_alphabet/
├── Dataset/
│   ├── A/
│   ├── B/
│   ├── C/
│   └── ...
│
├── split_dataset/
│   ├── train/
│   ├── valid/
│   ├── test/
│   └── train_augmented/
│
├── Data_augmentation.ipynb
├── cnn_model.ipynb
├── best_mobilenetv2_model.keras
├── mobilenetv2_sign_language_model.keras
├── README.md
```

Explanation:

```text
Dataset/                         Original dataset before splitting
split_dataset/train/             Training images before augmentation
split_dataset/valid/             Validation images
split_dataset/test/              Testing images
split_dataset/train_augmented/   Training images after augmentation
Data_augmentation.ipynb          Notebook for splitting and augmenting images
cnn_model.ipynb                  Notebook for training and testing the CNN model
best_mobilenetv2_model.keras     Best saved model based on validation accuracy
mobilenetv2_sign_language_model.keras  Final saved model
```

---

## Workflow

The complete workflow of this project is:

```text
1. Collect alphabet sign language images
2. Store images in class folders
3. Split the dataset into train, validation, and test sets
4. Apply data augmentation only to the training set
5. Load the dataset using TensorFlow
6. Build a MobileNetV2 transfer learning model
7. Train the classifier layers
8. Fine-tune the last layers of MobileNetV2
9. Evaluate the model on the test set
10. Use the trained model to predict new sign language images
```

### Step 1: Dataset Collection

Images are collected for each alphabet sign.
Each alphabet has its own folder.

Example:

```text
Dataset/A/
Dataset/B/
Dataset/C/
```

This folder-based structure allows TensorFlow to automatically assign labels based on folder names.

---

### Step 2: Dataset Splitting

The original dataset is split into three parts:

```text
Train set      Used to train the model
Validation set Used to monitor model performance during training
Test set       Used for final evaluation
```

The validation and test sets are not augmented. This prevents data leakage and gives a more reliable evaluation result.

---

### Step 3: Data Augmentation

Data augmentation is applied only to the training set.

The goal is to create more variations from the original training images. This helps reduce overfitting and makes the model more robust.

For example, one image of class `A` can become several new images with slightly different rotation, brightness, scale, or noise.

Important:

```text
Augmentation is done after splitting the dataset.
```

This is better than augmenting before splitting because it prevents similar augmented versions of the same image from appearing in both training and testing sets.

---

### Step 4: Dataset Loading

The dataset is loaded with TensorFlow using:

```python
tf.keras.utils.image_dataset_from_directory()
```

The model reads images from folders and automatically maps folder names to class labels.

Example:

```text
A -> class 0
B -> class 1
C -> class 2
```

All images are resized to:

```text
224 x 224 pixels
```

This size is used because MobileNetV2 expects image inputs with this shape.

---

### Step 5: Model Architecture

The model uses **MobileNetV2** with transfer learning.

General architecture:

```text
Input Image
→ Preprocessing
→ MobileNetV2 Backbone
→ Global Average Pooling
→ Dropout
→ Dense Layer
→ Dropout
→ Softmax Output
```

MobileNetV2 is used as the feature extractor. It was already pretrained on ImageNet, so it can extract useful visual features such as edges, shapes, and textures.

The final classification layers are added to classify sign language alphabet classes.

---

### Step 6: Training

The training process has two stages.

First stage:

```text
MobileNetV2 is frozen.
Only the custom classification layers are trained.
```

This allows the new classifier to learn the alphabet classes without changing the pretrained MobileNetV2 features.

Second stage:

```text
The last layers of MobileNetV2 are unfrozen.
The model is fine-tuned with a smaller learning rate.
```

Fine-tuning helps the model adapt better to sign language images.

---

### Step 7: Evaluation

After training, the model is evaluated on the test set.

The test set contains unseen images that were not used during training or validation.

Evaluation metrics include:

```text
Test loss
Test accuracy
```

The accuracy and loss curves are also plotted to check whether the model is learning correctly or overfitting.

---

### Step 8: Prediction

After training, the model can predict a new image.

Prediction workflow:

```text
Input image
→ Resize to 224 x 224
→ Convert to array
→ Add batch dimension
→ Model prediction
→ Choose class with highest softmax score
```

Example output:

```text
Predicted class: A
Confidence: 0.99
```

