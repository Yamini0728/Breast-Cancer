
# 🩺 Breast Cancer Detection Using Ultrasound Images (YOLOv8)

This project implements breast cancer lesion detection using ultrasound images from the BUSI dataset. The workflow includes dataset preprocessing, annotation conversion, YOLOv8 model training, visualization of predictions, and performance evaluation.  
The entire pipeline is executed on Google Colab using the Ultralytics YOLOv8 framework.

---

## 📌 Dataset
- **Name:** BUSI (Breast Ultrasound Images Dataset)
- **Classes:**
  - 0 – Benign
  - 1 – Malignant
  - 2 – Normal
- **Annotations:** Binary mask images converted into YOLO bounding boxes

---

## 🧠 Methodology
1. Convert mask annotations into bounding boxes using OpenCV contours  
2. Normalize bounding boxes into YOLO format  
3. Train YOLOv8m model on processed dataset  
4. Visualize predictions vs ground truth  
5. Evaluate performance using standard detection metrics  

---

## ⚙️ Training Configuration
| Parameter | Value |
|---------|------|
| Model | YOLOv8m |
| Image Size | 640 × 640 |
| Epochs | 100 |
| Batch Size | 8 |
| Optimizer | AdamW |
| Learning Rate | 0.001 |
| Early Stopping | 20 |

---

## 📊 Performance Metrics
- Precision
- Recall
- mAP@0.5
- mAP@0.5:0.95
- Confusion Matrix

All metrics and curves are automatically saved during training.

---

## 📁 Project Structure
/content  
├── Dataset_BUSI_with_GT  
├── BUSI_YOLO  
│   ├── images  
│   └── labels  
├── busi.yaml  
├── runs/detect/train  
├── runs/detect/val  

---

## 📈 Outputs
- Training curves (loss, precision, recall, mAP)
- Confusion matrix
- Visual comparison of original vs predicted images

---

## ⚠️ Disclaimer
This project is for academic and research purposes only and should not be used for medical diagnosis.

---

## 🔮 Future Work
- YOLOv5 / VGG16 / RF-DETR comparison
- Class-wise analysis
- Explainability using Grad-CAM
- Deployment-ready inference pipeline
