````md
# 🐱🐶 Cat vs Dog Image Classifier using FastAI

## 📂 Dataset

This project uses the **Oxford-IIIT Pet Dataset**, which contains images of cats and dogs.

FastAI automatically downloads and extracts the dataset using:

```python
untar_data(URLs.PETS)
````

Dataset structure:

```
pets/
 ├── images/
 │    ├── Abyssinian_1.jpg
 │    ├── american_bulldog_1.jpg
 │    ├── Bengal_2.jpg
 │    └── ...
```

### Labeling Rule

The dataset follows a naming convention:

* **Cat images** → filename starts with **capital letter**
* **Dog images** → filename starts with **lowercase letter**

Example:

```
Abyssinian_1.jpg → Cat
american_bulldog_1.jpg → Dog
```

---

# ⚙️ Installation

Install the required libraries:

```bash
pip install fastai
```

---

# 🧠 Model Architecture

This project uses:

```
ResNet34
```

ResNet (Residual Network) is a deep convolutional neural network trained on the **ImageNet dataset**.

Advantages:

* Already trained on **millions of images**
* Learns **edges, textures, shapes, patterns**
* Allows **transfer learning**

---

# 🧾 Full Code

Below is the complete code used in this project.

```python
from fastai.vision.all import *

path = untar_data(URLs.PETS)
files = get_image_files(path/"images")

# cat = capital letter, dog = lowercase
def label_func(f): 
    return f[0].isupper()

dls = ImageDataLoaders.from_name_func(
    path,
    files,
    label_func,
    item_tfms=Resize(224)
)

# show 16 images
dls.show_batch(max_n=16, nrows=4)

learn = vision_learner(dls, resnet34, metrics=error_rate)

learn.fine_tune(1)

learn.show_results()
```

---

# 🔍 Step-by-Step Explanation

## 1️⃣ Import FastAI Vision Library

```python
from fastai.vision.all import *
```

This imports all the required tools for:

* image loading
* preprocessing
* model creation
* training
* evaluation

---

# 2️⃣ Download Dataset

```python
path = untar_data(URLs.PETS)
```

FastAI downloads and extracts the **Oxford-IIIT Pet dataset**.

The dataset path is stored in the variable `path`.

---

# 3️⃣ Load All Image Files

```python
files = get_image_files(path/"images")
```

This collects all image file paths from the dataset folder.

Example output:

```
[Abyssinian_1.jpg,
 Bengal_2.jpg,
 american_bulldog_3.jpg,
 ...]
```

---

# 4️⃣ Define Label Function

```python
def label_func(f): 
    return f[0].isupper()
```

This function determines whether an image is **cat or dog**.

Logic used:

```
First letter uppercase → Cat
First letter lowercase → Dog
```

Example:

```
Abyssinian_1.jpg → True (Cat)
american_bulldog_1.jpg → False (Dog)
```

---

# 5️⃣ Create DataLoaders

```python
dls = ImageDataLoaders.from_name_func(
    path,
    files,
    label_func,
    item_tfms=Resize(224)
)
```

`ImageDataLoaders` prepares the dataset for training.

It performs:

* dataset splitting (train/validation)
* batching
* image resizing
* labeling

### Resize Transformation

```
Resize(224)
```

All images are resized to:

```
224 × 224
```

This is the standard input size for **ResNet models**.

---

# 6️⃣ Visualize Dataset

```python
dls.show_batch(max_n=16, nrows=4)
```

This displays **sample images from the dataset**.

Parameters:

```
max_n=16 → show 16 images
nrows=4  → display grid of 4 rows
```

Example layout:

```
🐱 🐶 🐱 🐶
🐶 🐱 🐱 🐶
🐱 🐶 🐶 🐱
🐶 🐱 🐶 🐱
```

---

# 7️⃣ Create the Model

```python
learn = vision_learner(dls, resnet34, metrics=error_rate)
```

This creates a **Learner object**.

Components included:

```
Dataset → dls
Model → ResNet34
Metric → error_rate
```

`error_rate` measures how often the model predicts incorrectly.

Example:

```
error_rate = 0.08
accuracy = 92%
```

---

# 8️⃣ Train the Model

```python
learn.fine_tune(1)
```

This trains the model using **transfer learning**.

Training occurs in two stages:

### Stage 1 – Frozen Training

The pretrained layers are frozen.

Only the **final classifier layer** learns.

### Stage 2 – Fine-Tuning

All layers are unfrozen and trained with a smaller learning rate.

`1` represents the number of **epochs**.

An epoch means:

```
Model sees the entire dataset once
```

---

# 9️⃣ Show Predictions

```python
learn.show_results()
```

Displays:

* input images
* actual label
* predicted label

Example:

```
Image: Dog
Prediction: Dog
Confidence: High
```

This helps visually verify model performance.

---

# 📊 Example Workflow

```
Images
   │
   ▼
Label Function
   │
   ▼
DataLoaders
   │
   ▼
ResNet34 (Pretrained)
   │
   ▼
Fine-tuning
   │
   ▼
Predictions
```

---

# 🚀 Future Improvements

Possible improvements for this project:

* Train for more epochs

```
learn.fine_tune(5)
```

* Use a larger model

```
resnet50
```

* Add data augmentation
* Deploy model with **Streamlit / FastAPI**
* Build a **web interface for image prediction**

```
```
