# Masari (مساري)

Masari is an assistive mobile application designed to help visually impaired individuals independently identify the route numbers of approaching buses in Riyadh.

The application uses computer vision, object detection, and Optical Character Recognition (OCR) to recognize bus route numbers from live camera frames and announce them in Arabic using Text-to-Speech (TTS).

## Features

- Real-time bus and route number panel detection.
- Route number recognition using OCR.
- Arabic audio announcements.
- Vibration feedback.
- Audio replay of the last recognized route number.
- Simple and accessible user interface.

## Technologies Used

- Flutter and Dart — Mobile application development.
- Python — Backend development.
- YOLO26n — Bus and route number panel detection.
- PaddleOCR — Route number recognition.
- OpenCV — Image processing.
- FastAPI — Frontend and backend communication.
- Flutter TTS — Arabic audio feedback.
- Docker — Containerization.
- Microsoft Azure — Cloud deployment.

## System Workflow

1. Capture live camera frames.
2. Detect the bus front and its route number panel.
3. Verify the detected panel.
4. Extract the Region of Interest (ROI).
5. Recognize the route number using PaddleOCR.
6. Process and validate the recognized digits.
7. Announce the recognized route number in Arabic.

## Project Structure

- `frontend/` — Flutter mobile application.
- `backend/` — Backend services and detection pipeline.
- `backend/main.py` — FastAPI server.
- `backend/pipeline.py` — Object detection, OCR, and validation.
- `backend/best.pt` — Trained YOLO model.
- `backend/requirements.txt` — Python dependencies.
- `backend/Dockerfile` — Docker configuration.
- `backend/test_images/` — Sample images for testing.

## Installation and Setup

### Prerequisites

- Python 3.12 (for local backend setup)
- Flutter SDK
- Xcode (for iOS)
- A physical iPhone
- Internet connection

### 1. Backend Configuration

The backend is currently hosted on Microsoft Azure
and is expected to remain available until October 15, 2027.

The mobile application is configured to communicate
with the deployed backend by default.

If the Azure service is available, proceed directly
to the Frontend Setup section.

If the cloud service becomes unavailable, follow
the local backend setup instructions below.

### 2. Local Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a Python virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

The trained YOLO model (best.pt) is included in
the backend directory.

For local testing, update the baseUrl in the following file:

`frontend/lib/services/detection_api_service.dart`

Replace the Azure URL with the local server's IP
address and port.

Example:

```text
http://192.168.1.10:8000
```

Ensure that the mobile device and the computer running
the backend are connected to the same Wi-Fi network.

### 3. Frontend Setup

Open a new terminal in the project root directory
and navigate to the frontend directory:

```bash
cd frontend
```

Install the required Flutter dependencies:

```bash
flutter pub get
```

Connect an iPhone and configure the signing settings
in Xcode if required.

Run the application:

```bash
flutter run
```

## How to Use

1. Launch the application.
2. Press the Start button.
3. Grant camera access when prompted.
4. Point the camera toward an approaching bus.
5. Listen to the recognized bus route number in Arabic.
6. Press the Replay button to repeat the last announcement.
7. Press the Stop button to end detection.

## Testing

Sample images are available in the following directory:

`backend/test_images/`

The backend API can be tested locally through the
FastAPI interactive documentation at:

```text
http://localhost:8000/docs
```

## Notes

- The application requires an active connection to the backend.
- Recognition performance may vary depending on camera
  stability, viewing angle, and image quality.
- Debug image saving is enabled for testing purposes
  and should be disabled during normal operation.
