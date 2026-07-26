# 🚨 Multimodal AI-Based Emergency Detection System

An intelligent, real-time monitoring system that fuses **computer vision** and **audio analysis** to automatically detect critical emergencies — fire, accidents, weapons, theft, and human falls — from live CCTV or webcam feeds.

By combining **YOLOv8 object detection** with **voice-based keyword recognition**, the system cross-validates threats across two independent signal sources, cutting down false alarms and improving overall reliability. When an emergency is confirmed, it automatically triggers an alert, captures a snapshot, and shares the location with the relevant stakeholders.

---

## 🎯 Key Features

- **Real-time video monitoring** — works with CCTV feeds or a standard webcam
- **Multi-class emergency detection** powered by YOLOv8:
  - 🔥 Fire
  - 🚗 Accident
  - 🔫 Weapon
  - 🕵️ Theft
  - 🧍‍♂️➡️🛌 Falling person
- **Voice-based emergency detection** — listens for distress keywords (e.g. *"help"*, *"fire"*)
- **Multimodal fusion** — combines visual and audio cues for higher confidence, fewer false positives
- **Instant alarm system** for on-site and remote alerts
- **Automated evidence capture** — sends a snapshot image + location the moment an emergency is confirmed
- **Web-based dashboard** built with Flask for live monitoring

---

## 🛠️ Tech Stack

| Category | Tools / Frameworks |
|---|---|
| Language | Python |
| Backend Framework | Flask |
| Detection Model | YOLOv8 (Ultralytics) |
| Computer Vision | OpenCV, NumPy, Pandas |
| Audio Processing | SpeechRecognition |
| Frontend | HTML, CSS, Bootstrap |

---

## 🏗️ Project Structure

```
emergency-detection/
│
├── models/          # Trained YOLOv8 weights
├── dataset/         # Training data
├── static/          # CSS, JS files
├── templates/        # HTML files
│
├── app.py           # Main Flask application
├── detect.py         # Detection logic (video)
├── audio.py          # Voice/keyword detection
├── utils.py          # Helper functions
│
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation & Setup

**1. Clone the repository**
```bash
git clone https://github.com/your-username/emergency-detection.git
cd emergency-detection
```

**2. Create a virtual environment**
```bash
python -m venv venv
venv\Scripts\activate     # Windows
# source venv/bin/activate   # macOS / Linux
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Run the application**
```bash
python app.py
```

---

## 🤖 Model Training

### Why YOLOv8?
- ⚡ Fast, real-time inference speed
- 🎯 High detection accuracy
- 🛠️ Simple to fine-tune on custom datasets

### Training Command
```bash
yolo task=detect mode=train model=yolov8n.pt data=data.yaml epochs=50
```

---

## ⚡ How It Works

1. Captures live video frames from the connected camera
2. Runs YOLOv8 inference to detect emergency-related objects/events
3. Simultaneously listens for spoken emergency keywords
4. Fuses video and audio detection results
5. **If an emergency is confirmed:**
   - Triggers the alarm
   - Captures a snapshot image
   - Sends an alert with location details

---

## 📊 Results

- ✅ ~90%+ detection accuracy
- ⚡ Real-time processing performance
- 📉 Reduced false positives through multimodal (video + audio) verification

---

## 🚀 Future Improvements

- 📱 Mobile application integration
- ☁️ Cloud deployment (AWS / GCP)
- 📍 Live GPS tracking
- 🧑‍🤝‍🧑 Face recognition for identifying repeat offenders/victims
- 🚓 Direct integration with emergency services (police/fire/ambulance dispatch)

---

## 👩‍💻 Author

**Santhosh Kumar**
B.Tech – Artificial Intelligence & Data Science
