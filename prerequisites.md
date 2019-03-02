1. **RC Car runnning AndroidCar**

This Carduino App does NOT use the RC car's receiver to control the motor and steering. Instead it makes a bluetooth connection to an Arduino board inside the car which in turn controls the motor and steering (and does other things too).  I.e. the prerequisite is that the car has an Arduino running C code from repository: https://github.com/sesstigit/AndroidCar or equivalent.

2. **Windows PC for compiling Carduino App (unless just installing pre-built apk file)**

The Windows PC needs the following:
 * [Android Studio](https://developer.android.com/studio/index.html): the main development environment for compiling the Carduino App.  Install Android Studio on a PC.
 * [Android NDK](https://developer.android.com/ndk/index.html): allows C/C++ code to be used in Android Apps.  The Autodrive software which processes the phone camera images for navigation was written in C++, so the Android NDK is required for compilation.  Just download and unzip the Android NDK on your PC.

3.  **Android Phone**

An Android Phone sits on the RC Car to control it.