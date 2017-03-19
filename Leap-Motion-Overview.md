# **Leap Motion Overview/ 简介**

###### This is a translation and summary of official developer doc, original site is linking here:

[Leap Motion Coordinate Systems (developer java doc)](https://developer.leapmotion.com/documentation/java/devguide/Leap_Overview.html)

## Introduction/ 简介

#### Optical sensors and infrared light/ 光学传感器和红外传感器

![sensor](https://di4564baj7skl.cloudfront.net/documentation/images/Leap_View.jpg)


#### Direction and placement/ 设备方向设置

![direction diagram](https://di4564baj7skl.cloudfront.net/documentation/images/Leap_Axes.png)


#### Effective range and angle/ 有效角度和高度, 覆盖角度约为150度，高度约为25mm-600mm(以设备表面为起点计算)

![tracking area](https://di4564baj7skl.cloudfront.net/documentation/images/Leap_InteractionBox.png)


## Tracking data/ 捕捉模式和内容 


#### Arms/ 手臂
![arms](TBA)

*（TBA）The orientation, length, width, and end points of an arm/ 捕捉小臂的方向长度、宽度以及起终点，当手肘不再相机捕捉区域时，leap motion将基于历史数据计算出实时位置*


#### Hands/ 手掌

![hands](https://di4564baj7skl.cloudfront.net/documentation/images/Leap_Palm_Vectors.png)

*palmNormal() and direction() vectors*

*The orientation of the hand/手掌方向.*


#### Figners/ 手指


###### Finger tips/ 指尖

![figners](https://di4564baj7skl.cloudfront.net/documentation/images/Leap_Finger_Model.png)

*Finger |Finger_tipPosition|_ and |Finger_direction|_ vectors*

*The position of a finger tip and the general direction in which a finger is pointing/ 指尖位置和手指指向方向*


###### Bone/ 指节 
![bone](https://lopdog.bn1304.livefilestore.com/y3mrvPjnkbMUt1-GpTLtY55QUwCXEE5SRr3aUnHNkjc6fu1chH76nG3T0t6q7L17QJ11rvHkxqf8Morb5z4ElyhiF0_aXnVOBCTpQJljXJm4LW7AQ4hyHZWIq-dknPJC9qmy-nxlBNcjkPv47y-ogRb5cqXRpIsWKXX9vF5PJVQCN8?width=684&height=486&cropmode=none)

*Bone object*

*The position and orientation of each anatomical finger bone. All fingers contain four bones ordered from base to tip/ 每个指节的位置和方向，每根手指包括从手掌到指尖四个指节*


#### Sensor Images/ 相机数据


###### *Raw sensor image with superimposed calibration points/ 叠加校准系统的相机数据*

![raw sensor image](https://di4564baj7skl.cloudfront.net/documentation/images/Leap_Image_Raw.png)


###### *Camera image/相机数据*

![infrad sensor image](https://di4564baj7skl.cloudfront.net/documentation/images/Leap_Image_Rays.png)