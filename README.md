# Vehicle Tracking & Direction-Based Object Counter

A real-time video-based object tracking and direction-aware counting system built using **YOLO + OpenCV + Ultralytics Solutions**.  
The system tracks objects across frames, detects when they cross a predefined region (line or polygon), and logs **IN / OUT movements** with cropped images and timestamps.

---

## 📂 Project Structure

- tracker.py # Core ObjectCounter logic (tracking, counting, logging)
- run_tracker.py # OpenCV runner script for video processing


---

## 🚀 Features

- 🎯 Object tracking with unique Track IDs  
- 📏 Line or Polygon-based region counting  
- 🔄 Direction-aware counting (IN / OUT)  
- 📦 Class-wise count analytics  
- 🖼️ Automatic cropped image saving on crossing  
- 📝 Timestamped daily logs  
- 🧵 Background AI analysis (non-blocking threads)  
- ⚡ Frame skipping for performance optimization  

---

## 🧠 Core Logic Overview

### tracker.py
- Implements the `ObjectCounter` class  
- Extends Ultralytics `BaseSolution`  
- Uses centroid tracking across frames  
- Detects region crossing using **Shapely geometry**  
- Determines movement direction (IN / OUT)  
- Saves cropped images of counted objects  
- Logs all events into daily folders  

### run_tracker.py
- Entry-point script for execution  
- Loads and processes video frames using OpenCV  
- Handles frame resizing and frame skipping  
- Displays annotated output in real time  
- Prints live statistics to the console  

---

## 🛠️ Requirements

- Python 3.9+
- OpenCV
- Ultralytics
- Shapely
- NumPy

Install dependencies:
```bash
pip install opencv-python ultralytics shapely numpy
```

- Ensure the YOLO model file (e.g. yolo12n.pt) is available in the project directory.

### Use Cases

- Traffic monitoring

- Vehicle flow analysis

- Entry / exit counting

- Surveillance analytics