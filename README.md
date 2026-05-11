# 🚗 Driver Drowsiness Detection System

## 📌 Project Overview

Driver drowsiness is one of the major causes of road accidents worldwide. This project aims to detect driver fatigue and drowsiness in real time using Computer Vision techniques. The system continuously monitors the driver's eye movements through a webcam and triggers an alert sound when signs of drowsiness are detected.

The project uses Python, OpenCV, Dlib, and facial landmark detection techniques to calculate the Eye Aspect Ratio (EAR). If the eyes remain closed for a certain number of frames, the system considers the driver drowsy and activates an alarm.

---

# 🎯 Objectives

* Detect driver drowsiness in real time
* Reduce accidents caused by fatigue
* Monitor eye closure using facial landmarks
* Alert the driver using an alarm system
* Improve road safety using AI and Computer Vision

---

# 🛠️ Technologies Used

| Technology | Purpose                            |
| ---------- | ---------------------------------- |
| Python     | Programming Language               |
| OpenCV     | Image Processing and Video Capture |
| Dlib       | Facial Landmark Detection          |
| Scipy      | Distance Calculation               |
| Imutils    | Image Processing Utilities         |
| Pygame     | Alarm Sound System                 |

---

# 📂 Project Structure

```bash
Driver-Drowsiness-Detection/
│
├── drowsiness_detector.py
├── shape_predictor_68_face_landmarks.dat
├── music.wav
├── requirements.txt
├── README.md
└── screenshots/
```

---

# ⚙️ Installation Process


## Step 1: Open Project Folder

```bash
cd Driver-Drowsiness-Detection
```

## Step 2: Install Required Libraries

```bash
pip install -r requirements.txt
```

---

# 📦 Required Libraries

```txt
opencv-python
scipy
imutils
pygame
dlib
numpy
```

---

# 📥 Download Shape Predictor File

Download the facial landmark predictor file from:

[https://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2](https://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2)

Extract the file and place:

```bash
shape_predictor_68_face_landmarks.dat
```

inside the project folder.

---

# ▶️ Run the Project

```bash
python drowsiness_detector.py
```

---

# 🧠 Working Principle

1. Webcam captures live video frames
2. Face is detected using Dlib
3. Facial landmarks are identified
4. Eye Aspect Ratio (EAR) is calculated
5. If EAR falls below threshold continuously:

   * Driver is considered drowsy
   * ALERT message appears
   * Alarm sound plays

---

# 👁️ Eye Aspect Ratio Formula

EAR = (||p2-p6|| + ||p3-p5||) / (2 ||p1-p4||)

Where:

* Vertical eye landmark distances are measured in numerator
* Horizontal eye landmark distance is measured in denominator

A low EAR value indicates closed eyes.

---

# 📸 Output Screenshots

## Open Eyes Detection

* Green contours appear around eyes
* System continuously monitors driver

## Drowsiness Detection

* ALERT message displayed
* Alarm sound triggered

(Add screenshots inside screenshots folder)

---

# 🔔 Features

✅ Real-time eye tracking
✅ Facial landmark detection
✅ Drowsiness alert system
✅ Alarm sound notification
✅ Webcam-based monitoring
✅ Lightweight and efficient system

---

# 💻 Hardware Requirements

* Laptop/Desktop
* Webcam
* Windows/Linux Operating System

---

# 📋 Software Requirements

* Python 3.x
* VS Code / PyCharm
* Required Python libraries

---

# 🚀 Future Enhancements

* Yawning detection
* Mobile notification system
* IoT integration
* Driver heart-rate monitoring
* AI-based fatigue prediction
* Raspberry Pi implementation

---

# 📊 Applications

* Smart vehicles
* Driver safety systems
* Transport monitoring
* Accident prevention systems
* AI-based automotive safety

---

# ✅ Advantages

* Improves road safety
* Reduces accident risks
* Non-intrusive monitoring
* Real-time performance
* Cost-effective solution

---

# ⚠️ Limitations

* Requires proper lighting
* Webcam quality affects performance
* May produce false alerts in some conditions

---

# 📚 References

1. OpenCV Documentation
   [https://opencv.org/](https://opencv.org/)

2. Dlib Library
   [https://dlib.net/](https://dlib.net/)

3. Python Official Documentation
   [https://www.python.org/](https://www.python.org/)

4. Research Paper:
   Real-Time Eye Blink Detection using Facial Landmarks

---

# 👩‍💻 Authors

* A. Ramya Sri
* P. Swetha

Department of Computer Science and Engineering
Mahatma Gandhi Institute of Technology

---

# 📌 Conclusion

The Driver Drowsiness Detection System successfully detects driver fatigue using Computer Vision and facial landmark analysis. By monitoring eye movements in real time and triggering alerts during drowsiness, the system helps improve road safety and reduce accidents caused by driver fatigue.

This project demonstrates the practical application of Artificial Intelligence and OpenCV in developing intelligent transportation safety systems.

---


