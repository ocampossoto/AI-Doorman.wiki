# AI-Doorman 
[Source Code](https://github.com/ocampossoto/AI-Doorman/blob/master/source_code.py)

AI Doorman is an artificial system which uses motion and camera sensors to provide an intelligent doorman guarding your home.
The general concept for this system is as follows:
Person approaches the door
1. Motion sensor turns on light after detection
2. Camera captures a picture
3. Notification through email a with picture and timestamp 

## OUR APPROACH
###  Hardware
1. Using a Raspberry Pi 3
2. Motion sensors HC-SR501
3. Raspberry Pi Camera
4. Relay for Arduino
### Software
1. Python

## HOW IT WORKS
1. The motion sensor detects motion within it’s view.
2. Relay is activated which is wired to the light switch.
3. Camera is then activated and starts recording a video.
4. Once motion stops video recording stops. 
5. Since video is in .h264 format it is converted to .mp4.
6. Video is then sent through email.



