---
title: GrapeVineClassification_TL
emoji: 🍇
colorFrom: red
colorTo: red
sdk: streamlit
app_file: src/streamlit_app.py
pinned: false
short_description: Transfer Learning model for grape leaf disease.
license: mit
---

# 🍇 Grapevine Leaf Disease Classifier (CNN – Transfer Learning with ResNet50)

This web app demonstrates a **Convolutional Neural Network using Transfer Learning (ResNet50 pretrained on ImageNet)** to classify grapevine leaf images into one of the following four disease categories:

- **Black Rot**
- **Esca (Black Measles)**
- **Leaf Blight (Isariopsis Leaf Spot)**
- **Healthy**

The model was developed using **TensorFlow/Keras** and fine-tuned on a custom grapevine leaf dataset. It is deployed via **Streamlit on HuggingFace Spaces** and predicts disease labels with class probabilities.

---

## 🚀 How to Use

1. Upload a grapevine leaf image (`.jpg`, `.jpeg`, `.png`)
2. Click **“Predict Disease”**
3. The app will display:
   - 🔍 Predicted disease  
   - 📊 Confidence score  
   - 📈 Probability distribution across all classes

---

## 🧠 Model Details

| **Attribute**       | **Value** |
|--------------------|-----------|
| Model Type         | CNN with Transfer Learning (ResNet50) |
| Pretrained Weights | ImageNet |
| Input Image Size   | 160 × 160 pixels (adapted for ResNet) |
| Loss Function      | `categorical_crossentropy` |
| Optimizer          | Adam |
| Metrics            | Accuracy, Precision, Recall |
| Framework          | TensorFlow / Keras |
| Deployment         | Streamlit (HuggingFace Spaces) |
| Classes            | 4 total |

---

## 📂 File Structure

├── src/
│ └── streamlit_app.py # Streamlit web app
├── grape_cnn_TL_ResNet50_final.keras # Final saved model
├── grape_training_history.pkl # Training history
├── README.md # Project documentation
└── requirements.txt # Python dependencies

yaml
Code kopieren

---

## 🛠️ Technologies Used

- **Python**
- **TensorFlow / Keras**
- **ResNet50 (Transfer Learning)**
- **NumPy, PIL**
- **Streamlit**

---

## 📊 Example Output

Predicted Disease: Esca (Black Measles)
Confidence: 45.25%
Probability per Class:

Black Rot → 17.96%

Esca (Black Measles) → 18.90%

Leaf Blight → 17.89%

Healthy → 45.25%

yaml
Code kopieren

---

## 👤 Author

Developed by **Enes Yamac (EnYa32)**  
as part of a Deep Learning project involving custom CNNs and Transfer Learning techniques for agricultural image classification.

---

## 📌 License

This project is released under the **MIT License**.

---

## 💡 Notes

- This version uses **Transfer Learning with ResNet50**.
- A separate version using a **pure CNN (trained from scratch)** is available as another Space.

---

## 🔗 Related Projects

🔹 **Grapevine Disease Classifier – CNN (No Transfer Learning)**  
🔹 Future enhancements: Grad-CAM integration & model comparison

---

✨ *Thank you for testing this Transfer Learning version!*  
Your feedback is appreciated!