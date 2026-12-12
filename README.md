# 🫀 LVH Detection from Chest X-Rays

**Co-developer and repository maintainer** · [@Rush199](https://github.com/Rush199)

This fourth-year team project uses a ResNet-18 model to classify chest X-rays as **LVH** (left ventricular hypertrophy) or **No LVH**. A Grad-CAM heatmap highlights regions that influenced the prediction.

## 🌐 Live Demo

[![View Demo](https://img.shields.io/badge/View_Demo-1F75FE?style=for-the-badge&logo=streamlit&logoColor=white)](https://lvh-gradio.streamlit.app/?embed=true)

Open the demo and upload a PNG or JPG chest X-ray. The model shows its prediction automatically. Select **Generate Grad-CAM Heatmap** to see the highlighted regions alongside the original image.

Use only de-identified images you have permission to share with the hosted demo. This student project is for educational use only.

---

## 🚀 Quickstart (Streamlit)

```bash
git clone https://github.com/Rush199/LVH-Detection.git
cd LVH-Detection
pip install -r requirements.txt
streamlit run app_streamlit.py
```

When the app starts, open the provided local URL to upload an image and view the prediction with its Grad-CAM heatmap.

---

## 📦 Model weights

Both Streamlit and Gradio load [`lvh_model_f1_balanced.pt`](lvh_model_f1_balanced.pt) directly from this repository. The weights are included when you clone the project.

---

## 🧪 Try with Sample Images

Use these folders for quick tests:

- 📂 [samples/LVH](samples/LVH) — X-rays with confirmed LVH
- 📂 [samples/No_LVH](samples/No_LVH) — X-rays without LVH

Download any image and upload it in the Streamlit interface to see predictions and Grad-CAM visualizations.

---

## ⚙️ How It Works

1. Upload a `.jpg` or `.png` chest X-ray
2. The model predicts: **LVH** or **No LVH**
3. A Grad-CAM heatmap highlights the region used for the prediction

---

## 🛠 Built With

- PyTorch & torchvision
- Grad-CAM (model explainability)
- Streamlit (interactive web UI)
- Gradio (alternative demo)
