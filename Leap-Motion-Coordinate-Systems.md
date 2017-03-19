# **Leap Motion Coordinate Systems /坐标系统**

###### This is a translation and summary of official developer doc, original site is linking here:

[Leap Motion Coordinate Systems (developer java doc)](https://developer.leapmotion.com/documentation/java/devguide/Leap_Coordinate_Mapping.html)

## Leap Motion 坐标系


Leap motion使用的坐标系统和你所使用的坐标系未必是完全相同的，因而坐标确认和转换将是使用leap motion之前第一步要确认的事情

![Coordinate-Systems](https://di4564baj7skl.cloudfront.net/documentation/images/Leap_Axes.png)

[右手原则](TBA)

Distance Unit/长度单位： MM/毫米

Angle Unit/角度单位: radians/弧度制

Speed Unit/速度单位：mm/second|毫米/秒

Origin/原点：Leap Motion上表面中心点


## 坐标系Mapping

- XYZ坐标系选择：3D vs 2D(xy or xz)

- 重设区间

*取有效区间*

 ![区间](https://di4564baj7skl.cloudfront.net/documentation/images/CoordinateThermometer.png)

*转换区间*

 ![区间计算](https://lepdog.bn1304.livefilestore.com/y3mxg67lKe2TGMc5roxymT9i6AUUzT6FEb7IKXdN2pUHpFv4bV_gtrPUmV3OjJd7FRsvhxvW-GqtQu7Hy66mi6DslyvZFEVWNtyt1lgFQGdF1AqNqkvFb-v4NxY-_a6Ic1WCJsO6YB-sY6BF6ZOOXr7EkIO6P1-oEhWqeDVRGoFcew?width=438&height=205&cropmode=none)


- 区域选择

 ![区域选择](https://kupdog.bn1304.livefilestore.com/y3mUM4MtEc8Klf167OmMXIPT-AT6TbS8NF8-3nn-9babbmtVkkW7Lxe1ZuptRVKtHQ6M_glk3bex8IQ6SDuJcJKNvi0gOL_6wz_VZJHC7kY3hOy4SrIlZ77U248x-Jn840qr_TPySYlq3qXMCqU3y40Ueq7jEATgl3_2s86xsCAtm8?width=670&height=234&cropmode=none)

