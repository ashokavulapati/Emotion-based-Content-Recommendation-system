FER and Multi-Content Recommendation System

An AI-powered application that performs real-time Facial Emotion Recognition (FER) using a Convolutional Neural Network (CNN) and recommends personalized movies, books, and music based on the detected emotional state.

The application captures live video from a webcam, detects the user's face using OpenCV, predicts emotions with a trained CNN model, and displays personalized recommendations through a Streamlit web interface.

Features
Real-time webcam-based facial emotion detection
Face detection using OpenCV Haar Cascade
CNN-based emotion classification
Recognition of seven facial emotions
Ensemble prediction using primary and secondary emotions
Personalized recommendations for:
🎬 Movies
📚 Books
🎵 Music
Interactive Streamlit web interface
Fast and lightweight recommendation engine using CSV datasets
Emotion Classes

The model classifies the following emotions:

Angry
Disgust
Fear
Happy
Neutral
Sad
Surprise
Tech Stack
Category	Technology
Language	Python
Computer Vision	OpenCV
Deep Learning	TensorFlow, Keras
Frontend	Streamlit
Data Processing	NumPy, Pandas
Recommendation Data	CSV Files
System Architecture
                    Webcam
                       │
                       ▼
              Capture Video Frame
                       │
                       ▼
            Face Detection (OpenCV)
                       │
                       ▼
            Image Preprocessing
       • Grayscale
       • Resize (48×48)
       • Normalize
                       │
                       ▼
           CNN Emotion Recognition
                       │
                       ▼
        Emotion Probability Scores
                       │
                       ▼
     Primary + Secondary Emotion
        (Ensemble Prediction)
                       │
                       ▼
      Recommendation Engine
                       │
                       ▼
        Read CSV Recommendation Files
                       │
                       ▼
 Display Movies • Books • Music
                       │
                       ▼
             Streamlit Interface
Project Workflow
Step 1 – Capture Image

The webcam continuously captures live video frames.

Step 2 – Face Detection

OpenCV detects the user's face using a Haar Cascade classifier.

Step 3 – Image Preprocessing

The detected face is:

Converted to grayscale
Resized to 48 × 48
Normalized
Reshaped into CNN input format
Step 4 – Emotion Prediction

The processed image is passed to the trained CNN model, which predicts the probability of each emotion.

Example:

Emotion	Confidence
Happy	0.74
Neutral	0.17
Surprise	0.05
Sad	0.03
Angry	0.01
Step 5 – Ensemble Prediction

Instead of relying only on the highest-confidence prediction, the application identifies:

Primary Emotion (highest confidence)
Secondary Emotion (second highest confidence)

This helps provide more relevant recommendations for mixed emotional expressions.

Step 6 – Recommendation Engine

Based on the detected emotion, the system searches emotion-specific CSV datasets and retrieves suitable:

Movies
Books
Music

These recommendations are displayed instantly in the Streamlit interface.

Project Structure
FER-Multi-Content-Recommendation/
│
├── app.py
├── model.py
├── emotion_model.json
├── emotion_model.h5
├── haarcascade_frontalface_default.xml
├── movies.csv
├── books.csv
├── music.csv
├── requirements.txt
├── assets/
│   └── screenshots/
├── README.md
└── LICENSE
Installation
Clone the Repository
git clone https://github.com/<your-username>/FER-Multi-Content-Recommendation.git
Navigate to the Project Folder
cd FER-Multi-Content-Recommendation
Install Dependencies
pip install -r requirements.txt
Run the Application
streamlit run app.py
Required Python Libraries
streamlit
opencv-python
numpy
pandas
tensorflow
keras

Install them using:

pip install -r requirements.txt
Future Improvements
Replace CSV files with a database (MySQL or MongoDB)
Implement collaborative or hybrid recommendation techniques
Improve emotion recognition using advanced models such as EfficientNet or Vision Transformers
Add voice and text sentiment analysis for multimodal emotion detection
Deploy the application on Streamlit Cloud or Docker
Introduce user feedback to improve recommendation quality
Applications
Personalized entertainment platforms
Mental wellness support systems
Smart healthcare assistants
Human–computer interaction
Emotion-aware educational applications
AI-based recommendation systems
Learning Outcomes

This project provided practical experience in:

Computer Vision
Facial Emotion Recognition
Convolutional Neural Networks (CNN)
OpenCV
TensorFlow/Keras
Streamlit application development
Image preprocessing
Recommendation systems
Python programming
End-to-end AI application development
Acknowledgements
TensorFlow & Keras
OpenCV
Streamlit
FER datasets for emotion recognition
Python open-source community
License

This project is licensed under the MIT License. See the LICENSE file for details.
