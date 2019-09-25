### 简介

这是一个以电脑端软件编程，DLL文件的应用集项目。

就是打造一个以DLL文件的通用功能集，然后放到服务器上，让电脑端软件、安卓端软件等，可以调用服务器上，这个功能集的功能。



### 完整流程

功能插件→功能管理器→桥梁插件→用户端软件

注：如果是将功能应用到你编写的软件上等，则用户端软件就是你这个软件，接入到桥梁即可。

桥梁插件，也就是通信的方式，沟通之类的，比如：服务器TCP通信、数据报UDP通信、HTTP通信等等之类的。

### 请注意的事情

一些实例，只不过是一个轮子功能罢了，只不过是一种消息提醒的客户端罢了。别认为，功能集，只是做到这个事情而已。功能集，能做到什么事情，客户端能做到什么事情，取决于你，你想做啥功能的轮子，你想做啥功能的客户端。

### 实例效果之一

我做了一个实例，一个影视完结提醒的实例，实例文件见EQDLL应用集目录下的实例目录中。

注意，这不是说这个功能集、亦或者客户端，只是这个用途，只是消息提醒的用途，这只不过是一个轮子功能罢了，只不过是一个消息提醒的客户端罢了。你做什么功能，要取决于你了。

效果图

电脑端效果

![](https://github.com/soyoumi/universal-feature-set-exploration-project/blob/master/EQDLL%E5%BA%94%E7%94%A8%E9%9B%86/%E6%95%88%E6%9E%9C%E5%9B%BE/%E7%94%B5%E8%84%91%E7%AB%AF%E5%AE%9E%E9%AA%8C%E6%95%88%E6%9E%9C%2020190921132206.png)

![电脑端](https://github.com/soyoumi/universal-feature-set-exploration-project/blob/master/EQDLL%E5%BA%94%E7%94%A8%E9%9B%86/%E6%95%88%E6%9E%9C%E5%9B%BE/%E7%94%B5%E8%84%91%E7%AB%AF%20%E5%8F%B3%E4%B8%8B%E8%A7%92%E5%BC%B9%E5%87%BA%E7%AA%97%20%E6%8F%90%E9%86%92%E5%86%85%E5%AE%B9%20%E6%95%88%E6%9E%9C%E6%88%AA%E5%9B%BE.png)

手机端效果 

![](https://github.com/soyoumi/universal-feature-set-exploration-project/blob/master/EQDLL%E5%BA%94%E7%94%A8%E9%9B%86/%E6%95%88%E6%9E%9C%E5%9B%BE/%E5%AE%89%E5%8D%93%E6%89%8B%E6%9C%BA%E7%AB%AF%20%E7%8A%B6%E6%80%81%E6%A0%8F%E6%8F%90%E9%86%92%E5%86%85%E5%AE%B9%20%E6%95%88%E6%9E%9C%E6%88%AA%E5%9B%BE.png)

<img src="https://github.com/soyoumi/universal-feature-set-exploration-project/blob/master/EQDLL%E5%BA%94%E7%94%A8%E9%9B%86/%E6%95%88%E6%9E%9C%E5%9B%BE/%E6%89%8B%E6%9C%BA%E7%AB%AF%E5%AE%9E%E9%AA%8C%E6%95%88%E6%9E%9C%2020190921132143.png" height="330" width="200">