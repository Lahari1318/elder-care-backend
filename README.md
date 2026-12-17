# Elder Care – Behaviour-Based Wellness Monitoring for Elders

## About the Project

Elder Care is a Python-based wellness monitoring system
designed to monitor elderly individuals through real-time
video-based activity recognition.

The system uses computer vision and skeletal landmark
analysis to identify daily activities, detect unusual
behavioural patterns and generate alerts when potentially
risky situations occur.

## Features

- Real-time camera-based activity monitoring
- Human pose and skeletal landmark detection
- Recognition of daily activities such as eating, standing,
  walking, sleeping and waving
- Detection of potentially risky activities such as
  falling and staggering
- Activity predictions with percentage-based scores
- Motion and inactivity monitoring
- Personalized monitoring based on age and medical conditions
- Four risk levels: Low, Medium, High and Critical
- Real-time skeleton visualization

## Technology Stack

- Python
- OpenCV
- MediaPipe
- TensorFlow
- NumPy
- Computer Vision

## How It Works

1. The system captures video frames from the camera.
2. OpenCV processes the captured frames.
3. MediaPipe extracts human pose and skeletal landmarks.
4. The monitoring system analyzes body posture,
   movement and behavioural patterns.
5. Activities are identified using heuristic-based logic.
6. The system displays activity predictions and
   percentage-based scores.
7. Risk alerts are generated based on detected activities
   and inactivity patterns.

## Application Screenshots

### Eating Detection

![Eating Detection](Eating.png)

### Waving Detection

![Waving Detection](Waving.png)

### Falling Detection

![Falling Detection](Falling.png)

### High Risk Alert

![High Risk Alert](High%20Alert.png)

## Project Structure

| File | Description |
|---|---|
| run_monitor.py | Main application entry point |
| video_based_monitor.py | Real-time video monitoring |
| skeleton_extractor.py | Pose and skeletal landmark extraction |
| skeleton_model_wrapper.py | Activity recognition and model integration |
| personalized_monitor.py | Personalized wellness monitoring |
| text_based_monitor.py | Text-based activity assessment |
| config.py | System configuration |
| pose_landmarker.task | MediaPipe pose detection model |
| requirements.txt | Project dependencies |
| utils.py | Utility module |

## Installation and Setup

### 1. Clone the Repository

    git clone https://github.com/Lahari1318/elder-care-backend.git
    cd elder-care-backend

### 2. Install Dependencies

    python -m pip install -r requirements.txt

### 3. Run the Application

    python run_monitor.py

Follow the instructions displayed in the terminal and
select the live camera monitoring option.

## Applications

- Elderly wellness monitoring
- Assisted living environments
- Home-based elderly care
- Fall and inactivity detection
- Caregiver assistance

## My Contribution

Contributed to the backend development of the Elder Care
project, focusing on activity-monitoring components,
pose-based activity recognition, system integration
and local application testing.

## Limitations

- Detection performance depends on camera positioning,
  lighting and visibility of body landmarks.
- Activity scores are indicative predictions and do not
  represent clinically validated accuracy.
- The system is a wellness monitoring prototype and
  is not a replacement for professional medical supervision.

## Future Enhancements

- Improve activity recognition accuracy
- Integrate advanced trained activity recognition models
- Enable real-time caregiver notifications
- Develop a dedicated monitoring dashboard
- Store activity history for long-term behavioural analysis

## Project Status

Implemented and tested locally using real-time camera input.
