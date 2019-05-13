## 查看示例程序说明
最近在学习SpringBoot2.0 学习的同时将自己的一些学习代码放入到github上，方便自己知识回顾的同时，又可以与大家一起分享我的代码共同学习。每个示例程序都保存在各自的分支中。在克隆项目后通过切换分支查阅每个示例程序的代码（前提是你本地已经安装了git）

快速整合JSP示例程序对应的分支是： [lesson4_jsp](https://github.com/zhuoqianmingyue/springbootexamples/tree/lesson4_jsp) 或者在master分支上直接查看
[master lesson4_jsp](https://github.com/zhuoqianmingyue/springbootexamples/tree/master/lesson4_jsp)

## 1 SpringBoot 使用 jsp 步骤快速介绍
1. 引入 spring-boot-starter-tomcat 依赖 并且 **scope**为 **provided**
2. 在配置文件中将视图设置成jsp
3. 创建src/main/webapp 目录下创建 WEB-INF 目录并在该目录下创建 jsp 文件
4. 创建访问 jsp 的 controller
5. 进行测试
## 2 springboot 使用jsp操作详细步骤
## 2.1 在pom.xml 添加支持Jsp 视图的依赖

```html
<!-- 非必选 -->    	
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>jstl</artifactId>
</dependency>
<!-- Provided 编译和测试的时候使用-->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-tomcat</artifactId>
    <scope>provided</scope>
</dependency>
<!-- 对jsp的支持的依赖 -->
<dependency>
    <groupId>org.apache.tomcat.embed</groupId>
    <artifactId>tomcat-embed-jasper</artifactId>
    <scope>provided</scope>
</dependency> 
```

2.2 application.properties 配置文件需要配置的信息
​
```html
server.port=8080
server.servlet.context-path=/sbe

spring.mvc.view.prefix=/WEB-INF/jsp/
spring.mvc.view.suffix=.jsp
```
2.3 创建src/main/webapp 目录并在该目录创建jsp

添加的路径位置 和jsp内容：

​![图片](https://github.com/zhuoqianmingyue/springbootexamples/blob/master/lesson4_jsp/src/main/resources/static/1.png)

jsp 文件内容如下：
​​​
```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
   ${welcome}
</body>
</html>
```

2.4 创建访问jsp页面的Controller
​
```java
@Controller
@RequestMapping()
public class JspController {
	
	@RequestMapping("/jsp")
	public String toJps(Model model) {
		model.addAttribute("welcome", "不建议使用jsp");
		return "welcome";
	}
	
}
```

测试结果

![图片](https://github.com/zhuoqianmingyue/springbootexamples/blob/master/lesson4_jsp/src/main/resources/static/2.png)

​
参考文献： 

[https://github.com/spring-projects/spring-boot/tree/v2.0.6.RELEASE/spring-boot-samples/spring-boot-sample-web-jsp](https://github.com/spring-projects/spring-boot/tree/v2.0.6.RELEASE/spring-boot-samples/spring-boot-sample-web-jsp)