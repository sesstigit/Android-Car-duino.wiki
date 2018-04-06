# Android Device Configuration

The Carduino app is not available on Google Play.  Hence it needs to be installed directly from the computer where the Carduino app was compiled.  Installation occurs over USB.  To make this work, the following steps are required:

## Developer Options
* Developer options are required to install apps over USB onto the Android device.  By default they are disabled.
* To enable developer options, open the Settings app. (Only on Android 8.0 or higher) Select System. Scroll to the bottom and select About phone. Scroll to the bottom and tap Build number 7 times. Return to the previous screen to find Developer options near the bottom.

## USB debug mode
* On the Android device, open the Settings app, select Developer options, and then enable USB debugging
* If this doesn't work, see more instructions  [here](https://developer.android.com/studio/run/device.html)

## Install OpenCV Manager
* "Open CV Manager" is available from Google Play.  On the Android device, open Google Play, search for "OpenCV Manager", and then install it.
* Note: OpenCV is the name of the Open Source Computer Vision Library.  After installing this app, the Android device has a library for object detection and recognition.  Carduino uses that library to process images from the camera.

## Install Carduino app (the app produced by this code repository)
* the app is easiest to install from Android Studio.  Instructions [here](apk).

## App permissions
* since the app uses images from the camera to navigate, it requires permissions to use the Android camera.  If this step is not done, the App will work in "manual" drive mode, but fail in "auto" mode.  To grant permissions, on the Android device select Settings -> Apps -> Carduino -> permissions -> allows access to camera.

## Pair the phone to the car's bluetooth
* ensure bluetooth is enabled on the Android device
* start the Carduino app
* click on BT (bottom right corner of screen)
* select the car's bluetooth (HC05)
* Note: all communication between the car and the Android device (phone) is via bluetooth.
