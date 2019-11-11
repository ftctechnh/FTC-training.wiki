## Introduction
Teams who compete in the _FIRST_ Tech Challenge (FTC) can use computer vision to help their robots navigate autonomously during a match.  The FTC software can "grab" images from a camera and use these images to look for and track objects on the field.  The FTC software has built-in support for two computer vision technologies:

1. Vuforia - [Vuforia](https://www.ptc.com/en/products/augmented-reality/vuforia) is PTC's _augmented reality_ technology.  Teams can use Vuforia to identify two-dimensional (2D) _image targets_ and use these targets as reference points for autonomous navigation.
    - Each season, FIRST provides 2D image tagets that can be used as navigational reference points.
    - If Vuforia recognizes an image target, it provides very accurate information about the robot's location relative to the target.
    - A robot can use this information to navigate autonomously on the field.
    - Special Vuforia image targets, known as _VuMarks_, can also be used to encode hidden game information on the field.

2. TensorFlow Lite - [TensorFlow Lite](https://www.tensorflow.org/lite/) is a lightweight version of Google's [TensorFlow](https://www.tensorflow.org) _machine learning_ technology that is designed to run on mobile devices such as an Android smartphone.  
    - Each season FIRST creates a TensorFlow _inference model_ that can be used to "look" for specific game elements .
    - If TensorFlow recognizes an object, it returns location info about the identified object.
    - A robot can use this location information to navigate to the recognized object.
    - Note that in the FTC control system, the TensorFlow software uses the Vuforia software to "grab" images from the camera while it is looking for or tracking game elements. 
        * TensorFlow only uses Vuforia to get the camera images.  
        * TensorFlow does all its own object detection and tracking independently, without any other help from Vuforia.

## TensorFlow vs Vuforia (Which One Should I Use?)
### Vuforia Advantages
* Very efficient with a fast detection rate (estimated 15 to 20 detections per second).
* Provides accurate, relative location of robot to target in field coordinates.
### Vuforia Disadvantages
* Specifically only looks for 2D image targets.
* Image targets must have a large amount of detail and uniqueness in order to be accurate and useful.
* Vuforia must see the image target clearly in order to calculate location to the target.
### TensorFlow Advantages
* TensorFlow learns how to recognize target objects, not just specific images.
    - Recognizes objects in spite of different backgrounds.
    - Recognizes objects in varied lighting conditions.
    - Recognizes objects even when objects are oriented in different positions.
* TensorFlow can be taught how to distinguish between similar looking (but still distinct) objects, such as a Stone and a Skystone from the 2019-2020 challenge.
### TensorFlow Disadvantages
* TensorFlow is computationally intensive and has a low detection rate (an estimated 1 to 2 detections per second).
* If TensorFlow recognizes and object in its field of view, it only returns location information on where the target object is within its field of view.



    - Recognize
* TensorFlow can recognize target objects against varied backgrounds, in varied lighting conditions, and when among oth

Vuforia is very efficient and has a fast detection rate (an estimated 15 to 20 detections per second) and it provides very accurate localization information, even when only part of the target image is in the camera'a field of view.


  TensorFlow is more computationally intensive and has a lower detection rate (an estimated 1 to 2 detections per second with the current FTC control system hardware).  Also, TensorFlow only returns the location of the detected object within the However, Vuforia requires that the camera have a clear view of the image target, while TensorFlow can recognize the game elements, even if the image target is not fully visible.

FTC robots also have the option to use another computer vision technology, Vuforia, to aid in autonomous navigation.  [TODO INSERT LINK TO VUFORIA TUTORIAL]. Similar to TensorFlow, Vuforia uses images from a camera to identify targets on the field and provide precise relative location and orientation information to the robot.  However, Vuforia specifically looks for 2D pictures (referred to as _image targets_) when it does its target identification and tracking.  This is slightly different from TensorFlow, which looks for an actual object.  TensorFlow makes _inferences_ (i.e., educated guesses) on what objects in its field of view are target objects.


For the 2019-2020 challenge, TensorFlow can recognize and track the Stone and Skystone game elements, while Vuforia can recognize and track the 2d sticker or printed image on the face of the Skystone.

Vuforfia is very efficient and has a fast detection rate (an estimated 15 to 20 detections per second) and it provides very accurate localization information, even when only part of the target image is in the camera'a field of view.  TensorFlow is more computational intensive and has a lower detection rate (an estimated 1 to 2 detections per second with the current FTC control system hardware).  However, Vuforia requires that the camera have a clear view of the image target, while TensorFlow can recognize the game elements, even if the image target is not fully visible.

In the 2019-2020 challenge, for the Skystone game element, with its printed 2D image, Vuforia also can report its relative position and orientation as described in the separate Vuforia tutorial.  To repeat: navigating to a Skystone can be done with either Vuforia alone, or with TensorFlow using Vuforia (as described in **this** tutorial).  The choice of using TensorFlow Lite or Vuforia can depend on the best results based on distance, lighting, accuracy, camera placement and other factors.

With or without the Skystone interaction, Vuforia also can be used alone to navigate the overall FTC game field using fixed 2D vision targets throughout the field.  This is described in a separate tutorial called ‘[Basic Vuforia for Blocks](https://github.com/WestsideRobotics/FTC-training/wiki/Basic-Vuforia-for-Blocks-.)’[TODO UPDATE THIS LINK WHEN DOC IS PLAYED IN THE PRODUCTION WIKI LOCATION).


Teams who compete in the FIRST Tech Challenge (FTC) can use computer vision and artificial intelligence/machine learning to help their robots navigate autonomously during a match. The FTC control system can "grab" images from a camera and use these images to look for and then track or navigate to objects on the field.

The FTC Control system has built-in support for two computer vision/artificial intelligence technologies:

TensorFlow Lite - TensorFlow Lite is a lightweight version of Google's TensorFlow machine learning technology that is designed to run on mobile devices such as an Android smartphone.
Support for TensorFlow was introduced with the 2018-2019 challenge, Rover Ruckus.
For each season, FIRST creates a TensorFlow inference model that can be used to "look" for specific game elements on the field.
If TensorFlow Lite recognizes an object, it will returns relative location about the identified object in its field of view.
A robot can use the relative location to navigate to a target object.
Vuforia - Vuforia is PTC's augmented reality technology. For FTC, teams can use Vuforia to identify two-dimensional (2D) image targets and use these targets as reference points for autonomous navigation.
Support for Vuforia was introduced with the 2016-2017 challenge, Velocity Vortex.
For each season, FIRST provides 2D image tagets that can be used as navigational references points on the field.
During the Relic Recovery season, VuMarks (which are special 2D image targets that contain encoded information) were used to provide "hidden" information that robots could use to score additional points.
If Vuforia recognizes an image target, it returns information about the robot's location and orientation with respect to the image target.
A robot can use this information to navigate autonomously on the field.