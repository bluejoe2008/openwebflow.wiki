activiti.mvc.xml常常被导入到dispatcher-servlet.xml中，它主要用来：

* 主动扫描org.openwebflow.mvc包里面的Controller（如：org.openwebflow.mvc.DefaultWebFlowController）；
* 注册两个MethodArgumentResolver，它们支持ContextToolHolder和EventContextHolder参数的自动匹配；
* 定义一个WebFormConfiguration对象，org.openwebflow.mvc.DefaultWebFlowController会用到它；
* 定义一个AnnotationedEventHandlerFactory对象，它充当EventHandler工厂角色，org.openwebflow.mvc.DefaultWebFlowController会用到它；

示例配置如下：

	<context:component-scan base-package="org.openwebflow.mvc" />

	<!-- 支持自定义的ProcessRequest、TaskRequest参数绑定 -->
	<mvc:annotation-driven>
		<mvc:argument-resolvers>
			<bean class="org.openwebflow.mvc.event.EventHandlerMethodArgumentResolver" />
			<bean class="org.openwebflow.mvc.tool.WebFlowHandlerMethodArgumentResolver" />
		</mvc:argument-resolvers>
	</mvc:annotation-driven>
	
	<!-- Web页面配置 ，org.openwebflow.mvc.DefaultWebFlowController会用到-->
	<bean class="org.openwebflow.mvc.WebFormConfiguration">
		<property name="defaultStartProcessFormView" value="/startProcessForm" />
		<property name="defaultStartProcessActionView" value="/doStartProcess" />
		<property name="defaultCompleteTaskFormView" value="/completeTaskForm" />
		<property name="defaultCompleteTaskActionView" value="/doCompleteTask" />
		<property name="defaultClaimTaskActionView" value="redirect:/workflow/listTaskQueue.action" />
		<property name="formVariablesFilter">
			<bean class="org.openwebflow.mvc.PrefixFormVariablesFilter">
				<property name="prefix" value="var_" />
			</bean>
		</property>
	</bean>

	<!-- EventHandler工厂，org.openwebflow.mvc.DefaultWebFlowController会用到 -->
	<bean
		class="org.openwebflow.mvc.event.handler.AnnotationedEventHandlerFactory" />