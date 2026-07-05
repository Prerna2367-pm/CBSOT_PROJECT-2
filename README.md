# CBSOT_PROJECT-2

🌸 Flower Image Classification using Transfer Learning & Fine-Tuning (VGG16)

A deep learning project that demonstrates Transfer Learning and Fine-Tuning using the VGG16 pre-trained Convolutional Neural Network (CNN) to classify flower images into five different categories. This project is implemented using TensorFlow and Keras, showcasing the complete workflow from data preprocessing to model evaluation.

---

📌 Project Overview

Image classification is one of the most important applications of Deep Learning. Training a deep CNN from scratch requires a large amount of data and computational resources. To overcome this challenge, this project leverages Transfer Learning using the VGG16 model pre-trained on the ImageNet dataset.

The model is first trained using Feature Extraction, where the convolutional base is frozen, and then improved through Fine-Tuning by unfreezing selected layers and retraining them on the flower dataset.

---

🚀 Features

- ✅ Automatic dataset download
- ✅ Data preprocessing and augmentation
- ✅ Transfer Learning using VGG16
- ✅ Fine-Tuning of pretrained layers
- ✅ Early Stopping to prevent overfitting
- ✅ Model Checkpointing
- ✅ Performance visualization
- ✅ Sample predictions on unseen images
- ✅ Multi-class image classification

---

📂 Dataset

This project uses TensorFlow's Flower Photos Dataset.

Dataset Information

- Total Images: ~3,700
- Classes: 5

Class
🌼 Daisy
🌼 Dandelion
🌹 Roses
🌻 Sunflowers
🌷 Tulips

The dataset is downloaded automatically during execution, so no manual download is required.

---

🛠 Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- VGG16 (ImageNet)
- ImageDataGenerator

---

🧠 Model Architecture

Base Model

- VGG16
- Pretrained on ImageNet
- "include_top=False"
- Input Shape: 224 × 224 × 3

Custom Classification Head

- Flatten Layer
- Dense Layer (256 neurons, ReLU)
- Dropout Layer
- Dense Output Layer (Softmax)

---

🔄 Data Preprocessing

The following preprocessing techniques are applied:

- Image resizing (224 × 224)
- ImageNet preprocessing
- Rotation
- Zoom
- Horizontal Flip
- Width Shift
- Height Shift
- Validation Split (20%)

---

🏋️ Training Strategy

Phase 1 – Feature Extraction

- Load pretrained VGG16
- Freeze convolutional layers
- Train only the custom classification layers

Phase 2 – Fine-Tuning

- Unfreeze selected VGG16 layers
- Retrain using a smaller learning rate
- Improve classification performance

---

📊 Training Results

The following graphs show the learning performance of the model during training.

Training & Validation Accuracy/Loss
<img width="791" height="297" alt="Screenshot 2026-07-05 180123" src="https://github.com/user-attachments/assets/b550ee1d-af29-4fe8-84ab-326fe87a5801" />

<img width="783" height="301" alt="Screenshot 2026-07-05 180154" src="https://github.com/user-attachments/assets/e55a945e-3123-4391-b33e-1b9db651107a" />




---

🔍 Sample Predictions

The trained model successfully predicts the flower category for unseen images.

<img width="387" height="400" alt="Screenshot 2026-07-05 180523" src="https://github.com/user-attachments/assets/869b0069-23fd-44d4-9056-5470d519510c" />



---


📚 Learning Outcomes

This project demonstrates:

- Transfer Learning
- Fine-Tuning Deep Neural Networks
- CNN-based Image Classification
- Image Data Augmentation
- Working with Pretrained Models
- TensorFlow/Keras Model Development
- Performance Evaluation and Visualization

---

📸 Project Output

- ✔️ Flower image classification
- ✔️ Training & Validation Accuracy Graphs
- ✔️ Training & Validation Loss Graphs
- ✔️ Sample Prediction Results

---


👨‍💻 Author

Prerna Mehta 

If you found this project helpful, consider giving it a ⭐ on GitHub!
