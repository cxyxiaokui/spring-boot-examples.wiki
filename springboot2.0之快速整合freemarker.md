## 查看示例程序说明
最近在学习SpringBoot 2.0 学习的同时将自己的一些学习代码放入到github上，方便自己知识回顾的同时，又可以与大家一起分享我的代码共同学习。每个示例程序都保存在各自的分支中。在克隆项目后通过切换分支查阅每个示例程序的代码（前提是你本地已经安装了git）

快速搭建SpringBoot2.0 示例程序对应的分支是： [lesson3_freemarker](https://github.com/zhuoqianmingyue/springbootexamples/tree/lesson3_freemarker) 或者在master分支上直接查看
[master lesson3_freemarker](https://github.com/zhuoqianmingyue/springbootexamples/tree/master/lesson3_freemarker)

SpringBoot 官方比较推荐使用thymeleaf，由于自己对freemarker相对比较熟悉，所以这里我们介绍一下如何使用freemarker当前前端页面使用。
## SpringBoot使用freemarker操作步骤
### 1 添加freemarker starter依赖
在pom.xml 中引入 spring-boot-starter-freemarker 依赖具体代码如下：
```html
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-freemarker</artifactId>
</dependency>
```
### 2 创建模版页面和访模版问页面Controller
在resources 下 templates 创建test目录新建 freemarkDemo.ftl 内容如下
```html
<h1>springBoot freemark hello world!</h1>
```
创建Controller编写访问访问 方法使其跳转freemarkDemo.ftl页面。
```java
@Controller
@RequestMapping("/ftlDemo")
public class FtlController {
    @RequestMapping("/test")
    public String test(){
        return "test/freemarkerDemo";
    }
}
```
### 3 测试访问freemark页面Controller
输入controller访问url 进行测试
![图片](https://img-blog.csdn.net/20180916214322114?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)
​