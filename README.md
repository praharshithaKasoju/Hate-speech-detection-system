# 🛡️ Hate Speech Detection System

A full-stack AI-powered web application that detects **hate speech**, **offensive language**, and **neutral content** from both text and voice input — with support for **English and Telugu**.

---

## 🚀 Features

- 📝 **Text Analysis** — Type or paste any text to classify it instantly
- 🎙️ **Voice Analysis** — Upload audio; speech is transcribed and then classified
- 🌐 **Multilingual** — Supports English and Telugu (native script + Tenglish)
- 🔊 **Verdict Message** — Human-friendly audio/text verdict for each result
- ⚡ **Fast & Offline** — TF-IDF + Logistic Regression model, no external ML API needed

---

## 🧠 Tech Stack

| Layer     | Technology                          |
|-----------|-------------------------------------|
| Frontend  | React 18, Vite, Axios               |
| Backend   | FastAPI, Uvicorn                    |
| ML Model  | Scikit-learn (TF-IDF + Logistic Regression) |
| Speech    | SpeechRecognition (Google Web Speech API) |
| TTS       | pyttsx3                             |

---

## 📁 Project Structure

```
├── backend/
│   ├── main.py                  # FastAPI app & endpoints
│   ├── model.py                 # ML model training & prediction
│   ├── preprocess.py            # Text cleaning pipeline
│   ├── voice.py                 # Speech-to-text (audio → text)
│   ├── tts.py                   # Text-to-speech verdict
│   ├── hate_speech_model.joblib # Pre-trained model
│   ├── tfidf_vectorizer.joblib  # Pre-trained vectorizer
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── components/
│   │   │   ├── TextPanel.jsx
│   │   │   ├── VoicePanel.jsx
│   │   │   └── ResultCard.jsx
│   │   └── api.js
│   └── package.json
└── README.md
```

---

## ⚙️ Setup & Run Locally

### Backend

```bash
cd backend
python -m venv venv
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open your browser at **http://localhost:3000**

---

## 📡 API Endpoints

| Method | Endpoint         | Description                        |
|--------|------------------|------------------------------------|
| GET    | `/health`        | Health check                       |
| POST   | `/predict-text`  | Analyze text for hate speech       |
| POST   | `/predict-voice` | Upload audio and analyze speech    |

---

## 👥 Team

Built as a collaborative team project.

---

## 📄 License

This project is for educational purposes.
