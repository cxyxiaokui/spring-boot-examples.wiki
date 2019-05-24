# 1 查看示例程序说明
最近在学习SpringBoot2.0 学习的同时将自己的一些学习代码放入到github上，方便自己知识回顾的同时，又可以与大家一起分享我的代码共同学习。每个示例程序都保存在各自的分支中。在克隆项目后通过切换分支查阅每个示例程序的代码（前提是你本地已经安装了git）

SpringBoot2.0配置定义Filter 示例程序对应的分支是： [lesson10_filter](https://github.com/zhuoqianmingyue/springbootexamples/tree/lesson10_filter/) 或者在master分支上直接查看
[master lesson10_filter](https://github.com/zhuoqianmingyue/springbootexamples/tree/master/lesson10_filter)

# 2 SpringBoot 配置自定义Filter说明
SpringBoot 中没有web.xml， 我们无法按照原来在web.xml中配置 **Filter** 方式使用我们的自定义 **Filter** 。但是我们可以通过 **javaConfig**（@Configuration +@Bean）方式进行配置。  通过 FilterRegistrationBean 将自定义 **Filter** 添加到 SpringBoot 的过滤链中。

# 3 定义统一访问URLFilter
示例程序将通过定义一个拦截所有访问项目的URL的 Filter来进行演示。首先定义一个统一访问URL拦截的Filter
```java
public class UrlFilter implements Filter {
	private Logger log =  LoggerFactory.getLogger(UrlFilter.class);
 
	@Override
	public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
			throws IOException, ServletException {
	HttpServletRequest httpServletRequest = (HttpServletRequest) request;
		String requestURI = httpServletRequest.getRequestURI();
		StringBuffer requestURL = httpServletRequest.getRequestURL();
		log.info("requestURI:" +requestURI+" "+"requestURL:"+requestURL);
		chain.doFilter(httpServletRequest, response);
	}
 
}
```
# 4 通过 javaConfig方式配置SpringBoot过滤链类FilterRegistrationBean 
**FilterRegistrationBean** 中方法介绍：
* **registration.setFilter(Filter  filter)**

设置我们自定义Filter对象,例如：setFilter(new URLFilter())。
* **registration.setUrlPatterns(Collection<String> urlPatterns)**

设置自定义Filter需要拦截的URL的集合。
* **registration.setName(String name)**

设置自定义Filter名称。
* **registration.setOrder(int order)**

设置自定义Filter拦截顺序。

```java
@Configuration
public class FilterConfig {
	@Bean
	public FilterRegistrationBean filterRegistration() {
		FilterRegistrationBean registration = new FilterRegistrationBean();
		registration.setFilter(new UrlFilter());
		List<String> urlList = new ArrayList<String>();
	    urlList.add("/*");
	    registration.setUrlPatterns(urlList);
		registration.setName("UrlFilter");
		registration.setOrder(1);
		return registration;
	}
}
```
# 5 进行测试
启动spirngboot 项目 通过游览器访问我们的服务
      ![图片](https://raw.githubusercontent.com/zhuoqianmingyue/springbootexamples/master/lesson10_filter/src/main/resources/static/1.png)