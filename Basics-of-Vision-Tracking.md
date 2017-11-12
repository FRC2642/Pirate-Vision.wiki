# Different Strategies for Vision
## Coprocessor
The most common way teams create a vision system is to develop the system on a separate computer like a Raspberry Pi or a NVIDIA Jetson. This has the advantage of being able to develop the system independently from a roboRIO. The downside is it adds a layer of complication because you have to power and control a second computer as well as create a reliable communication method from the coprocessor to the roboRIO. Processed information is passed along to the roboRIO. 

## Drive Station
The image is sent to the drive station computer and the drive station processes the image and sends the data back to the roboRIO. From my personal experience the lag from the field is so bad this is not a reliable method. Image data is bandwidth intensive and as the amount of bandwidth increases the response time decreases.

## Onboard
The image is directly processed on the roboRIO using the exact same code used to control the robot. This has several advantages. The first is that it's simple and that goes a long way in FRC and well most engineering. There is no need to go into learning how to set up a coprocessor to boot and run code as well as communicate to the roboRIO. The second is it allows the same camera to be used for both vision tracking and a normal camera for the drivers. The final advantage is that it is cheap and will only require the purchase of a LED light ring. This is the method that this tutorial will use.

# Theory
On the field for almost all FRC games is retroreflective tape. Retroreflective means that a light source will be reflected directly back at the source rather than bouncing off at an angle like a mirror. Tracking this tape will be the goal of this vision system.
![Retroreflective Example](https://s3.amazonaws.com/screensteps_live/images/Wpilib/288983/1/rendered/621F2EEB-8B59-40EB-8A29-6057EA7807A7.png)