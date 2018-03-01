# Android Studio is used to compile the app
Android Studio tutorial:
 = https://developer.android.com/studio/intro/index.html
- gradle=build language.  You can configure gradle to output multiple apps with different configurations using the same source code.
- shortcut for reformat indentation = ctrl-alt-L
- shortcut for code completion = ctrl-space
- systrace and logcat are used for debugging - they show memory usage etc.


## Summary of Changes from Petroula version:
* app\build.gradle updated "compileSdkVersion"
 * note: Gradle is the language used to build apps, e.g. build a different app version for each phone architecture.
* app\build.gradle updated paths from Unix format to Windows format
* updated gradle-wrapper.properties to "distributionUrl=https\://services.gradle.org/distributions/gradle-3.3-all.zip"
* app and OpenCVLibrary build tools version updated to 27.0.2
* Removed old OpenCV2411, and use OpenCV340 instead
 * import OpenCV340 module by pointing at its java directory
 * but android.hardware.camera2 does not work.  Fix???
* change dependency from 2411 to 340 version
* fix in "Autodrive.java" file to load library "opencv_java3" instead of "opencv_java"
* fix opencv.dir in local.properties
* delete calss NativeCamResView as is uses a deprecated API
* Updated hardcoded MAC address of car Bluetooth device in 

How the App works:
The main screen allows you to change some basic configuration options, and also to:
* enter autodrive mode
* enter manual drive mode
*  pair bluetooth
* enter advanced settings
Bluetooth is used for all communication between the Android device and the App.  There are some hardcoded strings such as "carduino" MAC address, and the UUID for the SerialPortService ID.  All data sent over bluetooth is encoded/decoded using the Netstrings class.
Java files are:
- "AdvSettingsActivity" handles the advanced settings GUI screen.  It changes Autodrive settings.
- "Autodrive" loads library autocv_java3 for processing camera images, and Autodrive for driving.  It seems to wrap the Autodrive C++ code in a Java class.
- "AutomaticCarDriver" uses opencv library to process images.  The class only has a constructor and a method called "processImage" which calls Autodrive.drive() and BluetoothConnection.send().
- "BluetoothConnection" has a method called runBT which established a bluetooth socket connection and in a new thread is processes incoming data, calling SensorData.handleInput() each time data is available. It also has a send method which encodes data.  A method sendToManualMode encodes direction instructions from the GUI.
- "BluetoothPairing" lists the available bluetooth devices, and then pairs with the one chosen by the user.
- "CameraActivity" is called when the user selects auto driving mode.  It calls AutomaticCarDriver() and logs debugging information to a view called "R.id.debugConsole".  The debug information is all the car sensor readings!
- "carConfiguration" defines constants such as maxAngle and maxspeed.  Other constants are not used.
- "Data"  this is just a dummy test class.  Can be removed because it is never used.
- "MainActivity" sets up the main screen of the Android app GUI.  It then processes the OnClick methods, and depending which button was pressed, registers an Intent and then starts it, e.g. "startActivity(changeToCamera)" for autodriving, or "startActivity(changeToManual) for manual mode.  Only exception is parking which calls Autodrive directly. 
- "ManualActivity" simply sends commands from the manual forward/back/left/right buttons over bluetooth to the car.
- "Netstrings" simply provides a method to decode data from the car, and encode data to the car.
- "PairDeviceActivity" displays the paired devices (from history) and allows the user to pair with any of those devices.
- "SensorData" has Autodrive param setter methods for ultrasonic, infrared, gyro and razor sensors after reading the values from the car via bluetooth using handleInput(). Note: the debug code is currently commented out.
- "Settings" only enables/disables debug.
