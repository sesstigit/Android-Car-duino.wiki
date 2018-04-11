All the image processing for the autonomous car is done in the C++ library "Autodrive".  Autodrive is included in the app/src/main/jni/Audodrive folder of the Carduino app (call this folder $AUTODRIVE_HOME)

Autodrive can be tested standalone using some example driver programs written for both Linux and Windows:

## Linux Driver programs
```
cd $AUTODRIVE_HOME
# Makefile compiles the library and the driver programs
cd Sample
# Run Autodrive on a lane-following video.  Autodrive will display the tracked lanes.  Press space bar to move to next video frame.
./test_drive
# Run a simple program to test the library API (sets and gets parameters)
./test_main
# Run Autodrive on a lane-following video, but display each image manipulation in a separate window, e.g. Canny edge detection, birdseye transform.
./test_image_manip
```

## Windows Driver programs
* cd VisualStudioSample/ConsoleApplication1/
* Include test_drive.cpp into Visual Studio project
  * runs Autodrive on a lane-following video
* Include sample_main.cpp into Visual Studio project
  * runs simple tests of the library API (sets and gets parameters)
* Include ../../Sample/test_image_manip.cpp into Visual Studio project.
  * runs Autodrive on a lane-following video, but displays each image manipulation in a separate window
