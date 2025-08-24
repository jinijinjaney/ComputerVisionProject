# License Plate Recognition with YOLOv8, Real-ESRGAN & PaddleOCR

This repository contains a **license plate recognition pipeline** that detects license plates in images, enhances low-resolution plates, and extracts the text using OCR. The project demonstrates a practical application of **computer vision and deep learning** techniques.

## Features
- **License Plate Detection:** Using YOLOv8 for accurate and fast detection.
- **Super-Resolution:** Enhances low-quality license plate images using Real-ESRGAN.
- **Text Recognition:** Extracts characters from license plates using PaddleOCR.

## Requirements
- Python 3.x
- Libraries:
  - `ultralytics` (YOLOv8)
  - `real-esrgan`
  - `paddleocr`
  - `opencv-python`
  - `numpy`
  - `matplotlib`

Install dependencies with:
```bash
pip install ultralytics opencv-python numpy matplotlib paddleocr realesrgan

## About
This project was developed as part of my Bachelor of Science in Computer Science thesis, focusing on practical computer vision applications, image enhancement, and OCR.

It showcases my ability to integrate object detection, image super-resolution, and text recognition in a real-world pipeline.
