# Moving-Object-Detection
Moving object detection is a technique used in computer vision and image processing. Multiple consecutive frames from a video are compared by various methods to determine if any moving object is detected. 

## Working Principle

A video is nothing but a sequence of images (frames). If an object moves, its pixel values change between frames. By analyzing these differences, we can detect motion.

Basic Steps:

1. Capture video frames.
2. Convert frames to grayscale.
3. Apply noise reduction (Gaussian Blur).
4. Compare frames using motion detection technique.
5. Highlight detected moving objects with bounding boxes.
