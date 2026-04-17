 Pneumonia Detection using Chest X-ray Images

 Project Overview
This project aims to detect pneumonia from chest X-ray images using machine learning techniques.  
The system classifies images into two categories:
- NORMAL
- PNEUMONIA

It combines deep learning (ResNet) for feature extraction and machine learning models for classification.

---

 Technologies Used
- Python
- OpenCV
- TensorFlow / Keras (ResNet50)
- Scikit-learn
- Google Colab

---

 Methodology

 1. Preprocessing
- Images resized to 224 × 224
- Converted to arrays using OpenCV
- Normalized using ResNet preprocessing

 2. Feature Extraction
- Used ResNet50 (pre-trained model)
- Extracted deep features from images

 3. Feature Selection
- Random Forest (feature importance)
- Gradient Boosting (feature ranking)

 4. Machine Learning Models
- SVM
- KNN
- Logistic Regression
- Random Forest
- Gradient Boosting

 5. Hybrid Models
- Ensemble (Voting Classifier)
- Stacking

---

  Evaluation
- Accuracy comparison of models
- Confusion Matrix
- Classification Report (Precision, Recall, F1-score)

---

 Output
The system predicts whether a chest X-ray image is:
- NORMAL
- PNEUMONIA

---

 Future Improvements
- Improve accuracy using deep learning models
- Increase dataset size
- Deploy as web application

---

 Author
Pavani.Kopparapu
