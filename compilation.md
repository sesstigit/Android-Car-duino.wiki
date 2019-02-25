# Android Studio is used to compile the app
If you have not used Android Studio before, try the tutorial:
 = https://developer.android.com/studio/intro/index.html
 * The build language is "gradle".  It controls how the App is compiled and linked.   You can configure gradle to output multiple apps with different configurations using the same source code.
 * Android Studio helps with debugging the App.  E.g. systrace and logcat can show errors, show memory usage etc.

## Compilation Steps
Just a warning that compiling the project was not straigtforward.  The Android app is written in Java but also uses the Android-Car-duino C++ code.

### 1. Get Android Studio from [here](https://developer.android.com/studio)
Android Studio is used to compile Android apps

### 2. Download and extract the openCV for android sdk: [Download link](http://sourceforge.net/projects/opencvlibrary/files/opencv-android/)
The OpenCV library does computer vision.

### 3. Download the Android-NDK [Download Link](http://developer.android.com/tools/sdk/ndk/index.html)
The Android NDK allows us to compile C++ code into the Android app.

### 4. Start Android Studio

### 5. Set paths in the local.properties file
If you are using gradle from command line or terminal, you have to create the file manually.
If you are using android studio, first import the project, then add the ndk dir to the created file.
The local.properties file should contain the following lines, and must NOT be added to git:

```
sdk.dir= **ANDROID SDK DIR**
ndk.dir= **ANDROID NDK DIR** 
opencv.dir= **OPENCV ANDROID SDK DIR**
```

Windows file separators ('') and drive letter separators (':') must be escaped ('\\') .The following is an example:

```
sdk.dir=F\:\\Java\\Android\\android-sdk
ndk.dir=F\:\\Java\\Android\\android-ndk-r10d
opencv.dir = F\:\\OpenCV\\OpenCV-android-sdk
```

 - Start Android Studio
 - Note: the autodrive library is all placed inside the namespace "Autodrive" to avoid name clashes such as make_unique() which is also in the std namespace.

### 6.  See screenshot for compile button [here](https://github.com/sesstigit/Android-Car-duino/wiki/apk) 
Hopefully the app will compile.  If not, analyse the errors, fix and try again.

## Summary of Changes from Petroula version:
* updated gradle version
* updated "compileSdkVersion" in app\build.gradle
* updated app\build.gradle paths from Unix format to Windows format. Can this be made cross-platform?
* updated openCV from OpenCV2411 to OpenCV340
* update app\build.gradle to produce a makefile Andriod.mk which recompiles the C++ autodrive library whenever the library code is changed.
* changed advanced configuration options to support setting car max speed and max angle, as well as the sensitivity of the Canny line detection algorithm.
* changed autodrive C++ library code:
  * attempt to make it more modular and easy to maintain by following [these coding standards](https://google.github.io/styleguide/cppguide.html).
  * changed the image normalisation algorithm to CLAHE.
  * added support for both BGR and RGBA input images.
  * made lane detection during initialisation more robust.
  * made line following more robust by steering the search box back to its initial localtion when a line is lost.
