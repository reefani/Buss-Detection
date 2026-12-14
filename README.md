# Masari (مساري)

Masari is an assistive mobile application designed to help visually impaired individuals independently identify the route numbers of approaching buses in Riyadh.

The application combines computer vision, object detection, and Optical Character Recognition (OCR) to recognize bus route numbers from live camera frames and provide audio feedback to the user.

## System Workflow

1. Capture frames from the mobile camera.
2. Detect buses and their route display panels using YOLO.
3. Extract the Region of Interest (ROI).
4. Recognize the route number using PaddleOCR.
5. Process and validate the recognition results.
6. Announce the route number using Text-to-Speech (TTS).

## Technologies Used

- Flutter & Dart — Mobile application development
- Python — Backend development
- YOLO — Object detection
- PaddleOCR — Text recognition
- OpenCV — Image processing
- REST API — Frontend and backend communication
- Docker — Containerization
- Microsoft Azure — Cloud deployment

## Project Structure

- `frontend/` — Mobile application and user interface.
- `backend/` — Object detection, OCR, result validation, and API services.
