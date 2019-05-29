## 查看示例程序说明
最近在学习SpringBoot 2.0 学习的同时将自己的一些学习代码放入到github上，方便自己知识回顾的同时，又可以与大家一起分享我的代码共同学习。每个示例程序都保存在各自的分支中。在克隆项目后通过切换分支查阅每个示例程序的代码（前提是你本地已经安装了git）

快速搭建SpringBoot2.0 示例程序对应的分支是： [lesson5_thymeleaf ](https://github.com/zhuoqianmingyue/springbootexamples/tree/lesson5_thymeleaf)或者在master分支上直接查看 [master lesson5_thymeleaf](https://github.com/zhuoqianmingyue/springbootexamples/tree/master/lesson5_thymeleaf)

Thymeleaf 和 Velocity、FreeMarker 一样都是模板引擎，SpringBoot 官方推荐使用的模板引擎。
## SpringBoot使用Thymeleaf 操作步骤
引入thymeleaf starter依赖
```html
		<!-- thymeleaf 相关依赖 -->
		<dependency>
		    <groupId>org.springframework.boot</groupId>
		    <artifactId>spring-boot-starter-thymeleaf</artifactId>
		</dependency>
```
application.properties 的相关配置
```
#关闭 Thymeleaf 的缓存开发过程中无需重启
spring.thymeleaf.cache = false
#设置thymeleaf页面的编码
spring.thymeleaf.encoding=UTF-8
spring.thymeleaf.mode=HTML5
#设置thymeleaf页面的后缀
spring.thymeleaf.suffix=.html
#设置thymeleaf页面的存储路径
spring.thymeleaf.prefix=classpath:/templates/
```
编写访问thymeleaf 页面 controller
```java
@Controller
@RequestMapping("/hello")
public class ThymeleafHelloWrodController {
	
	@RequestMapping("/thymeleaf")
	public String helloThymeleaf(Model model){
		model.addAttribute("hello","hello Thymeleaf！");
		return "hello/index";
	}
}
```
定义thymeleaf 页面
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	<p th:text="${hello}">hello</p>
</body>
</html>
```
测试结果如下：
![图片](https://raw.githubusercontent.com/zhuoqianmingyue/springbootexamples/master/lesson5_thymeleaf/src/main/resources/static/0.png)
