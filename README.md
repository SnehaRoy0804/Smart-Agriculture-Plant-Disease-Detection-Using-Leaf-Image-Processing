# 🌱 Smart Agriculture – Plant Disease Detection Using Leaf Image Processing

## 📌 Project Overview

This project focuses on detecting rice leaf diseases using Digital Image Processing and Machine Learning techniques. The system analyses rice leaf images, extracts important colour and texture features, and classifies them into different disease categories.

The main aim of this project is to demonstrate how image processing and machine learning can support smart agriculture by helping identify plant diseases from leaf images.

## 🎯 Project Objectives

- To load and preprocess rice leaf images.
- To perform colour-based image segmentation.
- To extract colour and texture features from leaf images.
- To classify rice leaf diseases using machine learning algorithms.
- To compare the performance of Random Forest and Support Vector Machine (SVM).

## 📂 Dataset Information

This project uses the **Rice Leaf Disease Classification India** dataset from Hugging Face.

**Dataset ID:** `Project-AgML/rice_leaf_disease_classification_india`

The dataset includes four disease categories:

1. Bacterialblight
2. Blast
3. Brownspot
4. Tungro

The dataset is loaded directly from Hugging Face through the notebook.

## ⚙️ Project Methodology

The project follows these major steps:

1. **Image Loading:** Loading rice leaf images from the dataset.
2. **Image Preprocessing:** Resizing and smoothing images to prepare them for analysis.
3. **Colour Segmentation:** Applying HSV-based segmentation to identify candidate leaf regions.
4. **Feature Extraction:** Extracting colour and texture features using image processing techniques.
5. **Model Training:** Training Random Forest and Support Vector Machine (SVM) classifiers.
6. **Model Evaluation:** Evaluating the models using accuracy, classification reports, confusion matrices and cross-validation.

## 🤖 Machine Learning Algorithms

Two machine learning algorithms are used:

- **Random Forest Classifier**
- **Support Vector Machine (SVM)**

Both models are evaluated and compared to understand their classification performance.

## 📊 Project Results

The models achieved the following test accuracy on the selected balanced dataset:

| Model | Test Accuracy |
|---|---:|
| Random Forest | 99.06% |
| Support Vector Machine (SVM) | 94.06% |

The Random Forest model achieved higher test accuracy in this experiment.

## 🛠️ Technologies and Libraries Used

- Python
- Google Colab
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-image
- Scikit-learn
- Hugging Face Datasets

## 📁 Project Files

- **Final_Image_Processing_Project.ipynb** – Complete project notebook containing image preprocessing, segmentation, feature extraction, model training and evaluation.
- **Project_Report.pdf** – Project report and documentation.

## ▶️ How to Run the Project

1. Open the project notebook in Google Colab.
2. Run the notebook cells from top to bottom.
3. Make sure you have an active internet connection to load the dataset from Hugging Face.
4. Install any missing libraries if required.
5. View the image processing outputs, classification results and model comparison.

## 🔮 Future Scope

- Improve image segmentation for more accurate disease-region detection.
- Test the system with more real-world field images.
- Extend the system to identify additional crop diseases.
- Develop a user-friendly application for farmers.

## 📝 Conclusion

This project demonstrates the application of Digital Image Processing and Machine Learning in smart agriculture. By combining colour segmentation, feature extraction and classification algorithms, the system can identify four categories of rice leaf diseases. It provides an academic demonstration of how technology can support preliminary plant disease detection.

---

**Project Category:** Image Processing  
**Project Title:** Smart Agriculture – Plant Disease Detection Using Leaf Image Processing
