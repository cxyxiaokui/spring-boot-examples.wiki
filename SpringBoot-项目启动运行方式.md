## 目录
- [SpringBoot 启动方式有那些？](#springboot-启动方式有那些)
- [每种启动方式操作演示](#每种启动方式操作演示)
   - [1 IDEA方式启动](#1-idea方式启动)
   - [2 Eclipse 启动方式](#2-eclipse-启动方式)
   - [3 springboot 应用的根目录下启动方式](#3-springboot-应用的根目录下启动方式)
   - [4 通过springboot 程序jar包启动](#4-通过springboot-程序jar包启动)
        - [指定 端口](#指定-端口)
        - [指定配置文件进行启动](#指定配置文件进行启动)
## SpringBoot 启动方式有那些？
SpringBoot 有4种方式进行启动，具体方式如下：

 1. IDEA方式启动
 2. Eclipse 方式启动
 3. springboot 应用的根目录下启动方式
 4. 通过springboot 程序jar包启动

## 每种启动方式操作演示
### 1 IDEA方式启动
选中我们的springboot 项目 我们可以通过下图操作方式进行 正常启动 或者 debug方式进行启动。
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303093359383.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
我们也可以通过打开springboot的启动类 右击 选择 Run StartdemoApplication 进行正常方式启动，选择 Debug StartdemoApplication 进行debug 方式的启动。
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303093510300.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
### 2 Eclipse 启动方式
通过Eclipse 创建好我们的springboot 项目后 选中项目然后点击 Run As 然后在点击 Spring Boot App 就可以启动我的名SpringBoot 项目。 **选择项目**-> **Run As**-> **Spring Boot App** 具体操作如下图：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303091732568.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
我们也可以通过Debug 方式进行启动 方式和上面一样，不同的是 我们要选择Debug As， **选择项目**-> **Run As**-> **Debug As** 具体操作如下图：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303091812638.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
除了通过上面选择项目的方式，我们还可以点击springboot 启动类，通过执行main方法来启动项目。具体操作如下图：
点击 Java Application 和 Sprign Boot App 效果是一样的。 
![在这里插入图片描述](https://img-blog.csdnimg.cn/2019030309201762.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
### 3 springboot 应用的根目录下启动方式
通过cmd 进入到我们springboot 项目的根目录中 然后执行 **mvn spring-boot:run** 就可以运行我们的springboot 项目啦。
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303094337465.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
startdemo 项目目录下内容如下： 
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303094611205.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)

### 4 通过springboot 程序jar包启动
我们可以通过将springboot 项目打包后，通过命令执行jar包的方式来启动我们的springboot 项目。
首先将程序打包并且跳过单元测试
**mvn clean package -Dmaven.test.skip=true**
将打好的ja包通过如下命令进行启动项目
**Java -jar xxx.jar**
具体操作方式如下图：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303095151275.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303095300392.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303095427786.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
#### 指定 端口
**java -jar -Dserver.prot=端口号**  **jar包名称**
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303095613620.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
#### 指定配置文件进行启动
在我们的application.ym 配置文件中配置如下图配置：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303100630510.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
创建我们开发环境的配置 具体配置如下图：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303100702555.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
创建我们的正式环境配置具体配置如下图
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303100731773.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
配置完成后执行 package 操作 具体操作如下图：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303100559683.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
**java -jar  -Dspring.profiles.active=配置文件后缀 jar包名称** 具体操作如下：![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303100952153.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)![在这里插入图片描述](https://img-blog.csdnimg.cn/20190303101040433.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)