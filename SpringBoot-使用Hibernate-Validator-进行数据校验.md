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
**注解中message ：** 如果字段信息和检验规则不符合提示的错误信息。
**注解中的value:** 表示字段信息限定的值。
**@NotEmpty :** 表示name 变量不能为空，
**@Max:** 表示年龄的最大值是多少
**@Min:** 表示年龄的最小值是多少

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
**Hibernate Validator **是 实现**JSR349**的校验框架，他默认提供已经定义好的校验注解，我们经常使用的大致如下：
**@NotNull:** 校验字段是否为空
**@NotEmpty：** 校验数组集合map是否为空并且元素大于0
**@Max(value=)：** 限定指端的最大值
**@Min(value=)：** 限定字段的最小值
**@Size(min=, max=)：** 校验集合map元素数量的范围
**@Range(min=, max=)：** 校验数组String或者数据区间范围
**@Email：** 校验字段是否是邮箱
**@Past：** 校验是否是一个过期的日期
**@NotBlank:** 校验字符串是否非空 即 ！=null&& equals("")
**@Valid：** 声明要校验数据的类参数
## 自定义规则注解
除了使用已定义的校验规则外，我们也可以根据自定的业务自定义校验规则,接下来我们介绍一下如何自定义 **Hibernate Validator**校验规则。
### 创建自定义规则无参数注解介绍
声明自定义注解需要我们

 1. 先创建自定义注解。
 2. 在自定义注解类上声明@Constraint元注解。
 3. 在@Constraint的属性validatedBy 中指定自定义逻辑处理类的class对象。
 4. 在自定义逻辑处理类中定义校验规则。

#### 1 创建自定义规则的注解
我们这里通过添加用户地区校验逻辑来进行讲解，如果用户是天津 北京 河北的用户就支持其进行用户的新增否则则不支持。

首先我们先创建名称为Addr的注解 具体代码如下：
```java
@Target({ ElementType.FIELD})//修饰的范围是成员变量
@Retention(RetentionPolicy.RUNTIME)//该注解被保留的时间长短 RUNTIME:在运行时有效
@Constraint(validatedBy = MyAddrValidator.class)//指定校验逻辑处理的Class
public @interface Addr {
	String message() default "不支持该地区！";
    Class<?>[] groups() default { };
    Class<? extends Payload>[] payload() default { };
}
```
**@Target **是注解的元注解 表示修饰的范围 @Target({ ElementType.FIELD}) 表示修饰的是成员变量
**@Retention **是注解的元注解 表示注解被保留的时间长短  @Retention(RetentionPolicy.RUNTIME) 表示在运行时有效
**@Constraint：** Hibernate Validator 定义元注解 指定处理校验规则的类
**String message()：**必须有的注解属性字段，该字段是用来定义不符合规则错误信息提示用的。
下面2行代码是自定义规则注解必须要添加的代码：
```java
Class<?>[] groups() default { };
Class<? extends Payload>[] payload() default { };
```
#### 2 在自定义逻辑处理类中定义校验规则逻辑

 1. **自定义逻辑处理类** 需要实现 **ConstraintValidator接口**
 2.  重写 **ConstraintValidator接口** 的**isValid **方法来完成校验规则的处理。

具体代码如下：
```java

public class MyAddrValidator  implements ConstraintValidator<Addr, String>{
	String[] addrArray = new String[]{"北京","河北","天津"};
	@Override
    public void initialize(Addr addr) {
        //启动时执行
    }
	@Override
	public boolean isValid(String value, ConstraintValidatorContext context) {
		for (String addrStr : addrArray) {
			if(addrStr.equals(value)) {
				 return true;
			}
		}
		return false;
	}

}
```
#### 测试自定义规则无参数注解
在**User类**中新增addr成员变量 然后将我们自定义规则注解声明在该字段上
```java
public class User {
	
	@Addr(message="我们仅支持北京河北天津的用户！")
	private String addr;
}
```
 通过调用addUser 方法来进行测试：
