# 1. Spring MVC 的基本概念
![MVC 架构图](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/WechatIMG13.jpeg)
* DispatcherServelt(前端控制器):捕获 Http 请求，根据 servlet.xml 中配置调用 HandlerMapping 根据请求 URL 寻找合适的 Handler。
* Controller(Handler)：调用业务逻辑产生合适的 Model 数据，将数据传给视图层呈现或调用其他的 Controller 。 
* HandlerAdapter:适配器模式，将不同类型的 Hander 适配成 DispatcherServlet 可以使用的 Handler。
* HandlerInterceptor:实现该接口，并重写 afterCompletion（）、postHandler(ModelAndView model)或preHandler(HttpServletRequest request,HttpServletResponse response,Object handler,Exeception ex) 方法,并使用 Configuration 注解注册拦截器。
* HandlerMapping:帮助 DispatcherServelt 找到合适的 Handler(Controller),工作完成之后返回给 DispatcherServelt 一个 HandlerAdapter，包括某个具体的 Controller 示例，和 Controller 需要被包裹的 HandlerInterceptor。
* HandlerExecutionChain:依次执行 preHandler()、Controller method、postHandler（）、afterCompletion() 方法。
* ModelAndView: Controller 返回值类型为 ModelAndView 或 String(View 的路径)。
* ViewResoler(视图解析器):告诉 DispatcherServelt 需要用哪个视图进行呈现。
# 2. Spring 的上下文层级
![Spring MVC 的上下文层级](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/Spring%20MVC%20%E7%9A%84%E4%B8%8A%E4%B8%8B%E6%96%87%E5%B1%82%E7%BA%A7.png)
## 2.1 web.xml 中需配置内容
* 上下文
* 多个 DispatcherServelt
* [web.xml](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/web.xml)
## 2.2 应用上下文配置文件
* Spring 上下文处理 Service、Dao。
* [applicationContext.xml](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/applicationContext.xml)
## 2.3 DispatcherServelt 配置文件
* 配置 Controller
* 配置 ViewResoler
* [mvc-dispatcherd-servlet.xml](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/mvc-dispatcher-servlet.xml)
# 3. Controller
```
        //本方法将处理 /courses/view?courseId=123 形式的URL
        @RequestMapping("/view2/{courseId}")
	public String viewCourse2(@PathVariable("courseId") Integer courseId,
			Map<String, Object> model) {
		
		log.debug("In viewCourse2, courseId = {}", courseId);
		Course course = courseService.getCoursebyId(courseId);
		model.put("course",course);
		return "course_overview";
	}

        //本方法将处理 /courses/view2/123 形式的URL
	@RequestMapping("/view2/{courseId}")
	public String viewCourse2(@PathVariable("courseId") Integer courseId,
			Map<String, Object> model) {
		
		log.debug("In viewCourse2, courseId = {}", courseId);
		Course course = courseService.getCoursebyId(courseId);
		model.put("course",course);
		return "course_overview";
	}

	//本方法将处理 /courses/view3?courseId=123 形式的URL
	@RequestMapping("/view3")
	public String viewCourse3(HttpServletRequest request) {
		
		Integer courseId = Integer.valueOf(request.getParameter("courseId"));		
		Course course = courseService.getCoursebyId(courseId);
		request.setAttribute("course",course);
		
		return "course_overview";
	}

        @RequestMapping(value="/{courseId}",method=RequestMethod.GET)
	public @ResponseBody Course getCourseInJson(@PathVariable Integer courseId){
		return  courseService.getCoursebyId(courseId);
	}
	
	
	@RequestMapping(value="/jsontype/{courseId}",method=RequestMethod.GET)
	public  ResponseEntity<Course> getCourseInJson2(@PathVariable Integer courseId){
		Course course =   courseService.getCoursebyId(courseId);		
		return new ResponseEntity<Course>(course, HttpStatus.OK);

```
## 4. 注解
|注解|功能|
|------|------|
|ResponseBody|将返回值封装成 Json。|
|RequestBody|将请求体中的JSON字符串绑定到同名的入参或入参的成员变量上。|
# 5. 集成持久化层框架
## 5.1 JPA
* 添加依赖。
* 添加 db.properties 文件。
* 使用 applicationContext.xml 加载数据源配置。
* 配置 JPA 的 EntityManagerFactory。
* 配置 JPA 的注解和基于注解的事务操作。
* 加入 SpringData。
* 添加实体类。
* 继承 JpaRepository 接口。 
## 5.2 Hibernate
* 添加依赖。
* 添加 db.properties 文件。
* 使用 applicationContext.xml 加载数据源配置。
* 配置 session 工厂。
* 配置 事务管理器。
* 加入 SpringData。
* 添加实体类。
* 创建 Repository 接口。 
# 参考资料
* [Spring mvc Controller间跳转/重定向/传参](https://blog.csdn.net/weiyangdong/article/details/79088368)
* [在SpringMVC中使用HandlerInterceptor来实现拦截器功能](https://www.cnblogs.com/gudi/p/7889270.html)
* [Spring、SpringMVC、SpringData + JPA 整合详解](https://www.cnblogs.com/crawl/p/7759874.html)