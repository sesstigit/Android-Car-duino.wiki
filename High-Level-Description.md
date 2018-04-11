# High Level Description: How it works

## Carduino App
* From the Carduino App main screen, the "Auto" button puts the car into autonomous driving mode.
* The App starts the Camera activity
* The camera image is scaled smaller (for faster processing)
* Each camera frame is processed by the C++ Autodrive library by calling Autodrive::drive()
* Autodrive::drive() calculates the steering angle and motor speed required to follow the road lane from this frame.
* Then Carduino calls Autodrive::angle_changed() to retrieve the calculated angle, and Autodrive::speed_changed() to retrieve the calculated speed.
* Carduino sends these values to the car motor and steering servo via bluetooth.  The BluetoothConnection.java send() method is used, resulting in say the string "t25" to turn the steering angle to 25 degrees.

## Autodrive::drive()
* The Autodrive library uses OpenCV (open computer vision) to process the images
* At startup, init_processing() is called.  It aims to find two lane lines in the image. The basic method is to apply the cv::Canny function for edge detection, then apply cv::Hough function to draw lines.  Only lines which are near vertical and which slope like straight lane lines are retained.  Once we have candidate lane lines, need to find a perspective for warping the image into a birdseye view.
* it is important to note that cv::Canny converts the colour input frame to an 8-bit grayscale image in which only detected edges are non-black (some shade of white).
* continue_processing() is called on all subsequent video images assuming that all steps in init_processing() succeeded.  This function also applies cv::Canny for edge detection, and uses the saved perspective to warp the image into a birdseye view.  It then uses some custom logic to follow each line marking the edges of the lane.  It keeps state between frames of where the left and right lane line was previously located. Then on the next frame it searches for the line starting at the previous location.  When it finds each line it follows the line (say for 40 pixels by simply following white pixels), and calculates the angle of the line.  These angles are used to decide the turning angle of the car.  If the lane lines are lost then the car speed is set to zero.
* continue_processing() also calls overtaking() which checks the car's ultrasonic and infrared sensor readings for obstacles in the path.  If an obstacle is detected, custom logic steers the car around the obstacle.