# 🏋️‍♂️ FitMentor AI — Real-Time AI Gym Coach

**Live App:** [https://fitmentor-ai-coach.streamlit.app/](https://fitmentor-ai-coach.streamlit.app/)  
**Landing Page:** [https://fitmentor-ai.vercel.app/](https://fitmentor-ai.vercel.app/)

A real-time, browser-based AI gym coaching application built with **Streamlit**, **MediaPipe Pose Landmarker**, **Streamlit WebRTC**, **Groq LLM**, and **gTTS**—tracking reps, sets, joint angles, and form cues live on camera with English and Hindi voice coaching.

## ✨ Features

- **Real-Time Pose & Joint Angle Tracking:** Frame-by-frame landmark analysis from your webcam with zero wearables required.
- **5 Supported Exercises:** Squats, Push-ups, Biceps Curls (Dumbbell), Shoulder Press, and Lunges with exercise-specific telemetry metrics.
- **English & Hindi AI Coach:** Switch between **English** and **Hindi** coaching language in the sidebar—persisting seamlessly across workout start, live form corrections, set completion milestones, and session wrap-up.
- **Automatic Rep & Set Counter:** Tracks total reps, current set progress, completed sets, and workout duration automatically.
- **Persistent Workout History:** Logs completed workouts per user with exercise summary, date, reps, sets, and active time.

## 🛠️ Tech Stack

- **Frontend & App Framework:** Streamlit, `streamlit-webrtc`, custom CSS/HTML
- **Computer Vision:** MediaPipe Tasks (`PoseLandmarker`), OpenCV (`cv2`), NumPy
- **AI Coaching & Voice:** Groq API, `gTTS` (Text-to-Speech)
- **Data & Persistence:** Pandas, SQLite / repository persistence layer
- **Landing Page Hosting:** Vercel (`fitmentor-ai.vercel.app`)
