# 🗣️ Voice Attendance System (Web)

This project is a Smart Voice-Based Attendance System for schools/colleges.  
Teachers can call roll numbers and students respond by saying **“Present”**.  
The system automatically marks attendance using voice recognition.

---

## ✨ Features

- 🎤 Voice-based attendance marking
- 🔊 Speaks student roll number and name
- ✔ Marks **Present / Absent** based on student response
- 🛑 Start & Stop controls for teacher
- 🧠 Automatic processing without typing
- 📱 Fully mobile-supported (Chrome Browser)
- 📍 Works for online/offline classrooms

---

## 🔧 Technology Used

| Component | Technology |
|----------|------------|
| Frontend | HTML, JavaScript |
| Speech | Web Speech API (SpeechRecognition + SpeechSynthesis) |
| Platform | Browser (Chrome recommended) |

---

## 📦 Setup Instructions

### 🖥 For Laptop / PC
1. Download the project files
2. Open **index.html** using Google Chrome
3. Click **Start Attendance**
4. Allow **Microphone Access**
5. Speak **"Present"** when name is called

---

### 📱 For Mobile
To enable voice recognition, the file must be opened through a **web server**:

#### Option A — Termux Server (Android)
```sh
cd /sdcard/Download/
python3 -m http.server 8080
