# 1. 前端控制器
![MVC 架构图](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/WechatIMG13.jpeg)
根据请求，被前端控制器捕获（DispatcherServelt） 捕获，前端控制器根据 web.xml 文件对配置请求进行解析，
* View
* Model 数据类
* 控制器：调用业务逻辑产生合适的 Model 数据。将数据传给视图层呈现（用户实现？）
# Spring MVC 的基本概念
* DispatcherServelt：实现该接口，并重写 afterCompletion（）、postHandler(ModelAndView model)或preHandler(HttpServletRequest request,HttpServletResponse response,Object handler,Exeception ex) 方法。
* Controller
* Handler：Controller 实际，接口。 
* HandlerAdapter:适配器模式，将不同类型的 Hander 适配成 DispatcherServlet 可以使用的 Handler。
* HandlerInterceptor:实现该接口，并重写 after（）、postHandler()或preHandler() 方法。
* HandlerMapping:帮助 DispatcherServelt 找到合适的 Handler(Controller),工作完成之后返回给 DispatcherServelt 一个 HandlerAdapter，包括某个具体的 Controller 示例，和 Controller 需要被包裹的 HandlerInterceptor。
* HandlerExecutionChain:依次执行 preHandler()、Controller method、postHandler（）、afterCompletion() 方法。
* ModelAndView:
* ViewResoler:告诉 DispatcherServelt 需要用哪个视图进行呈现。
# 配置文件
web.xml 中需配置内容。
* DispatcherServelt
参数： contextConfigLocation:/WEB-INF/ Spring 配置文件位置。
Spring 的上下文层级
![Spring MVC 的上下文层级](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/Spring%20MVC%20%E7%9A%84%E4%B8%8A%E4%B8%8B%E6%96%87%E5%B1%82%E7%BA%A7.png)
* [https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/web.xml](web.xml)
* [applicationContext.xml](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/applicationContext.xml)
* [mvc-dispatcherd-servlet.xml](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/mvc-dispatcher-servlet.xml)
* <context annotation /> 激活注解使用功能。
* Controller 位置。
* 启动基于注解的 HandlerMapping。
* 配置 ViewResoler。

* 可配置多个 DispatcherServelt（对应一个拦截。）
* Spring 上下文处理 Service。
# Controller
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
```
# 绑定
将请求中的字段按照名字匹配的原则填入模型对象
# Json
和 Html 模型数据的不同表现形式。
* xml 文件
* pom
```
@RequestMapping(value="/{courseId}",method=RequestMethod.GET)
	public @ResponseBody Course getCourseInJson(@PathVariable Integer courseId){
		return  courseService.getCoursebyId(courseId);
	}
	
	
	@RequestMapping(value="/jsontype/{courseId}",method=RequestMethod.GET)
	public  ResponseEntity<Course> getCourseInJson2(@PathVariable Integer courseId){
		Course course =   courseService.getCoursebyId(courseId);		
		return new ResponseEntity<Course>(course, HttpStatus.OK);
	}
```

Response RequestBody