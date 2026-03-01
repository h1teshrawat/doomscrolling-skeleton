# Doomscrolling Blocker

A computer vision-based application that detects when you're doomscrolling (compulsively ing scrollthrough social media) and interrupts you with motivational roasts and video interruptions to help you stay focused on your goals.

## Features

- **Real-time Face Detection**: Uses your webcam to monitor your eye position and detect doomscrolling behavior
- **Motivational Roasts**: Displays sarcastic and motivational messages when doomscrolling is detected
- **Video Interruption**: Plays a video file to disrupt your scrolling session
- **Smart Detection**: Uses advanced face landmark detection (dlib) with fallback to OpenCV Haar Cascades
- **Customizable**: Easy to modify roast messages and detection parameters

## Prerequisites

Before running this project, ensure you have:

- **Python 3.7+** installed on your system
- A working **webcam** connected to your computer
- At least **2 GB of free disk space** (mainly for dependencies)

## Installation

### 1. Clone or Download the Project

Download the project files to your desired location.

### 2. Install Python Dependencies

Navigate to the project directory in your terminal and run:

```bash
pip install -r requirements.txt
```

This will install:
- `opencv-python` - For video capture and face detection
- `numpy` - For numerical computations

### 3. Set Up dlib (Optional but Recommended)

For better face landmark detection, install dlib:

```bash
pip install dlib
```

Then download the face landmarks predictor file:

1. Download `shape_predictor_68_face_landmarks.dat.bz2` from:
   http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2

2. Extract the `.dat` file to the project directory (same folder as `main.py`)

**Note**: If dlib installation fails or you skip this step, the application will automatically fall back to OpenCV's Haar Cascades, which works reasonably well.

### 4. Add Your Rickroll Video (Optional)

To enable the video interruption feature:

1. Prepare a video file and rename it to `skyrim-skeleton.mp4`
2. Place it in the project directory (same folder as `main.py`)

Without this file, the application will still work but won't play videos when doomscrolling is detected.

## Running the Application

### Via Command Line

Navigate to the project directory and run:

```bash
python main.py
```

### Via Python IDE

Open `main.py` in your Python IDE (VS Code, PyCharm, etc.) and press Run.

## How It Works

1. **Starts Webcam**: The application activates your webcam and continuously monitors your face
2. **Detects Face Features**: Uses face detection to locate your eyes and face position
3. **Analyzes Eye Position**: Calculates eye aspect ratio to detect downward looking (typical of phone scrolling)
4. **Triggers Alert**: When doomscrolling behavior is detected:
   - Displays a motivational "roast" message on your screen
   - Plays the `.mp4` video file (if available) to interrupt you
5. **Continues Monitoring**: The cycle repeats until you adjust your gaze upward or away from the phone

## Customization

### Change Roast Messages

Edit the `roasts` list in `main.py`. Look for this section:

```python
self.roasts = [
    "You'll fail if you don't stop!",
    "Your dreams called - they want your attention back!",
    # ... add your own here
]
```

### Adjust Detection Sensitivity

Modify these parameters in the `__init__` method:

```python
self.roast_cooldown = 3  # Seconds between warning messages (higher = less frequent)
self.detection_threshold = 1  # Frames needed to confirm behavior (higher = more stable)
```

### Change the Video File

Replace or rename your video file to `skyrim-skeleton.mp4` in the same directory.

## Troubleshooting

### Issue: "ModuleNotFoundError: No module named 'cv2'"
**Solution**: Make sure you've installed the requirements:
```bash
pip install -r requirements.txt
```

### Issue: "Webcam not detected" or black screen
**Solution**:
- Check if another application is using your webcam
- Make sure your webcam is properly connected
- Try restarting the application
- Check device permissions for camera access

### Issue: "shape_predictor_68_face_landmarks.dat not found"
**Solution**: 
- This is optional. The application will automatically use OpenCV's Haar Cascades instead
- Or download the file as described in the Installation section

### Issue: Face detection is inaccurate
**Solution**:
- Make sure you have adequate lighting
- Try adjusting the distance from your webcam
- Ensure your face is clearly visible to the camera
- If using Haar Cascades, consider installing dlib for better accuracy

### Issue: Application is freezing
**Solution**:
- Close any resource-heavy applications
- Try running with less demanding detection settings
- Check your system's CPU/memory usage

## Exiting the Application

Press `Q` key or close the application window to stop the program.

## Performance Tips

- Use dlib instead of Haar Cascades for better accuracy (requires additional setup)
- Ensure good lighting for better face detection
- Close unnecessary background applications to free up resources
- Adjust `detection_threshold` for faster or more stable detection

## Disclaimer

This application is designed for personal use as a productivity aid. It uses your webcam for face detection only - no images are saved or transmitted. Make sure to use this tool responsibly and only in appropriate settings.

## Future Improvements

Potential features to add:
- Multiple camera support
- Different alert types and sounds
- Statistics tracking (doomscroll frequency, duration)
- Custom time-based blocking schedules
- Integration with popular social media apps

## License

This project is provided as-is for personal use.

## Support

If you encounter any issues:
1. Check the Troubleshooting section above
2. Verify all dependencies are installed correctly
3. Ensure your webcam is working with other applications
4. Check that all required files are in the correct directory


FEEL FREE TO USE! <3