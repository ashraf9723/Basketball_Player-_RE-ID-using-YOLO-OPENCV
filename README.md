# Basketball Player Tracking and Team Analysis

## Overview
This project provides a complete solution for analyzing basketball game footage.  
It uses the YOLOv8 object detection model to perform real-time tracking of players on the court.  
The system distinguishes between teams based on jersey color, assigns persistent IDs to each player (Re-ID), and maintains a live count of players for each team within the court boundaries.  

This tool is ideal for **sports analytics, coaching aids, and tactical analysis** of basketball games.

---

## Features
- **Player Detection**: Fine-tuned YOLOv8 for accurate player detection.  
- **Re-Identification (Re-ID)**: Bytetrack for consistent IDs, even with occlusions or re-entry.  
- **Court Boundary Selection**: Interactive polygon drawing to define the basketball court.  
- **On-Court Filtering**: Tracks/counts only players inside the court polygon.  
- **Team Classification**: K-Means clustering on jersey colors to separate teams.  
- **Live Team Counts**: Dynamic real-time counts for Team 1 and Team 2 on video.  
- **Clean UI**: Semi-transparent overlays for clarity, hides boundary during analysis.  
- **Object Filtering**: Ignores referees, basketballs, and non-player objects.  

---

## Project Structure
```bash
BBD/
├── weights/
│   └── best.pt               # Your trained YOLOv8 model weights
├── output_videos/            # Processed videos will be saved here
├── data.yaml                 # Dataset configuration (if needed)
├── detect.py  # Main script to run the analysis
└── README.md                 # This documentation file

# Create
python -m venv .venv

# Activate
# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
source .venv/bin/activate

#Install Dependencies
pip install ultralytics opencv-python numpy scikit-learn ByteTrack

# Navigate to your project folder
cd BBD

# Run the main script
detect.py

