<div align="center">

# 🌊 OceanGuard

### Oil Spill Detection from Sentinel-1 SAR Satellite Imagery using Deep Learning

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Image%20Processing-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
![Validation Accuracy](https://img.shields.io/badge/Validation%20Accuracy-98.52%25-brightgreen)
![Validation Recall](https://img.shields.io/badge/Validation%20Recall-98.52%25-brightgreen)

**A computer vision system that classifies satellite radar images as _oil spill_ or _clean sea_ with 98.52% validation accuracy and recall.**

</div>

---

## 📌 Overview

Oil spills cause severe damage to marine ecosystems, coastal communities, and local economies. Spotting them early is hard: ships and coastlines are huge, and manual inspection of satellite images is slow.

**OceanGuard** is a deep learning system that automatically classifies **Sentinel-1 SAR (Synthetic Aperture Radar)** satellite imagery into two classes:

- 🛢️ **Oil Spill**
- 🌊 **Clean Sea**

SAR imagery works day and night and through cloud cover, which makes it well suited to ocean monitoring. OceanGuard uses **ResNet50 transfer learning** and an image preprocessing pipeline, and it comes with a **Streamlit web app** so anyone can upload an image and get a prediction instantly.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🛰️ **SAR Image Classification** | Classifies Sentinel-1 SAR images as oil spill or clean sea |
| 🧠 **Transfer Learning** | Fine-tuned ResNet50 backbone for strong accuracy on a modest dataset |
| 🔧 **Preprocessing Pipeline** | Consistent image preparation for training, validation, and inference |
| 📊 **Confidence Scores** | Every prediction comes with a confidence value |
| 🖼️ **Annotated Detections** | Results shown visually on the uploaded image |
| 📈 **Monitoring Analytics** | Summary view of predictions made in the app |
| 🌐 **Streamlit Interface** | Simple upload-and-predict web app, no coding needed |

---

## 📊 Results

Trained and evaluated on **7,086 images** (training and validation combined).

| Metric | Score |
|---|---|
| **Validation Accuracy** | **98.52%** |
| **Validation Recall** | **98.52%** |

> High recall matters here: in environmental monitoring, missing a real spill is costlier than a false alarm.

<!-- TODO: add confusion matrix, training curves, and precision/F1 if you have them.
     Example:
     ![Confusion Matrix](assets/confusion_matrix.png)
     ![Training Curves](assets/training_curves.png) -->

---

## 🏗️ How It Works

```mermaid
flowchart LR
    A[Sentinel-1 SAR Image] --> B[Preprocessing<br/>resize · normalize]
    B --> C[ResNet50<br/>Transfer Learning]
    C --> D[Classifier Head]
    D --> E{Prediction}
    E -->|Oil Spill| F[Alert + Confidence Score]
    E -->|Clean Sea| G[Clear + Confidence Score]
    F --> H[Streamlit Dashboard]
    G --> H
```

1. **Input:** a Sentinel-1 SAR image is uploaded or loaded from the dataset.
2. **Preprocessing:** images are resized and normalized with OpenCV and NumPy.
3. **Feature extraction:** a pre-trained **ResNet50** extracts rich visual features.
4. **Classification:** a custom classification head outputs the probability of each class.
5. **Output:** the Streamlit app shows the predicted class, confidence score, and annotated result.

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| **Language** | Python |
| **Deep Learning** | TensorFlow, Keras, ResNet50 (transfer learning) |
| **Image Processing** | OpenCV, NumPy |
| **Web App** | Streamlit |

---

## 📁 Project Structure

<!-- TODO: update this to match your actual repo -->

```
OceanGuard_/
├── app.py                # Streamlit web application
├── train.py              # Model training script / notebook
├── model/                # Saved trained model
├── data/                 # Dataset (not included, see Dataset section)
├── requirements.txt      # Python dependencies
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/laxmibagodi/OceanGuard_.git
cd OceanGuard_
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the app

```bash
streamlit run app.py
```

Then open the local URL shown in your terminal (usually `http://localhost:8501`).

---

## 🖥️ Using the App

1. **Upload** a SAR satellite image.
2. Click **Predict** to classify it.
3. View the **predicted class**, **confidence score**, and **annotated result**.
4. Check the **monitoring analytics** section for a summary of predictions.

<!-- TODO: add app screenshots
     ![App Screenshot](assets/app_home.png)
     ![Prediction Result](assets/app_result.png) -->

---

## 🗂️ Dataset

<!-- TODO: add the dataset name, source link, and class split -->

- **Source:** Sentinel-1 SAR satellite imagery
- **Classes:** Oil Spill, Clean Sea
- **Size:** 7,086 images (training and validation)

---

## ⚠️ Limitations

- This is an **image classification** model: it tells you _whether_ an image contains an oil spill, not _where_ in the image it is (it is not a segmentation or object-detection model).
- It was trained on a specific dataset, so performance may vary on SAR imagery from different regions, sensors, or sea conditions.
- Look-alike features such as algae blooms or low-wind areas can resemble oil slicks in SAR images.

---

## 🔮 Future Improvements

- [ ] Add pixel-level **segmentation** to locate the spill area
- [ ] Evaluate on SAR data from additional regions and conditions
- [ ] Add precision, F1-score, and confusion-matrix reporting
- [ ] Deploy the app online for public access

---

## 👩‍💻 Author

**Laxmi Bagodi**
Computer Science & AI/ML Engineering Student

[![GitHub](https://img.shields.io/badge/GitHub-laxmibagodi-181717?logo=github)](https://github.com/laxmibagodi)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-laxmi--bagodi-0A66C2?logo=linkedin)](https://linkedin.com/in/laxmi-bagodi)

---

<div align="center">

⭐ If you found this project useful, please consider giving it a star!

</div>
