activiti.cfg.xml的配置与Activiti要求的那个配置文件有点相似，但可以多一些内容，如下是个例子：


	<!-- 自定义的活动权限表管理 -->
	<bean id="myActivityPermissionManager"
		class="org.openwebflow.permission.impl.InMemoryActivityPermissionManager" />

	<bean id="transactionManager"
		class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
		<property name="dataSource" ref="dataSource"></property>
	</bean>
	<tx:annotation-driven transaction-manager="transactionManager" />

	<!-- 配置对象 -->
	<bean id="processEngineConfiguration" class="org.openwebflow.ProcessEngineConfigurationEx">
		<property name="dataSource" ref="dataSource" />
		<property name="transactionManager" ref="transactionManager" />
		<property name="databaseSchemaUpdate" value="true" />
		<property name="jobExecutorActivate" value="false" />
		
		<!-- 自动部署 -->
		<property name="deploymentResources" value="classpath:/models/*.bpmn" />
		<property name="deploymentMode" value="single-resource" />
		
		<!-- 自定义成员关系管理 -->
		<property name="customMembershipManager" ref="myMembershipManager" />
		<!-- 自定义活动权限管理 -->
		<property name="activityPermissionManager" ref="myActivityPermissionManager" />
		<property name="loadPermissionsOnStartup" value="true" />
	</bean>

	<!-- processEngine -->
	<bean id="processEngine" class="org.activiti.spring.ProcessEngineFactoryBean">
		<property name="processEngineConfiguration" ref="processEngineConfiguration" />
	</bean>

	<!-- processEngineTool -->
	<bean id="processEngineTool" class="org.openwebflow.tool.impl.ProcessEngineToolImpl">
		<property name="processEngine" ref="processEngine" />
	</bean>

其中：
* processEngineConfiguration：增强型的工作流引擎配置对象，可以设置[自定义用户群组成员关系管理策略](Custom-User-Group-Membership-Manager)、[自定义活动权限管理策略](Activity-Permission-Management)等；
* processEngine：工作流引擎对象；
* processEngineTool：工作流引擎的工具对象，ProcessEngineTool是通往Activiti工作流引擎的最佳通道；

完整的例子可以参考：https://github.com/bluejoe2008/openwebflow/blob/master/src/test/java/activiti.cfg.xml