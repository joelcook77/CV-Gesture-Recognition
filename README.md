# CV Gesture Response
# Interprets gestures from pose data provided by mediapipe

***This is a republishing of part of a code repository contributed to by me and two others. I do not claim sole responsibility for this work. Please inquire for the details of the other contributors.***

## Contents:
This repository contains contains a demo python script called "gesture classification" which showcases the computer vision gesture classification functionality of our project.

Link to Mediapipe docs:
https://ai.google.dev/edge/mediapipe/solutions/vision/gesture_recognizer/python

## Setup:
- The program is compatible with Python 3.12.10, 3.13 is NOT compatible as it is incompatible with mediadpipe 0.10.14.
- Mediapipe 0.10.14 is required for this program (uses features deprecated in later versions).
- If using python 3.12:
Terminal:
```
pip install mediapipe==0.10.14 opencv-python numpy
```
- If using python 3.13:
Terminal:
```
py -3.12 -m venv venv312
venv312\Scripts\activate
pip install mediapipe==0.10.14 opencv-python numpy
```
*Run from the virtual environment (venv)*
