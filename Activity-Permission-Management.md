OpenWebFlow剥离了活动（activity）的权限管理，实现了与流程定义的解耦，即用户对活动的访问控制信息单独管理（而不是在流程定义中预先写死），这样有利于动态调整权限。

活动权限管理需要配置，如下代码来自activiti-cfg.xml：

	<!-- 自定义权限管理 -->
	<property name="loadPermissionsOnStartup" value="true" />
	<property name="activityPermissionService">
		<bean class="org.openwebflow.permission.impl.ActivityPermissionServiceImpl">
			<property name="permissionDao">
				<bean class="org.openwebflow.permission.impl.ActivityPermissionDaoImpl" />
			</property>
		</bean>
	</property>

activityPermissionService用以指定活动权限的存取方式（类型为org.openwebflow.permission.ActivityPermissionService），一般来说ActivityPermissionServiceImpl就满足要求了，但需要指定它的permissionDao属性，该属性指定一个实体DAO对象（类型为org.openwebflow.permission.ActivityPermissionDao），执行数据库的读取、写入操作。