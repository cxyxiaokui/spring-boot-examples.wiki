# 1 快速演示如何使用Hibernate Validator进行数据校验
在开发restfull api 和普通的表单提交我们都需要对用户提交的数据进行校验，例如 用户姓名不能为空，年龄必须大于0 等等。这里我们主要说的是后台的校验，在SpringBoot 中我们可以通过使用 **Hibernate Validator** 来进行后台的数据校验的。接下来我们就开始介绍如何使用**Hibernate Validator** 来进行数据的校验。
我们操作过程是在wiki [SpringBoot2.0 开发restful 风格Api](https://github.com/zhuoqianmingyue/springbootexamples/wiki/SpringBoot2.0-%E5%BC%80%E5%8F%91restful-%E9%A3%8E%E6%A0%BCApi) 教程 基础之上进行的，具体代码请查看对应的分支是： [lesson2_restful_api](https://github.com/zhuoqianmingyue/springbootexamples/tree/lesson2_restful_api) 或者在master分支上直接查看
[master lesson2_restful_api](https://github.com/zhuoqianmingyue/springbootexamples/tree/master/lesson2_restful_api)（包括了开发restful 风格Api和 Hibernate Validator校验的代码）
## 添加用户Api 新增数据校验处理
我们在添加用户的功能来进行改造 用户添加功能未加校验代码如下：

用户Model类代码如下：
```java
public class User {
    private String name;
    private Integer age;
    //省略get and set 方法
}
```
用户Controller代码如下：
 ```java
    @RequestMapping(value = "",method = RequestMethod.POST)
    public void add(User user){
        log.info("添加用户成功："+"name:{},age:{}",user.getName(),user.getAge());
    }
   ```
 
### 第一步我们先再User类上添加校验的注解：
  ```java  
public class User {
	@NotEmpty(message="请输入您的名称！")
	private String name;
	@Max(value = 100, message = "年龄必须在20-100之间！")
	@Min(value= 20 ,message= "年龄必须在20-100之间！" )
    private Integer age;
    ..省略get 和set 方法
}
```

我们来大致说明一下 注解的含义：
 - **注解中message ：** 如果字段信息和检验规则不符合提示的错误信息。
 - **注解中的value:** 表示字段信息限定的值。
 - **@NotEmpty :** 表示name 变量不能为空，
 - **@Max:** 表示年龄的最大值是多少
 - **@Min:** 表示年龄的最小值是多少

### 第二步就是对**用户添加方法**进行改造
**用户添加方法**中的 **User参数** 需要声明  **@Valid**  注解，添加该注解主要是指定要校验的参数实例，然后在添加用户方法中添加 **BindingResult** 参数，
**BindingResult：** 主要是存储校验结果的数据，我们可以通过 **BindingResult** 来判断校验是否通过和获取校验错误提示信息。
具体代码如下：
  ```java
    @PostMapping()
    public User add(@Valid User user,BindingResult bindingResult){
    	if(bindingResult.hasErrors()) {
    		String defaultMessage = bindingResult.getFieldError().getDefaultMessage();
    		System.out.println(defaultMessage);
    		return null;
        }
        log.info("springboot添加用户成功："+"name:{},age:{}",user.getName(),user.getAge());
		return user;
    }
```
### 代码进行测试演示：
#### 测试用户名称为空的情况
![图片](https://img-blog.csdnimg.cn/20190115170902418.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
后台日志输出如下： 
![图片](https://img-blog.csdnimg.cn/20190115170947909.png)
#### 测试年龄不在20到100 的数据 
![图片](https://img-blog.csdnimg.cn/20190115171011858.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
后台日志输出如下： 
![图片](https://img-blog.csdnimg.cn/20190115171036131.png)
# 2  Hibernate Validator详细介绍
Hibernate Validator 是 实现JSR349的校验框架，他默认提供已经定义好的校验注解，我们经常使用的大致如下：
 - **@NotNull:** 校验字段是否为空
 - **@NotEmpty：** 校验数组集合map是否为空并且元素大于0
 - **@Max(value=)：** 限定指端的最大值
 - **@Min(value=)：** 限定字段的最小值
 - **@Size(min=, max=)：** 校验集合map元素数量的范围
 - **@Range(min=, max=)：** 校验数组String或者数据区间范围
 - **@Email：** 校验字段是否是邮箱
 - **@Past：** 校验是否是一个过期的日期
 - **@NotBlank:** 校验字符串是否非空 即 ！=null&& equals("")
 - **@Valid：** 声明要校验数据的类参数
