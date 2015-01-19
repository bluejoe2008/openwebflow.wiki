OpenWebFlow的发布形式是一个正常的jar，可以使用到任何java程序中，一般建议先准备2个Spring IoC配置文件：

* [activiti.cfg.core.xml](https://github.com/bluejoe2008/openwebflow/blob/master/openwebflow-core/src/test/java/activiti.cfg.core.xml)，用以配置工作流引擎的基本配置信息；
* [activiti.cfg.mem.xml](https://github.com/bluejoe2008/openwebflow/blob/master/openwebflow-core/src/test/java/activiti.cfg.mem.xml)，用以定义一些用以支持OpenWebFlow工作的manager，注意名字中的mem，它暗示着仅提供了那些manager的基于内存实现的版本，类似的配置文件还可以是activiti.cfg.sql.xml；

使用Spring框架加载配置文件之后，即可获取到ProcessEngine，这是进行各类操作的钥匙。
如下是使用OpenWebFlow的示例代码，可以看出来与Activiti的用法完全一致：

		ApplicationContext ctx = new ClassPathXmlApplicationContext("classpath:activiti.cfg.mem.xml");
		ProcessEngineTool tool = ctx.getBean(ProcessEngineTool.class);
		ProcessEngine processEngine = tool.getProcessEngine();
		// 启动流程实例
		ProcessInstance instance = processEngine.getRuntimeService().startProcessInstanceByKey("test1");
		TaskService taskService = processEngine.getTaskService();
		//会自动跳转到第一个task
		//management可以访问该task
		Assert.assertEquals(1, taskService.createTaskQuery().taskCandidateGroup("management").count());
