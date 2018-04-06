# Tips'n'Tricks for Using Carduino

## Auto Driving Mode

For autodrive to work, require:
 - a road where each lane is slightly wider than the car.
 - the road can be single lane or multi-lane.  It will drive in the right lane.
 - at startup, the car will self-calibrate.  It assumes a *straight section* of road for this step.

If the car does not navigate well, performance improvements may be achieved using Advanced Settings page.
* Each of the Advanced Settings and their effect is described [here](https://github.com/sesstigit/Android-Car-duino/blob/master/app/src/main/jni/Autodrive/src/imageprocessor/ImageConfig.h)

## Manual Driving Mode

Reversing a model car generally requires two steps:
1. Apply the brake to stop - by pushing the trigger on the remote control forwards)
2. Release the brake - by letting go of the trigger
3. Engage reverse - by pushing the trigger forwards again.

Hence in manual mode of Carduino, reverse also requires two steps.
1. Press down arrow enough times so speed < 0 (braking mode)
2. Press square botton to set speed = 0 (neutral)
3. Press down arrow again to reverse.  Press more times to increase reversing speed.

## Debugging Bluetooth
A full log of bluetooth communications can be captured on the Android phone.  This allows us to inspect commands Carduino sent to the car, as well as the car sensor readings.
 - see the Wiki article on [Debugging Bluetooth](https://github.com/sesstigit/AndroidCar/wiki/Debugging_Bluetooth).


## Debugging the Android App
Android Studio provided good debugging capabilities. Software errors and missing dependencies are flagged during the compilation process.

The App can also be deployed to a "Virtual Device" and tested there. In this testing, the App is displayed on the computer screen inside a virtual phone. However, in this mode functionality is limited.  It does not communicate with the car via bluetooth, and it does not have camera images (not that I could work out anyway).  However, it is useful to check basic App GUI functionality.
