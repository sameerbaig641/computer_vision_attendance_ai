# **FaceSight** — Real-Time Face Recognition (OpenCV)
_Computer Vision • Webcam capture • Haar cascade detection • LBPH recognition_

[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?logo=opencv&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT%20or%20Private-999999)](#)

> ✅ **What it does:** Detects faces from your webcam in real time and recognizes known people using a local dataset you build from the camera.

---

## 📁 Project Scripts

- `video_read.py` — sanity check your webcam (opens a live preview).
- `face_detection.py` — tests face detection with a Haar cascade (draws boxes).
- `face_data.py` — captures and saves cropped face images to build your dataset (multiple people).
- `face_recognition.py` — trains an **LBPH** recognizer from your dataset and recognizes faces live (draws name labels).

> Haar model expected at: `models/haarcascade_frontalface_default.xml`

---

## ✨ Features

- **Real-time** webcam capture (OpenCV VideoCapture)
- **Face detection** via Haar cascade
- **Dataset builder**: save N face crops per person
- **On-the-fly training** with **LBPH** (robust to lighting/expressions)
- **Live recognition** with bounding boxes + names

---

## 🔧 Requirements

- Python **3.9+**
- Packages:
  pip install opencv-contrib-python numpy
