# 👁️ Real-Time Eye Detection using OpenCV

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)](https://opencv.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A simple yet powerful **real-time eye detection system** built using **OpenCV** and **Haar Cascade classifiers**.  
This program uses your computer’s webcam to detect human eyes in live video frames and displays bounding boxes around detected eyes.

---

## 🎯 Features

✅ Detects **faces and eyes** in real-time  
✅ Uses **Haar Cascade Classifiers** (pre-trained models)  
✅ Displays “Eye Detection Authorized” when eyes are detected  
✅ Works on **any standard webcam**  
✅ Simple and lightweight — great for beginners in Computer Vision  

---

## 🧠 How It Works

1. The webcam captures live video using **OpenCV** (`cv2.VideoCapture()`).
2. Each frame is converted to **grayscale** for faster detection.
3. A **face detector** locates faces in the frame.
4. Within each detected face, the **eye detector** identifies eyes using Haar features.
5. Green rectangles are drawn around detected eyes, and a success message appears on screen.

---

## ⚙️ Requirements

Make sure you have **Python 3.8+** and the following libraries installed:

```bash
pip install opencv-python


Optional (for better performance):

pip install opencv-contrib-python

🚀 Setup & Run
1️⃣ Clone the Repository
git clone https://github.com/YOUR_USERNAME/eye-detection-opencv.git
cd eye-detection-opencv

2️⃣ Run the Script
python eye_detection.py

3️⃣ Quit the Program

Press Q on your keyboard to close the camera window.

🧩 Project Structure
eye-detection-opencv/
│
├── eye_detection.py        # Main detection script
├── README.md               # Project documentation
└── haarcascades/           # (Optional) Folder for XML cascade files

🖼️ Example Output

When the program detects eyes, you’ll see:

Green boxes drawn around the eyes

A message: "Eye Detection Authorized" displayed on screen

⚡ Notes

Works best in well-lit environments

Detection accuracy depends on webcam quality and lighting

You can fine-tune detection by adjusting the scale factor and neighbors in:

eyes = eye_cascade.detectMultiScale(roi_gray, scaleFactor=1.3, minNeighbors=5)



