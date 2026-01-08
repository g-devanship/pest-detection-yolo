# Crop Pest Detection using YOLO

This project implements an object detection system to identify crop pests from images using YOLO (Ultralytics). It covers dataset preparation in YOLO format, model training, evaluation, inference, and model export. The implementation is provided as a single Jupyter notebook.

**Tech Stack:** Python, YOLO (Ultralytics), PyTorch, OpenCV, Jupyter Notebook

**Files:**  
- pest_detection_yolo.ipynb – main notebook for training, evaluation, and inference  
- README.md – project overview  

**Dataset Structure (YOLO format):**
data/
images/train, images/val, images/test  
labels/train, labels/val, labels/test  
data.yaml  

Large dataset files and training outputs are not included in this repository.

**How to Run:**  
Install dependencies and open the notebook:
```bash
pip install ultralytics opencv-python
jupyter notebook pest_detection_yolo.ipynb
