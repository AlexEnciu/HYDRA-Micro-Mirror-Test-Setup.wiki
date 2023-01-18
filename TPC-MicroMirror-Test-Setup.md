I did the test setup for measuring the agles between micromirrors. To achieve these, I used a linear motion system from a DVD unit controlled with an Arduino UNO, a laser pointer, and a webcam.
To control everything a C base Firmware was written for the Arduino and a Python base script for creating a GUI to control the system much easier and to integrate the webcam via the OpenCV library.
The Arduino Firmware can control the laser (ON OFF via relay), homing position switch to have a reference starting point and the direction and speed of the linear motion system.
The Python GUI allows the user to move the micromirror bundle at certain positions in absolute coordinates. To initiate a homing procedure via the "Home" function and to perform two types of DAQ (Point by Point or continuously via "DAQ point by point" and "DAQ 
continuously").

During DAQ, the system takes 200 images in Grayscale 8bit. These are furthermore analyzed via ImageJ to remove the background and to do a 3D reconstruction of the rays. By measuring the travel distance between two points the angle between 
micromirrors can be calculated.