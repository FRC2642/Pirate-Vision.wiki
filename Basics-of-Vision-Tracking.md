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

# Required materials
1) [RoboRIO](https://www.andymark.com/NI-roboRIO-p/am-3000.htm)
2) [Green 60 mm HALO LEDs](https://www.superbrightleds.com/cat/led-headlight-accent-lights/)
3) [Microsoft Lifecam HD-3000 USB Webcam](http://www.andymark.com/Microsoft-Lifecam-HD-3000-Camera-p/am-3025.htm)
4) [Reflective Material 3M Tape](http://www.andymark.com/product-p/am-2934.htm)

Most years some reflective tape will come with your kit of parts. Other LEDs besides green can be used but is typically the go to color because the other two primary colors, blue and red, are alliance colors and could cause unwanted noise.