![图片](https://img-blog.csdnimg.cn/20190115180058243.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
![图片](https://img-blog.csdnimg.cn/20190115180124820.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
 ![图片](https://img-blog.csdnimg.cn/20190116110433512.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
![图片](https://img-blog.csdnimg.cn/2019011611045447.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
### 创建自定义规则有参数注解
还是上面的案例 你有么有发现我们将地区写死到了自定义注解类中，如果我们新增的话还需要修改自定义注解类，下面我们将地区通过注解的参数进行传入方式来限定用户的地区。

具体操作步骤如下：

 1. 通过@Constraint元注解的validatedBy 属性指定我们 **自定义逻辑处理内部类** Class对象（这个类在自定义注解中）
 2. **自定义逻辑处理内部类** 通过实现ConstraintValidato 接口重写initialize方法来获取到自定义注解中的值。
 3. 在 **自定义逻辑处理内部类** 重写 isValid 方法完成校验逻辑处理。

具体代码如下：
在自定义注解上声明 **自定义逻辑处理内部类** 的Class对象
```java
@Constraint(validatedBy = AddrWithParam.Validator.class)
public @interface AddrWithParam {
	
}
```
通过实现initialize 方法来接收自定注解传入参数的值。 
```java
public @interface AddrWithParam {
	
    public class Validator implements ConstraintValidator<AddrWithParam, String> {
    	String[] valueArray;
    	@Override
        public void initialize(AddrWithParam addrWithParam){
    		valueArray = addrWithParam.value();
        }
    }
}
```
具体代码如下：
```java
@Target({ ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = AddrWithParam.Validator.class)
public @interface AddrWithParam {
	String[] value();
	String message() default "不支持该地区！";
    Class<?>[] groups() default { };
    Class<? extends Payload>[] payload() default { };
    public class Validator implements ConstraintValidator<AddrWithParam, String> {
    	String[] valueArray;
    	@Override
        public void initialize(AddrWithParam addrWithParam){
    		valueArray = addrWithParam.value();
        }
		@Override
		public boolean isValid(String value, ConstraintValidatorContext context) {
			for (String addrStr : valueArray) {
				if(addrStr.equals(value)) {
					 return true;
				}
			}
			return false;
		}
       
    }
}
```
#### 自定义规则有参数注解测试
首先我们先再addr成员变量上声明AddrWithParam 注解 代码如下：
```java
public class User {
    ....
	@AddrWithParam(value = { "北京","河北","天津" })
	private String addr;
}
```
 ![图片](https://img-blog.csdnimg.cn/20190116112644924.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
![图片](https://img-blog.csdnimg.cn/20190116112748558.png)
![图片](https://img-blog.csdnimg.cn/20190116112844395.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
![图片](https://img-blog.csdnimg.cn/20190116112829366.png)
### 创建自定义规则枚举参数注解
像上面河北 天津这样的数据是一般是不会有变化的，我们可以将他们定义成枚举，通过将枚举的值传入自定义规则注解中来进行判断。

和上面自定义规则带参数注解处理方式是一样的，不相同的地方就是我们的注解参数由原来的string数组变成了枚举。示例代码如下：这里为了方便我们就将枚举定义在了注解的内部了。
```java
@Constraint(validatedBy = AddrWithEnum.Validator.class)
public @interface AddrWithEnum {
	public enum AddrEnum{ HEBEI,BEIJING,TIANJING};
    AddrEnum addr() default AddrEnum.BEIJING;
    
    public class Validator implements ConstraintValidator<AddrWithEnum, String> {
         .....
    }
}
```
具体的代码如下：
```java
@Target({ ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = AddrWithEnum.Validator.class)
public @interface AddrWithEnum {
	public enum AddrEnum{ HEBEI,BEIJING,TIANJING};
    AddrEnum addr() default AddrEnum.BEIJING;
    String message() default "不支持该地区！";
    Class<?>[] groups() default { };
    Class<? extends Payload>[] payload() default { };
    public class Validator implements ConstraintValidator<AddrWithEnum, String> {
    	
    	AddrEnum addrEnum;
    	@Override
        public void initialize(AddrWithEnum addrWithEnum){
    		addrEnum = addrWithEnum.addr();
        }
		@Override
		public boolean isValid(String value, ConstraintValidatorContext context) {
			System.out.println(value.equals(addrEnum.toString()));
			System.out.println(addrEnum.toString());
			System.out.println(value);
			if(value.equals(addrEnum.toString())) {
				return true;
			}
			return false;
		}
       
    }
}
```
进行测试：
首先我们先再addr成员变量上声明@AddrWithEnum注解 代码如下：
```java
public class User {
	
	@AddrWithEnum(addr = AddrEnum.BEIJING)
	private String addr;
}
```
#### 自定义规则枚举参数注解测试 
 ![图片](https://img-blog.csdnimg.cn/20190116123929861.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)
![图片](https://img-blog.csdnimg.cn/20190116124051598.png)
![图片](https://img-blog.csdnimg.cn/20190116124127504.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xqazEyNnd5,size_16,color_FFFFFF,t_70)

![图片](https://img-blog.csdnimg.cn/20190116124142940.png)
我们可以通过[官网地址 ](http://docs.jboss.org/hibernate/validator/5.0/reference/zh-CN/html_single/)查看具体使用教程
