# 🫀 LVH Detection from Chest X-Rays

**Co-developer and repository maintainer** · [@Rush199](https://github.com/Rush199)

This fourth-year project uses a ResNet-18 model to classify chest X-rays as **LVH** (left ventricular hypertrophy) or **No LVH**. The Streamlit app displays the X-ray alongside a Grad-CAM heatmap that highlights regions influencing the prediction.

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

Streamlit first looks for `lvh_model_f1_balanced.pt` in the project root. If the file is missing or contains only a Git LFS pointer, the app downloads [the trained weights from Hugging Face](https://huggingface.co/Beyonder016/lvh-detector/blob/main/model.pt). The Gradio demo uses the same download.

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
- Hugging Face Hub (model weights hosting)

---

## 🙌 Project team

[@Rush199](https://github.com/Rush199) and [@Beyonder016](https://github.com/Beyonder016) developed this project together in their fourth year.
