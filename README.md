# 🧠 Multimodal Misinformation Detection

A machine learning project that explores how combining **textual and visual information** can improve misinformation detection using multimodal deep learning techniques.

---

## 🔗 Live Preview

👉 Open the full project with outputs here:  
[View HTML version](./advanced_multimodal_misinformation_detection.html)

---

## 📌 Overview

Misinformation is increasingly multimodal — combining misleading text with deceptive images.
This project investigates whether **multimodal models** can outperform traditional single-modality approaches.

We implement and compare:

* Text-only neural model
* Image-only neural model
* Frozen embeddings + Logistic Regression baseline
* Multimodal neural fusion model

---

## ⚙️ How to Run

Follow the steps below to set up and run the project locally.

### 1. Clone the repository

bash
git clone https://github.com/nickionn-ai/multimodal-misinformation-detection.git
cd multimodal-misinformation-detection


### 2. Create a virtual environment (recommended)

bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate


### 3. Install dependencies
bash
pip install -r requirements.txt


### 4. Launch Jupyter Notebook
bash
jupyter notebook


### 5. Run the project
- Open `advanced_multimodal_misinformation_detection.ipynb`
- Run all cells step-by-step
- Results, plots, and evaluation will be generated automatically

---

## 🧪 Running Inference

The notebook includes a demo function to run predictions on new data:

- Input:
  - Text
  - Image
- Output:
  - Predicted class
  - Confidence score

You can modify the sample inputs in the demo section to test your own examples.

---

## 💡 Notes

- Make sure all image paths in the dataset are valid
- If running on GPU, ensure CUDA is properly configured
- First run may take longer due to model loading


## 🚀 Key Results

* 🥇 **Multimodal model achieved the best overall performance**
* 🖼️ Visual modality proved to be the most informative
* ⚠️ Text modality sometimes introduced noise
* 📊 Combining modalities improved robustness, but not always accuracy

---

## 🧪 Methodology

### Models

* Text encoder (Transformer-based)
* Image encoder (pretrained vision model)
* Fusion via feature concatenation
* Logistic Regression baseline for comparison

### Evaluation Metrics

* Accuracy
* F1-score
* ROC Curve & AUC

### Additional Analysis

* Ablation study (masking text/image)
* Model comparison plots
* Real-time inference demo

---

## 📊 Results Summary

| Model                       | Accuracy | F1-score |
| --------------------------- | -------- | -------- |
| Text-only Neural            | ~0.58    | ~0.70    |
| Image-only Neural           | ~0.75    | ~0.83    |
| Embeddings + Logistic Reg.  | ~0.78    | ~0.84    |
| 🥇 Multimodal Neural Fusion | ~0.90    | ~0.94    |

---

## 🔍 Key Insights

* Multimodal learning is **not inherently superior**
* Performance depends on **data quality and alignment**
* Strong reliance on image modality in this dataset
* Fusion helps when modalities provide **complementary signals**

---

## ⚠️ Limitations

* Small dataset size limits generalization
* Frozen encoders reduce adaptability
* Simple fusion strategy (concatenation)
* Some missing/corrupted image data

---

## 🔮 Future Work

* Fine-tune text and image encoders
* Use advanced fusion (attention / transformers)
* Larger and more diverse datasets
* Modality weighting mechanisms
* Explainability (model interpretation)

---

## 🧠 Real-world Applications

* Social media content moderation
* Fake news detection systems
* Information verification pipelines
* AI-assisted fact-checking tools

---

## 🛠️ Tech Stack

* Python
* PyTorch
* scikit-learn
* HuggingFace Transformers
* Matplotlib / NumPy / Pandas

---

## 📂 Project Structure

* `*.ipynb` → Full implementation & experiments
* `*.html` → Visual version with outputs

---

## 🎯 Conclusion

This project demonstrates that multimodal models can enhance misinformation detection,
but their effectiveness depends heavily on the interaction between modalities.

Careful design, data quality, and modality balance are critical for real-world performance.

---

## 👤 Author

Developed as part of a machine learning portfolio project focused on AI and Data Science applications.

---
