ProcessEngineTool是通往Activiti工作流引擎的最佳通道，它提供的方法很多：

	public interface ProcessEngineTool extends ProcessEngineQueryTool, ToolFactory
	{
		ProcessEngine getProcessEngine();
	}
	
	public interface ToolFactory
	{
	
		ActivityTool createActivityTool(String processDefId, String activityId);
	
		ProcessDefinitionTool createProcessDefinitionTool(String processDefId);
	
		ProcessInstanceTool createProcessInstanceTool(String processInstanceId);
	
		TaskTool createTaskTool(String taskId);
	
	}
	
	public interface ProcessEngineQueryTool
	{
		long getActiveProcessesCount();
	
		long getActiveProcessesCount(String userId);
	
		Map<String, Object> getActiveProcessVariables(String processId);
	
		long getAssignedTasksCount(String userId);
	
		long getHistoricProcessesCount();
	
		long getHistoricProcessesCount(String userId);
	
		Map<String, Object> getHistoricProcessVariables(String processId);
	
		public List<ProcessDefinition> getProcessDefs();
	
		long getProcessDefsCount();
	
		long getTaskQueueCount(String userId);
	
		List<HistoricProcessInstance> listActiveProcessInstances();
	
		List<HistoricProcessInstance> listActiveProcessInstances(String userId);
	
		List<Task> listAssignedTasks(String userId);
	
		List<HistoricActivityInstance> listHistoricActivities(String processId);
	
		List<HistoricProcessInstance> listHistoricProcesseInstances();
	
		List<HistoricProcessInstance> listHistoricProcesseInstances(String userId);
	
		List<Task> listTaskQueue(String userId);
	}
	
很显然，它是个门面，后面也许还会增加更多的方法。

在Spring应用中，在任何待扫描的类中增加一句：

	@Autowired
	private ProcessEngineTool _processEngineTool;

就可以实现对ProcessEngineTool对象的引用。

当然在EventContext和ContextToolHolder里面，都可以很便捷的获取到ProcessEngineTool对象。