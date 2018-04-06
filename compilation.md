# Android Studio is used to compile the app
If you have not used Android Studio before, try the tutorial:
 = https://developer.android.com/studio/intro/index.html
 * The build language is "gradle".  It controls how the App is compiled and linked.   You can configure gradle to output multiple apps with different configurations using the same source code.
 * Android Studio helps with debugging the App.  E.g. systrace and logcat can show errors, show memory usage etc.

## Compilation Steps
 - TBD

## Summary of Changes from Petroula version:
* app\build.gradle updated "compileSdkVersion"
 * note: Gradle is the language used to build apps, e.g. build a different app version for each phone architecture.
* app\build.gradle updated paths from Unix format to Windows format
* updated gradle-wrapper.properties to "distributionUrl=https\://services.gradle.org/distributions/gradle-3.3-all.zip"
* app and OpenCVLibrary build tools version updated to 27.0.2
* Removed old OpenCV2411, and use OpenCV340 instead
 * import OpenCV340 module by pointing at its java directory
 * removed references to android.hardware.camera2
* change dependency from OpenCV 2411 to 340 version
* fix in "Autodrive.java" file to load library "opencv_java3" instead of "opencv_java"
* fix opencv.dir in local.properties
* delete class NativeCamResView as it uses a deprecated API
* Updated hardcoded MAC address of car Bluetooth device in 