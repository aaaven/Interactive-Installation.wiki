# **Leap Motion Coordinate Systems /坐标系统**

######This is a translation and summary of offical developer doc, original site is linking here:

[Leap Motion Coordinate Systems (developer java doc)](https://developer.leapmotion.com/documentation/java/devguide/Leap_Coordinate_Mapping.html)

Leap motion使用的坐标系统和你所使用的坐标系未必是完全相同的，因而坐标确认和转换将是使用leap motion之前第一步要确认的事情

##Leap Motion 坐标系

![Coordinate-Systems](https://di4564baj7skl.cloudfront.net/documentation/images/Leap_Axes.png)
[右手原则](TBA)
Unit／单位： MM／毫米
Origin/原点：Leap Motion上表面中心点
The Leap Controller hardware itself is the center of this frame of reference. The origin is located at the top, center of the hardware. 


In its normal position, that is on a desk with the user on one side and the computer monitor on the other, the user is “in front” (+z) of the controller and the monitor screen is “behind”(-z) the controller. If the user enables automatic orientation, the Leap Motion software adjusts the coordinate system if the controller is reversed (the green LED is facing away from the user). However, if the user places their controller in a different position (upside down or sideways), the Leap Motion software cannot detect or adjust for this.

Design your application to encourage the user to not get too close to the Leap Motion Controller with visual cues; hovering your hands right over the controller increases the chance that fingers and hands will block each other from view.

