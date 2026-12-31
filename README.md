

# SignMed – Bidirectional Sign Language Communication System

**SignMed** is a web-based sign language communication system designed to help patients and doctors communicate more effectively, particularly when verbal communication is difficult.

The application uses computer vision and machine learning to recognize selected hand gestures and convert them into meaningful text. It also allows doctors to enter text that is converted into corresponding sign-language video clips for patients.

## Features

### 1. Sign-to-Text Translation
- Captures hand gestures through a webcam.
- Detects hand positions using OpenCV and CVZone.
- Uses a trained machine learning model to classify selected emergency signs.
- Converts recognized gestures into meaningful sentences.
- Displays prediction confidence.

### 2. Text-to-Sign Translation
- Allows doctors to enter text messages.
- Matches words with their corresponding sign-language video clips.
- Uses alphabet-level video fallback when a complete word video is unavailable.
- Displays sign-language videos for patient communication.

### 3. Patient–Doctor Communication
- Separate patient and doctor interfaces.
- Exchanges messages through Flask API endpoints.
- Uses AJAX polling to update communication screens.

### 4. Emergency Sign Recognition
The trained model recognizes five emergency-related signs:

- Breathless
- Cold
- Cough
- Help
- Vomit

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend | Flask |
| Machine Learning | TensorFlow, Keras |
| Computer Vision | OpenCV, CVZone, MediaPipe |
| Numerical Computing | NumPy |
| Frontend | HTML, CSS, JavaScript |
| Communication | Flask REST APIs, AJAX |
| Model Format | Keras H5 |

## Project Structure

```text
SignMed-Sign-Language-Translator/
│
└── SIGNMED/
    │
    ├── app.py
    ├── requirements.txt
    │
    ├── Models/
    │   └── EmergencyModel/
    │       ├── keras_model.h5
    │       └── labels.txt
    │
    ├── utils/
    │   └── model.py
    │
    ├── templates/
    │   ├── home.html
    │   ├── patient.html
    │   ├── doctor.html
    │   └── test.html
    │
    └── static/
        ├── css/
        │   ├── style.css
        │   └── test.css
        │
        ├── js/
        │   ├── home.js
        │   └── test.js
        │
        └── videos/
            └── Sign language video clips
```

## Installation and Setup

### Prerequisites

- Python 3.10 (recommended starting point; dependency compatibility may require adjustments).
- Webcam.
- Git.
- A code editor such as Visual Studio Code.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/SignMed-Sign-Language-Translator.git
```

### Step 2: Navigate to the Project Folder

```bash
cd SignMed-Sign-Language-Translator/SIGNMED
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Application

```bash
python app.py
```

### Step 6: Open in Browser

Visit:

```text
http://127.0.0.1:5000/
```

## Application Workflow

1. The patient opens the patient interface and performs a supported hand gesture in front of the webcam.
2. The application detects the hand using computer vision.
3. The trained model predicts the corresponding emergency sign.
4. The recognized sign is converted into a meaningful sentence.
5. The doctor can view the patient's message.
6. The doctor enters a text response.
7. The application searches for matching sign-language video clips and sends them to the patient interface.

## Model Information

The project uses a trained Keras model stored in H5 format.

The emergency classification model currently supports five categories:

- Breathless
- Cold
- Cough
- Help
- Vomit

A confidence threshold and prediction stability mechanism are used to reduce uncertain predictions.

## Future Enhancements

- Expand the sign recognition vocabulary.
- Improve recognition accuracy under different lighting conditions.
- Add support for continuous sign-language sentence recognition.
- Integrate text-to-speech functionality.
- Improve real-time communication between patient and doctor.
- Add secure user authentication and session management.
- Explore deployment with a suitable camera-streaming architecture.

## Limitations

- The current emergency recognition model supports only five predefined signs.
- Webcam access is required for live sign detection.
- The application currently uses an in-memory message store, so communication data is not persistent.
- The project is a prototype and is not intended to replace professional medical communication or emergency services.

## Disclaimer

SignMed is an academic project developed to demonstrate the use of machine learning and computer vision for accessible communication. Its predictions should not be used as a substitute for professional medical assessment.

## Author

**Swarali Zore**

B.Tech – Computer Science and Engineering  
Specialization: Artificial Intelligence and Data Science

