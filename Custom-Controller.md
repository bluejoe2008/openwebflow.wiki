开发用户可以像往常一样定义Controller，但可能需要在代码中启动一个流程、或者完成一个任务，这时候需要用到ContextToolHolder：

	public interface ContextToolHolder
	{
		ActivityTool getActivityTool();
	
		ProcessDefinitionTool getProcessDefinitionTool();
	
		ProcessEngineTool getProcessEngineTool();
	
		ProcessInstanceTool getProcessInstanceTool();
	
		TaskTool getTaskTool();
	}
	
ContextToolHolder就是一堆tool的factory，想用它也很简单，在自己的Controller方法中加上一个@WebFlowParam标注就可以使用ContextToolHolder对象了：

	@RequestMapping("/doCompleteAdjustTask.action")
	public String doCompleteAdjustTask(@WebFlowParam
	ContextToolHolder holder, @RequestParam
	Map<String, Object> formValues, ModelMap model, HttpServletRequest request, HttpServletResponse response)
			throws Exception
	{
		...
	}
	
WebFlowParam具有一些字段，可以指定request参数中对应的参数名：

	public @interface WebFlowParam
	{
		String keyActivityId() default "activityId";
	
		String keyProcessDefinitionId() default "processDefId";
	
		String keyProcessInstanceId() default "processId";
	
		String keyTaskId() default "taskId";
	}
	
记住，你可以不用ContextToolHolder对象，因为前面已经说过了，你直接用ProcessEngineTool对象也是可以的，如：

	@Autowired
	private ProcessEngineTool _processEngineTool;

	@RequestMapping("/doCompleteAdjustTask.action")
	public String doCompleteAdjustTask(ModelMap model, HttpServletRequest request, HttpServletResponse response)
			throws Exception
	{
		...
		_processEngineTool.createTaskTool("myTaskId");
	}

完整代码详见：https://github.com/bluejoe2008/openwebflow/blob/master/src/test/java/demo/mvc/MyExtController.java