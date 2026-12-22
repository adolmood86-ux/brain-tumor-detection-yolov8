# 🧠 Brain Tumor Detection in MRI Scans using YOLOv8n

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red.svg)](https://pytorch.org/)
[![Ultralytics](https://img.shields.io/badge/Ultralytics-YOLOv8-green.svg)](https://ultralytics.com/)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/adolmood86-ux/brain-tumor-detection-yolov8/blob/main/notebooks/Brain_Tumor_Detection_YOLOv8n.ipynb)

A reproducible pipeline for **single-class brain tumor localization** in MRI scans using **YOLOv8n**.

> ⚠️ **DISCLAIMER:** This project is for **educational and research purposes only**. It is **NOT** a medical device and must **NOT** be used for clinical diagnosis, triage, or treatment decisions.

---

## 📊 Results Summary (Test Set — 1,968 images)

| Metric | Value | 95% CI (Wilson) |
|---|---|---|
| **Sensitivity** | **100.0%** | [97.8%, 100.0%] |
| **Specificity** | **99.61%** | [99.20%, 99.80%] |
| **Precision (PPV)** | 96.0% | — |
| **NPV** | 100.0% | — |
| **Balanced Accuracy** | 99.81% | — |
| **Box mAP@50** | **97.1%** | — |
| **Box mAP@50-95** | 73.0% | — |
| **False Negatives** | 0 / 168 | — |
| **False Positives** | 7 / 1,800 | — |

Test set composition: **168 positive** (tumor) + **1,800 negative** (healthy), prevalence ≈ 8.5%.

---

## 🔑 Key Findings

1. **Positive-only training fails specificity.**
   A YOLOv8n model trained only on tumor-positive images achieved 98.2% sensitivity but **only 49.5% specificity** (909 false positives on 1,800 healthy scans). It learned *where* tumors are, but never learned to *reject* a healthy brain.

2. **Background Image Mining solves it.**
   Adding 1,260 healthy scans to the training set (with empty labels) and retraining for 30 epochs raised specificity from **49.5% → 99.61%** while keeping sensitivity at **100%**.

3. **Threshold selection on VAL, not TEST.**
   The confidence threshold (0.10) was chosen **only from the validation set** to avoid data leakage. The test set was evaluated once, after training was complete.

4. **Remaining 7 false positives (0.24–0.52 confidence) reflect two issues:**
   - **Extracranial false detections (conf 0.24):** boxes placed on jaw/chin/neck tissue because the healthy Kaggle dataset contains *full-head* MRIs while the tumor dataset is *skull-stripped* — a domain shift / preprocessing mismatch.
   - **Bright-spot/artifact false detections (conf 0.46–0.52):** high-intensity white matter spots / image artifacts that visually resemble small tumors.

---

## 🧪 Experiment Comparison

| Metric | Exp 1: Positive-Only | Exp 2: With Negatives (final) |
|---|---|---|
| Sensitivity | 98.2% | **100.0%** |
| Specificity | 49.5% | **99.61%** |
| Balanced Acc. | 73.9% | **99.81%** |
| Box mAP@50 | 73.0% | **97.1%** |
| Box mAP@50-95 | 55.9% | **73.0%** |
| False Positives | 909 | **7** |
| False Negatives | 3 | **0** |

---

## 📂 Dataset

### Positive images (tumor)
- Source: [Ultralytics `brain-tumor.zip`](https://ultralytics.com/assets/brain-tumor.zip)
- 1,115 images, single class `tumor`
- Skull-stripped MRI scans

### Negative images (healthy)
- Source: [Kaggle — Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) → `notumor` class
- 1,800 images, empty YOLO labels
- Full-head MRI scans

### Split
| Split | Positive | Negative | Total |
|---|---|---|---|
| Train | 780 | 1,260 | 2,040 |
| Val   | 167 | 270   | 437   |
| Test  | 168 | 1,800 | 1,968 |

Split is **stratified by box count**, image-level (no patient IDs available → slice-level leakage is a documented limitation).

---

## 🏋️ Training

- **Model:** YOLOv8n (pretrained on COCO)
- **Epochs:** 30 (patience=10, both experiments)
- **Image size:** 640 × 640
- **Batch size:** 16
- **Optimizer:** AdamW (auto-selected)
- **Seed:** 42 (reproducible)
- **Data Augmentation:** Ultralytics defaults (Mosaic, Flip LR, HSV, Blur, CLAHE)
- **GPU:** NVIDIA Tesla T4

---

## 🚀 How to Run

1. Open the notebook in [Google Colab](https://colab.research.google.com/github/adolmood86-ux/brain-tumor-detection-yolov8/blob/main/notebooks/Brain_Tumor_Detection_YOLOv8n.ipynb)
2. Set runtime to **T4 GPU** (`Runtime → Change runtime type → T4 GPU`)
3. Run cells top-to-bottom.

---

## ⚠️ Limitations

1. **No patient IDs** → possible slice-level leakage across splits.
2. **Single class** (`tumor`) → detection, not classification of tumor type.
3. **No external validation** → generalization to other hospitals/scanners unknown.
4. **Preprocessing mismatch** between positive (skull-stripped) and negative (full-head) datasets → causes 7 false positives.
5. **Small tumors (< 32×32 px)** have ~90% recall vs 98% for medium and 100% for large.
6. **NOT FOR CLINICAL USE.**

---

## 🔮 Future Work

- Apply **brain extraction (skull-stripping)** to all images → eliminate domain shift.
- **Patient-level split** with real patient metadata.
- **External validation** on independent MRI datasets (e.g., BraTS).
- Compare **YOLOv8s / m** for better small-tumor detection.
- Add **segmentation** (YOLOv8-seg) for tumor extent.
- **Multi-class** setup: glioma / meningioma / pituitary.

---

## 🗣️ الملخص بالعربي

مشروع كشف وتحديد مكان ورم المخ في صور الرنين المغناطيسي باستخدام YOLOv8n:
- **البيانات:** 1,115 صورة فيها ورم + 1,800 صورة سليمة من Kaggle.
- **التقسيم:** 780/167/168 (موجب) + 1,260/270/1,800 (سليم).
- **التحدي:** الموديل الأول (Positive-only) كانت Specificity = 49.5% (إنذارات كاذبة كثيرة).
- **الحل:** Background Image Mining — إضافة 1,260 صورة سليمة للتدريب.
- **النتيجة النهائية:** Sensitivity = 100%، Specificity = 99.61%، Box mAP@50 = 97.1%، Balanced Accuracy = 99.81%.
- ⚠️ مشروع تعليمي/بحثي فقط — **ليس للاستخدام الطبي**.

---

## 👥 Team Contribution

| Member | Responsibility |
|---|---|
| **Person 1** | Data preparation, audit, 70/15/15 split, Exp 1 training |
| **Person 2** | Val threshold sweep, Test eval, error analysis, negative mining |
| **Person 3** | Specificity discovery, Background Image Mining, Exp 2 retraining, final evaluation |

---

## 📄 License

MIT — see [LICENSE](LICENSE).

---

## 🙏 Acknowledgments

- Ultralytics for YOLOv8
- Kaggle dataset contributors
- Academic course project
