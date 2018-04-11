# Android Studio is used to compile the app
If you have not used Android Studio before, try the tutorial:
 = https://developer.android.com/studio/intro/index.html
 * The build language is "gradle".  It controls how the App is compiled and linked.   You can configure gradle to output multiple apps with different configurations using the same source code.
 * Android Studio helps with debugging the App.  E.g. systrace and logcat can show errors, show memory usage etc.

## Compilation Steps
 - TBD
 - Note: the autodrive library is all placed inside the namespace "Autodrive" to avoid name clashes such as make_unique() which is also in the std namespace.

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
