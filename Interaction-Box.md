# **Interaction Box ／最佳捕捉区域**

######This is a translation and summary of official developer doc, original site is linking here:

[Leap Motion Coordinate Systems (developer java doc)](https://developer.leapmotion.com/documentation/java/devguide/Leap_Coordinate_Mapping.html)

##有效捕捉的盒子区域

![interaction box](https://di4564baj7skl.cloudfront.net/documentation/images/Leap_InteractionBox.png)

*用户的手停留在盒子区域内将保证最有效的动作捕捉*

![front side diagram](https://di4564baj7skl.cloudfront.net/documentation/images/IBox_Diagram.png)
*正面尺寸示意图*

![right side diagram](https://di4564baj7skl.cloudfront.net/documentation/images/IBox_Diagram.png)
*侧面尺寸示意图*

![interaction height](https://kppdog.bn1304.livefilestore.com/y3mPAEzyAcbpvo653dTcN8lRVEglmYmoqjSo9hvyBjIhCBLCLq_IQzfGg-MEEv5tkZeuXLe9e5LvLzGjpxMfjc8jyFV58gti56UNnmVGKUuKzZ3At6RSm7XWG2D6LJHxYCyJ0m5AMR7nnxAzyhPABKeP6ImgvnOapZuLJuGgA3_mqo?width=660&height=503&cropmode=none)

*interaction box 的尺寸可被用户设定，交互高度（Interaction height）设置越高，有效捕捉区域越大。用户也可以设置自动交互高度，这样leap motion会根据实际交互行为调整interaction box的尺寸，例如当手到interaction box地面以下时，会减小interaction box尺寸，整个interaction box区域也会相对降低，反之依然。interaction height设置除了要考虑更大的有效交互区间之外还要考虑合适的交互高度，两者互相制约和影响*

*相应地，要实现最准确和流畅的动作捕捉，设计交互动作时可考虑使用interaction box的区间尺寸去代替leap motion 最大捕捉尺寸*
