# 🤟 Indian Sign Language (ISL) Translator

A full-stack AI-powered Indian Sign Language (ISL) Translator that enables real-time sign language recognition and text-to-sign conversion. The application uses Computer Vision and Deep Learning to recognize hand gestures from a webcam and translate them into text, making communication more accessible for individuals with hearing and speech impairments.

---

## 📌 Features

- 🎥 Real-time Indian Sign Language recognition using webcam
- 🤖 AI/ML model for accurate gesture prediction
- 📝 Converts recognized signs into text
- 🔄 Text-to-Indian Sign Language conversion
- 🌐 Responsive React.js frontend
- ⚡ REST API integration between frontend and backend
- 📷 Live video processing using OpenCV
- 🚀 Fast and scalable backend using Flask/FastAPI

---

## 🛠️ Tech Stack

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3

### Backend
- Python
- Flask / FastAPI
- REST API

### AI & Machine Learning
- TensorFlow
- Keras
- OpenCV
- NumPy

---

## 🏗️ Project Architecture

```
                Webcam
                   │
                   ▼
         OpenCV Video Capture
                   │
                   ▼
      TensorFlow/Keras AI Model
                   │
         Predicted Sign/Text
                   │
           Flask/FastAPI API
                   │
                   ▼
            React Frontend
                   │
                   ▼
      Display Recognized Text
                   │
                   ▼
      Text-to-Sign Translation
```

---

## 📂 Project Structure

```
ISL-Translator/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── models/
│   ├── api/
│   ├── app.py / main.py
│   ├── requirements.txt
│   └── utils/
│
├── dataset/
├── README.md
└── LICENSE
```



## 🎯 How It Works

1. The webcam captures live hand gestures.
2. OpenCV processes each video frame.
3. The trained TensorFlow/Keras model predicts the corresponding ISL gesture.
4. The backend exposes prediction results through REST APIs.
5. React.js displays the recognized text in real time.
6. Users can also enter text to generate the corresponding sign representation.

---

## 💡 Future Enhancements

- Support complete sentence recognition
- Voice output from translated text
- Improved model accuracy with larger datasets
- Multi-language support
- Mobile application
- Continuous sign recognition
- User authentication and history

---

## 📸 Screenshots

> Add screenshots of your application here.

- Home Page
- Live Camera Detection
- Prediction Result
- Text-to-Sign Conversion

---


## ⭐ If you like this project

Give this repository a ⭐ and consider contributing!
