# 查看示例程序说明
最近在学习SpringBoot2.0 学习的同时将自己的一些学习代码放入到github上，方便自己知识回顾的同时，又可以与大家一起分享我的代码共同学习。每个示例程序都保存在各自的分支中。在克隆项目后通过切换分支查阅每个示例程序的代码（前提是你本地已经安装了git）

SpringBoot2.0整合丝袜哥(swagger) 示例程序对应的分支是： [lesson8_swagger](https://github.com/zhuoqianmingyue/springbootexamples/tree/lesson8_swagger/) 或者在master分支上直接查看
[master lesson8_swagger](https://github.com/zhuoqianmingyue/springbootexamples/tree/master/lesson8_swagger)

# 使用Swagger的介绍以及使用好处

作为一个后端开发者，当你开发完API接口后为写文档而烦恼吗？当app开发人员或前端开发人员看不懂的你写的接口文档，你还得去给他们讲一遍怎么使用而烦恼吗？使用我介绍的swagger 这些烦恼统统的消失。swagger 一个集预览和测试于一身的在线可视化 RESTful 风格的 Web 服务框架。
# SpringBoot使用 Swagger的操作步骤
第一个步先引入swagger starter依赖到 pom 文件中。我们这里采用2.7.0 版本
```html
<dependency>
	<groupId>io.springfox</groupId>
	<artifactId>springfox-swagger2</artifactId>
	<version>2.7.0</version>
</dependency>
<dependency>
	<groupId>io.springfox</groupId>
	<artifactId>springfox-swagger-ui</artifactId>
	<version>2.7.0</version>
</dependency>
```
编写 restfull api 服务：一个用户的增删改查。
```java
public class User {
 
	    private String name;
	    private Integer age;
        //......省略get and set方法
}
```
定义用户 restfull api 服务controller
```java
@RestController()
@RequestMapping("/user")
public class UserController {
//......
}
```
在restfull api 服务controller 添加 根据id查询用户的 api
```java

    /**
     * 根据用户id 查询用户
     * @return
     */
    @GetMapping("/{id}")
    public User get(@PathVariable(name = "id") Long id){
        User user = new User();
        user.setName("lijunkui");
        user.setAge(18);
        log.info("springboot查询用户成功："+"id:{}",id);
        return user;
    }
```
定义添加用户 api方法
```java
/**
     * 添加用户
     */
    @PostMapping()
    public void add(User user){
        log.info("springboot添加用户成功："+"name:{},age:{}",user.getName(),user.getAge());
    }
```
    

定义 全量更新 api方法
```java
 /**
     * 全部更新
     * @param user
     */
    @PutMapping()
    public void updatePut(User user){
        log.info("springboot Put 修改用户成功："+"name:{},age:{}",user.getName(),user.getAge());
     }
```
   

定义 局部更新api 方法
```java
 /**
     * 局部更新
     */
    public void updatePatch(@PathVariable("name") String name){
        log.info("springboot Patch 修改用户成功："+"name:{}",name);
    }
```
    

定义 删除用户api方法
```java
  /**
     * 删除用户
     */
    @DeleteMapping("/{id}")
    public void delete(@PathVariable("id") Long id){
        User user = new User();
        user.setName("lijunkui");
        user.setAge(18);
        log.info("springboot 删除用户成功："+"id:{}",id);
    }
```

定义根据requestBody 更新用户api 方法
```java
 /**
     * 根据requestBody 更新用户信息
     * @param user
     * @return
     */
    @PostMapping("/updateUserByRequestBody")
    public void updateUserByRequestBody(@RequestBody User user){
        log.info("updateUserByRequestBody 修改用户成功："+"name:{},age:{}",user.getName(),user.getAge());
```
    }


编写 Swagger 的Config配置类
```java

//让Spring来加载该类配置
@Configuration
//是否禁用swagger 的配置
@ConditionalOnProperty(prefix = "swagger",value = {"enable"},havingValue = "true")
//启用Swagger2
@EnableSwagger2
public class SwaggerConfig {
    @Bean
    public Docket alipayApi() {
        return new Docket(DocumentationType.SWAGGER_2)
                .groupName("简单用户管理API接口文档")
                .apiInfo(apiInfo())
                .select()
                .apis(RequestHandlerSelectors.basePackage("com.ljk.springBootLearn.users"))
                .paths(PathSelectors.any()).build();
    }
    private ApiInfo apiInfo() {
        return new ApiInfoBuilder()
                .title("SprignBoot学习专栏")
                .description("集成swagger")
                .termsOfServiceUrl("https://blog.csdn.net/ljk126wy")
                //创建人
                .contact(new Contact("桌前明月", "http://www.baidu.com", ""))
                //版本
                .version("1.0")
                //API 描述
                .description("简单介绍如有问题还望指正")//
                .build();
    }
}
```

我们来简单介绍一下Swagger的配置类信息
每一个api 对应一个Docket 配置 ，如果有多个api 就应该配置多个Docket 的Bean

**groupName** ：接口分组的名称
```java
.groupName("简单用户管理API接口文档")
```

对应下图中红色框中的信息

![图片](https://raw.githubusercontent.com/zhuoqianmingyue/springbootexamples/master/lesson8_swagger/src/main/resources/static/1.png)


**apiInfo:** 配置文档api的一些公共的描述信息。

![图片](https://raw.githubusercontent.com/zhuoqianmingyue/springbootexamples/master/lesson8_swagger/src/main/resources/static/2.png)
![图片](https://raw.githubusercontent.com/zhuoqianmingyue/springbootexamples/master/lesson8_swagger/src/main/resources/static/3.png)


**apis** ：扫描配置路径下的api文档 basePackage 就是我们的包路径
RequestHandlerSelectors.basePackage(String  basePackage)

**paths**：配置需要显示api的路径
我们通过PathSelectors类的4个方法来进行判断
  1. **PathSelectors.any():** 所有的api都显示
  2. **PathSelectors.none():** 所有的路径都不显示
  3. **PathSelectors.regex(String pathRegex):** 按照String的matches方法进行匹配。例如：PathSelectors.regex("/user/*")
  4. **PathSelectors.ant(String antPattern):** 按照Spring的AntPathMatcher提供的match方法进行匹配 例如：PathSelectors.ant("/user/**")

>AntPathMatcher.match(String pattern, String path) 可以做URLs匹配，规则如下
>
>？匹配一个字符
>
>*匹配0个或多个字符
>
>** 匹配0个或多个目录


application.yml 配置内容
```
server:
  port: 8080 #游览器访问项目端口号
  servlet:
    context-path: /springootLearn #游览器访问项目的名称
swagger:
  enable: true
```

![图片](https://raw.githubusercontent.com/zhuoqianmingyue/springbootexamples/master/lesson8_swagger/src/main/resources/static/4.png)


我们可以在如下图中的name 和age输入框输入内容并进行测试 用户添加api  我们这里就不一个个进行测试啦。

![图片](https://raw.githubusercontent.com/zhuoqianmingyue/springbootexamples/master/lesson8_swagger/src/main/resources/static/5.png)

# Swagger 注解配置

1. **@Api ：** 说明接口类的作用。

2. **@ApiOperation：**  用在方法上 说明方法的作用。

  3.**@ApiImplicitParam：**  方法中参数的说明。

  4.**@ApiImplicitParams():** 配置多个 **ApiImplicitParam**

  5.**@ApiModel:** 描述返回实体类信息。

  6.**@ApiModelProperty:** 描述返回实体类属性的信息。

  7.**@ApiResponse：**  错误相应信息描述。

  8.**@ApiResponses:**  描述多个错误信息。

  9.**@ApiParam：** 用于声明通过request接受的参数。

  10.**@ApiIgnore():** 忽略的字段不显示在api文档中。

## Swagger 注解配置使用介绍
**@Api ：** 说明接口类的作用。
```java
@Api(tags ="用户管理")
@RestController()
@RequestMapping("/user")
public class UserController {
}
```

![图片](https://raw.githubusercontent.com/zhuoqianmingyue/springbootexamples/master/lesson8_swagger/src/main/resources/static/6.png)

**@ApiOperation：** 用在方法上 说明方法的作用。
```java
    @ApiOperation(value="根据id获取用户信息")
    @GetMapping("/{id}")
    public User get(@PathVariable(name = "id") Long id){
      //省略逻辑代码
    }
```
    

![图片](https://raw.githubusercontent.com/zhuoqianmingyue/springbootexamples/master/lesson8_swagger/src/main/resources/static/7.png)

**@ApiImplicitParam：** 方法中参数的说明
```java
 /**
     * 根据用户id 查询用户
     * @return
     */
    @ApiImplicitParam(paramType= "path", name = "id", value = "用户id", required = true, dataType = "Long")
    @GetMapping("/{id}")
    public User get(@PathVariable(name = "id") Long id){
       //省略逻辑代码
```
    }

![图片](https://raw.githubusercontent.com/zhuoqianmingyue/springbootexamples/master/lesson8_swagger/src/main/resources/static/8.png)

```java
**@ApiImplicitParams():** 配置多个 **ApiImplicitParam**
    @ApiImplicitParams({

@ApiImplicitParam(name="name",value="用户名",dataType="string", required = true, paramType = "form",example="ljk"),
@ApiImplicitParam(name="age",value="用户年龄",dataType="int", paramType = "form")})

    @PostMapping()

    public void add(User user){
      //省略逻辑代码
    }
```

![图片](https://raw.githubusercontent.com/zhuoqianmingyue/springbootexamples/master/lesson8_swagger/src/main/resources/static/9.png)

**@ApiModel:** 描述返回实体类信息
```java
@ApiModel(value="user对象",description="用户对象user")
public class User {
}
```

**@ApiModelProperty:** 描述返回实体类属性的信息
```java
public class User {
	@ApiModelProperty(value="用户名",name="name",example="xingguo")
    private String name;
	@ApiModelProperty(value="年龄1",name="age",required=true)
    private Integer age;
}
```

![图片](https://raw.githubusercontent.com/zhuoqianmingyue/springbootexamples/master/lesson8_swagger/src/main/resources/static/10.png)

**@ApiResponse：**  错误相应信息描述
**@ApiResponses:**  描述多个错误信息
```java

    @GetMapping("/{id}")
    @ApiResponses({ @ApiResponse(code = 400, message = "请求无效 (Bad request)") })
    public User get(@PathVariable(name = "id") Long id){
     //省略逻辑代码
    }
```
    

![图片](https://raw.githubusercontent.com/zhuoqianmingyue/springbootexamples/master/lesson8_swagger/src/main/resources/static/11.png)

**@ApiParam：** 用于声明通过request接受的参数。
**@ApiIgnore():** 忽略的字段不显示在api文档中。
```java
public void logon(
@ApiParam(name="loginName",value="登录名称",required=true)
@RequestParam String loginName,
@ApiParam(name="password",value="密码",required=true)
@RequestParam String password, 
@ApiIgnore()Model model,HttpServletRequest request){
}
```



参考文献：[https://yq.aliyun.com/articles/181435](https://yq.aliyun.com/articles/181435)
