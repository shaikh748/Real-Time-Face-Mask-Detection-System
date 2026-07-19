# Real-Time Face Mask Detection System

A Computer Vision and Deep Learning application that utilizes a Convolutional Neural Network (CNN) model to detect the presence of face masks in real-time via a live webcam feed. 

---

## 🚀 Features

* **Real-Time Inference:** Connects directly to the default webcam (`cv2.VideoCapture(0)`) for live visual processing.
* **Smart Model Fallbacks:** Automatically checks for the pre-trained `mask_detector.keras` model in local execution subdirectories before searching the global user environment paths.
* **Optimized Performance:** Integrates a localized downscaling frame factor (`imgSize = 4`) to ensure higher FPS and lower latency during continuous multi-face inference.
* **Visual Annotations:** Dynamically draws color-coded boundary identifiers across frames—**Green** for identified masks and **Red** for no masks.

---

## 🛠️ Prerequisites & Installation

To run this system locally, ensure you have Python configured alongside the essential libraries for matrix calculations, image handling, and neural network parsing.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/shaikh748/Real-Time-Face-Mask-Detection-System.git](https://github.com/shaikh748/Real-Time-Face-Mask-Detection-System.git)
   cd Real-Time-Face-Mask-Detection-System
