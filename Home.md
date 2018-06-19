This code implements an Android app to autonomously drive a model car.  It uses the camera on the Android device to see the road, as well as making use of the car's sensors (infrared, ultrasound, gyroscope) to avoid obstacles.

The code uses the opencv computer vision library to process images for navigation.  The concept is:
* convert the colour image into grayscale
* apply edge detection to outline landmarks such as lane lines
* highlight the lane lines by filling small spaces between edges
* apply a threshold to remove noise
* locate the lane lines from the image and fit them to a curve, i.e. fit a polynomial function
* from the two lane lines, identify if the car is in the correct position.  If not correct the position using a PID controller.
* use the curvature to predict which way to turn the car.

These steps can be seen in the following video with the thumbnails showing the grayscale lane highlighting, a birdseye view of the lanes, and lane line detection using windows or a fitted polynomial.  The large image shows the detected lane area. The lane lines are tracked by the software on a recorded video of a track.

[![Video of software lane tracking](https://img.youtube.com/vi/BqRXNolwQtA/0.jpg)](https://www.youtube.com/watch?v=BqRXNolwQtA)

Unfortunately, when dealing with real hardware (rather than just a video), things are a lot harder.  The software works, but with caveats due to the hardware!  This video shows the car struggling to run at slow speeds (the motor and gears are not designed for this task).  If the car travels any faster the image processing won't keep up and so the car will not navigate correctly (the old Android phone is too slow).  Also, when the lanes curve too sharply, the lane lines go out of view.  This is due to the Android phone camera not having a fisheye or wide-angle lens.

[![Video of 1 lap of real car](https://img.youtube.com/vi/YrO6NqYweGo/0.jpg)](https://www.youtube.com/watch?v=YrO6NqYweGo)

Based on this experiment we would recommend:
1) Fisheye lens on camera to have a wide field of view.  This should help navigation of sharp bends in tracks.
2) Brushed motor to cope better with slow speeds.  Alternative is a pinion gear for slow speeds.  I.e. try navigating at slow speeds first, and then try faster.

The advanced lane finding algorithm performs better than the standard algorithm shown in the following video.  The standard algorithm tracks the line by following any white pixels (after performing canny edge detection on the binarized image).  Hence the algorithm is easily distracted by noise.  In this example, the right lane is tracked correctly, but the left lane is missed due to it instead finding the edge of the tiles.

[![Video of standard lane tracking](https://img.youtube.com/vi/S-Nk2eIx7sA/0.jpg)](https://www.youtube.com/watch?v=S-Nk2eIx7sA)

Fundamentally, this implementation uses a Software 1.0 stack as described by the [director of AI at Tesla](https://electrek.co/2018/06/11/tesla-ai-director-insights-autopilot-computer-vision-neural-net/).  Everything is **programmed manually** to detect and then follow the lane lines.  This results in complex computer code written in procedural languages (mixture of C++ and Java).  The software can get confused by things it has not been programmed to cope with such as strange lighting, or by other lines on the track, e.g. the gap between tiles, or the skirting board of a wall.

A more modern approach is to use Software 2.0, as per [the Donkey Car](https://docs.donkeycar.com/guide/calibrate/).  The idea is to **train the car to drive** rather than explicitly telling it how to drive via programming.  To do that, you must manually drive the car around the track while recording the video, steering and acceleration.  The Donkey Car uses deep learning to learn from the recording.  It should then be able to navigate the same track autonomously.  The success of the Donkey Car therefore depends on having training data to cover all situations, e.g. what if an obstacle is put in the way, or driving at night, or the track changes slightly?

Installation Instructions:
* [Prerequisites](prerequisites)
* [Compilation using Android Studio](compilation)
* [Android device setup](android)
* [Installing the Carduino App](apk)

Usage Information:
* [How it works](High-Level-Description)
* [Tips for using Carduino](using)
* [Testing Autodrive Library](Testing-Autodrive-Library)
