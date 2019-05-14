## 查看示例程序说明
最近在学习SpringBoot 2.0 学习的同时将自己的一些学习代码放入到github上，方便自己知识回顾的同时，又可以与大家一起分享我的代码共同学习。每个示例程序都保存在各自的分支中。在克隆项目后通过切换分支查阅每个示例程序的代码（前提是你本地已经安装了git）

SpringBoot2.0 统一异常处理 示例程序对应的分支是： 

[lesson6_unified_anomaly](https://github.com/zhuoqianmingyue/springbootexamples/tree/lesson6_unified_anomaly)  或者在master分支上直接查看 [master lesson6_unified_anomaly](https://github.com/zhuoqianmingyue/springbootexamples/tree/master/lesson6_unified_anomaly)



# 统一异常处理注解介绍
* **@ControllerAdvice**

  声明在类上用于指定该类为控制增强器。如何想声明返回的结果为 restfull风格的数据 需要在声明 **@ExceptionHandler** 注解的方法上同时加 
 上 **@ResponseBody**
* **@RestControllerAdvice**

  声明在类上用于指定该类为控制增强器。并声明返回的结果为 restfull风格的数据，无需在声明**@ExceptionHandler**注解的方法上加 
  **@ResponseBody**
* **@ExceptionHandler**

  声明在方法上用于指定需要统一拦截的异常。例如：@ExceptionHandler(value = Exception.class)
# 定义消息类 消息处理工具类和自定义异常
## 定义消息类
定义restfull 返回json 数据的消息类，其中包含
* code：错误码，0表示没有异常信息。
* message：异常提示信息
* date：无异常返回具体内容。
```java
public class ReturnMessage<T> {
	
	private Integer code;//错误码
	private String message;//提示信息
	private T date;//返回具体内容
	public ReturnMessage(Integer code, String message, T date) {
		super();
		this.code = code;
		this.message = message;
		this.date = date;
	}
	//省略get and set方法
	
}
```
## 消息类处理工具类
主要是用来处理成功 失败消息处理
该工具类主要包含是3个方法 ：
1. 成功处理含实体数据
2. 成功处理 没有实体数据
3. 失败处理 
```java
public class ReturnMessageUtil {
	/**
	 * 无异常 请求成功并有具体内容返回
	 * @param object
	 * @return
	 */
	public static ReturnMessage<Object> sucess(Object object) {
		ReturnMessage<Object> message = new ReturnMessage<Object>(0,"sucess",object);
		return message;
	}
	/**
	 * 无异常 请求成功并无具体内容返回
	 * @return
	 */
	public static ReturnMessage<Object> sucess() {
		ReturnMessage<Object> message = new ReturnMessage<Object>(0,"sucess",null);
		return message;
	}
	/**
	 * 有自定义错误异常信息
	 * @param code
	 * @param msg
	 * @return
	 */
	public static ReturnMessage<Object> error(Integer code,String msg) {
		ReturnMessage<Object> message = new ReturnMessage<Object>(code,msg,null);
		return message;
	}
```
## }

自定义异常
我们通过自定义系统异常来完成校验先关的操作。
具体实现是通过继承RuntimeException 然后在自定义异常类中声明code 来表示不同类型异常。主要是用于异常拦截出获取code 并将code 设置到消息类中。
```java
public class SbException extends RuntimeException{
	
	
	private static final long serialVersionUID = -8201518085425482189L;
 
	public Integer getCode() {
		return code;
	}
	public void setCode(Integer code) {
		this.code = code;
	}
	private Integer code;
	
	public SbException(Integer code,String message) {
		super(message);
		this.code = code;
	}
	
}
```
# 定义统一异常拦截类
我们通过声明@RestControllerAdvice 来声明该类为 restful 风格处理异常信息
在handle方法声明@ExceptionHandler 并在该注解中指定要拦截的异常类。
```java
@RestControllerAdvice
public class ExceptionHandle {
	private final static Logger logger = LoggerFactory.getLogger(ExceptionHandle.class);
	@ExceptionHandler(value = Exception.class)
	//@ResponseBody
	public ReturnMessage<Object> handle(Exception exception) {
		if(exception instanceof SbException) {
			SbException sbexception = (SbException)exception;
			return ReturnMessageUtil.error(sbexception.getCode(), sbexception.getMessage());
		}else {
			logger.error("系统异常 {}",exception);
			return ReturnMessageUtil.error(-1, "未知异常"+exception.getMessage());
		}
	}
}
```

# 统一异常处理测试
分别测试自定义异常和系统异常。
* 我们通过customException测试自定义异常
* 通过unknownException测试未知的系统异常
```java
@RestController
@RequestMapping("/error")
public class DemoException {
	
	@GetMapping(value = "custome")
	public void customException() {
		SbException sbe = new SbException(100, "这个是自定义异常！");
		throw sbe;
	}
	@GetMapping(value = "unknown")
	public void unknownException() {
		int i = 0;
		int b = 1/i;
	}
}
```
测试结果：

![图片](https://github.com/zhuoqianmingyue/springbootexamples/blob/master/lesson6_unified_anomaly/src/main/resources/static/4.png)