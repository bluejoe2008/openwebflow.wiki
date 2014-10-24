OpenWebFlow提供了一系列的工具类，包括：

* ActivityTool：活动的工具类；
* ProcessDefinitionTool：流程定义的工具类；
* ProcessEngineTool：流程引擎的工具类，详见[ProcessEngineTool工具类的使用](ProcessEngineTool) ；
* ProcessInstanceTool：流程的工具类；
* TaskTool：任务的工具类；

获取到Tools有两种途径：
* 通过ContextToolHolder对象；
* 通过ProcessEngineTool对象，详见[ProcessEngineTool工具类的使用](ProcessEngineTool) ；

其中，ContextToolHolder就是一堆tool的factory：

	public interface ContextToolHolder
	{
		ActivityTool getActivityTool();
	
		ProcessDefinitionTool getProcessDefinitionTool();
	
		ProcessEngineTool getProcessEngineTool();
	
		ProcessInstanceTool getProcessInstanceTool();
	
		TaskTool getTaskTool();
	}
	
可以在用户Controller中方便的获取到ContextToolHolder对象，详见[客户代码中的Controller怎么写？](Custom-Controller)。
