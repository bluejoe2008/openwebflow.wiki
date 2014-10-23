如果需要在Web应用中使用到OpenWebFlow，那么就需要配置activiti.mvc.xml。注意这部分配置不一定以一个单独的文件存在，它也可以集成到dispatcher-servlet.xml中。activiti.mvc.xml主要用来：

* 定义org.openwebflow.mvc.DefaultWebFlowController，它负责实现常见的流转控制（如：处理提交的启动流程表单）；
* 注册两个MethodArgumentResolver，这样用户的Controller中才可以正常使用到ContextToolHolder和EventContextHolder参数；

示例配置如下：

	<!-- 支持ContextToolHolder/EventContextHolder参数绑定 -->
	<mvc:annotation-driven>
		<mvc:argument-resolvers>
			<bean class="org.openwebflow.mvc.event.EventHandlerMethodArgumentResolver" />
			<bean class="org.openwebflow.mvc.tool.WebFlowHandlerMethodArgumentResolver" />
		</mvc:argument-resolvers>
	</mvc:annotation-driven>

	<bean class="org.openwebflow.mvc.DefaultWebFlowController">
		<property name="defaultStartProcessFormView" value="/startProcessForm" />
		<property name="defaultStartProcessActionView" value="/doStartProcess" />
		<property name="defaultCompleteTaskFormView" value="/completeTaskForm" />
		<property name="defaultCompleteTaskActionView" value="/doCompleteTask" />
		<property name="defaultClaimTaskActionView" value="redirect:/workflow/listTaskQueue.action" />
		<!-- 指定ActionHandler工厂 -->
		<property name="customProcessActionHandlerFactory">
			<bean
				class="org.openwebflow.mvc.event.handler.AnnotationedEventHandlerFactory" />
		</property>
		<!-- 指定如何过滤request参数作为流程变量 -->
		<property name="formVariablesFilter">
			<bean class="org.openwebflow.mvc.PrefixFormVariablesFilter">
				<property name="prefix" value="var_" />
			</bean>
		</property>
	</bean>

完整的例子参见：https://github.com/bluejoe2008/openwebflow/blob/master/src/test/java/activiti.mvc.xml