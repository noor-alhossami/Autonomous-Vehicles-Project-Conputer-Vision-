# computer-vision-project
University computer vision project using Python
# Car Tracking with YOLO

This project uses **Computer Vision** to detect and track cars in a video using the **YOLO (You Only Look Once)** object detection model. Detected cars are highlighted with bounding boxes in real-time or from a video file.

## Features

- Detects cars in a video using YOLO.
- Draws bounding boxes around each detected car.
- Supports video file input.
- Can be adapted for real-time webcam tracking.

## Requirements

- Python 3.x
- OpenCV (`opencv-python`)
- NumPy (`numpy`)
- PyTorch (for YOLO models)
- YOLOv8 weights

```bash
pip install opencv-python numpy torch
