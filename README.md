# Gym_Trainer – AI-Powered Virtual Fitness Trainer

AI Gym Coach is an AI-powered virtual fitness trainer developed using Python. It uses Computer Vision and Artificial Intelligence to analyze exercise movements, detect body posture, count repetitions, and provide workout feedback.

## Technologies Used
- Python
- Streamlit
- OpenCV
- MediaPipe
- NumPy
- Groq API
- gTTS
- SQLite
- WebRTC

## Features
- Real-time human pose detection
- Exercise detection
- Automatic repetition counting
- Exercise posture analysis
- AI-powered coaching feedback
- Voice-based instructions
- Workout tracking

## Project Structure
- `LandingPage/` – Landing page interface
- `Main App/` – Main application
- `Main App/core/` – Core exercise functionality
- `Main App/detectors/` – Exercise detection
- `Main App/services/vision/` – Computer Vision processing
- `Main App/services/coaching/` – AI coaching and voice feedback

## Run Locally

```bash
pip install -r "Main App/requirements.txt"
streamlit run "Main App/main.py"
```
