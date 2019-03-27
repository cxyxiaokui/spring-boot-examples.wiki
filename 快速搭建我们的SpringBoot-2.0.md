# 快速搭建我们的SpringBoot 2.0 

## 查看示例程序说明

最近在学习SpringBoot 2.0 学习的同时将自己的一些学习代码放入到github上，方便自己知识回顾的同时，又可以与大家一起分享我的代码共同学习。每个示例程序都保存在各自的分支中。在克隆项目后通过切换分支查阅每个示例程序的代码（前提是你本地已经安装了git）

快速搭建SpringBoot2.0 示例程序对应的分支是： [lesson1_quickstart](https://github.com/zhuoqianmingyue/springbootexamples/tree/lesson1_quickstart) 

## SpringBoot 2.0 简单介绍

关于SpringBoot 我这里简单说明一下：



1. SpringBoot不是对Spring功能上的增强，而是提供了一种快速使用Spring的方式。
2. 开箱即用，无需XML配置，没有代码生成。同时也可以修改默认值来满足特定的需求。
3. 提供了一些大型项目中常见的非功能性特性，如嵌入式服务器、安全，健康检测、外部配置、支持热启动等。
4. 为SpringCloud 搭建微服务提供啦基础。

## 学习SpringBoot2.0 基础环境配置

在搭建前首先要确保一下你本地是否配置了 JDK 和maven 的基础环境。SpringBoot 2.0 Maven 必须是3.2及以上版本，JDK必须是1.8 或更高。关于如何配置JDK 和Maven 到你的本地环境这里就不过多阐述啦。

## 三种方式快速搭建我们的SprignBoot2.0 项目

搭建SpringBoot 可以根据我们个人的习惯使用的IDEA 来进行SpringBoot 项目的快速搭建。这里我通过三种方式来介绍如何快速搭建我们的SpringBoot项目

1 Spring Tool Suite (STS)

这个工具是Spring官方提供的插件 我们可以去官网进行下载。具体操作方式请 访问我之前写的一篇博客进行查看[Spring Tool Suite（STS））快速搭建SpringBoot](https://blog.csdn.net/ljk126wy/article/details/83587631

2 IntellJ IDEA

相信很多人在使用IntellJ IDEA 具体操作方式请 访问我之前写的一篇博客进行查看 [IntellJ IDEA 快速搭建SpringBoot](https://blog.csdn.net/ljk126wy/article/details/82722388)

3 访问 https://start.spring.io/

记得第一次学习的时候访问https://start.spring.io/ 是如下图所示的样子

![1553697646086](https://img-blog.csdnimg.cn/20190327231807460.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly96aHVvcWlhbm1pbmd5dWUuYmxvZy5jc2RuLm5ldA==,size_16,color_FFFFFF,t_70)

当时最新的版本是 2.1.0.RELEASE 如今仅仅几个月的时间https://start.spring.io/ 就是如下图的模样了

![1553697771664](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\1553697771664.png)

新的样式比以前更好看 更简单啦。说了这么多开始介绍如何使用创建我们的SpringBoot 代码。

如下图所示我们选择用maven 方式创建 语言选择java 输入我们的maven坐标和项目描述。

![1553698113578](https://img-blog.csdnimg.cn/20190327231301598.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly96aHVvcWlhbm1pbmd5dWUuYmxvZy5jc2RuLm5ldA==,size_16,color_FFFFFF,t_70)

选择maven 项目为jar包 方式 通过根据你本地的java 版本选择 我本地的java版本是 JDK 1.8



![1553698299240](https://img-blog.csdnimg.cn/20190327231332209.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly96aHVvcWlhbm1pbmd5dWUuYmxvZy5jc2RuLm5ldA==,size_16,color_FFFFFF,t_70)

选择完成后点击如下图中的See all  选择 web 具体操作如下图所示：



![1553698321513](https://img-blog.csdnimg.cn/20190327231401768.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly96aHVvcWlhbm1pbmd5dWUuYmxvZy5jc2RuLm5ldA==,size_16,color_FFFFFF,t_70)

![1553698352199](https://img-blog.csdnimg.cn/20190327231424693.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly96aHVvcWlhbm1pbmd5dWUuYmxvZy5jc2RuLm5ldA==,size_16,color_FFFFFF,t_70)

点击如下图所示 Generate Project  按钮 就会生成一个空的SpringBoot 项目的代码。

![1553698370669](https://img-blog.csdnimg.cn/2019032723144750.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly96aHVvcWlhbm1pbmd5dWUuYmxvZy5jc2RuLm5ldA==,size_16,color_FFFFFF,t_70)

生成后如下图所示： 将红色框的文件夹和文件删除 导入我们的IDEA 中即可。Helloword 示例程序请参考IntellJ IDEA和Spring Tool Suite (STS) 的的介绍。

![1553698448738](https://img-blog.csdnimg.cn/20190327231506765.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly96aHVvcWlhbm1pbmd5dWUuYmxvZy5jc2RuLm5ldA==,size_16,color_FFFFFF,t_70)