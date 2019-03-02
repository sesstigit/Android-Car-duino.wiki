# Installing Carduino to Android Phone

**Note**: if you just want to install the app without modification, download the compiled apk file from [here](https://github.com/sesstigit/Android-Car-duino/blob/master/app/build/outputs/apk/app-universal-release.apk) and install it using these [Android instructions](https://www.androidpit.com/android-for-beginners-what-is-an-apk-file).  Otherwise continue these instructions ...

Steps are:
## Open Android Studio on your PC with the Android-Car-duino project

## Compile the project
![android studio compile](images/android_studio_compile.png)

## Install to phone
 - First connect your Android phone to the USB port of your PC
![android studio run on mobile](images/android_studio_run_on_mobile.png)
 - click on the play button
 - select the installation target, i.e. should be the name of your phone
 - click ok to begin the installation

## Run app
 - The app will be auto-launched.
 - While the mobile phone is connected to the PC via USB, it is possible to view application logs in the "Logcat" window of Android Studio.
 - after disconnecting the phone, you can still run the app named Carduino.
 - You must grant the app permissions to use the phone's camera.  See settings -> apps -> Carduino -> permissions
 - The app looks like this

![carduino app main screen](images/carduino.png)

 - Turn the Car on to activate its bluetooth module
 - On your mobile phone, enable bluetooth, and then pair with the Car.  A pairing code is required, but is normally 1234 or 0000.
 - Launch the Carduino app
 - Mount the phone on the car
 - Modify settings and advanced settings if required
 - Click on "Auto Drive" to start autonomous driving
 