OpenWebFlow剥离了活动（activity）的权限管理，实现了与流程定义的解耦，即用户对活动的访问控制信息单独管理（而不是在流程定义中预先写死），这样有利于动态调整权限。

活动权限管理策略需要在processEngineConfiguration对象中配置，如下代码来自activiti-cfg.xml：

	<!-- 自定义活动权限管理 -->
	<property name="activityPermissionServiceConfiguration">
		<bean
			class="org.openwebflow.permission.ActivityPermissionServiceConfiguration">
			<property name="loadPermissionsOnStartup" value="true" />
			<property name="activityPermissionService">
				<bean
					class="org.openwebflow.permission.impl.ActivityPermissionServiceImpl">
					<property name="permissionDao">
						<bean class="org.openwebflow.permission.impl.ActivityPermissionDaoImpl">
							<property name="sessionFactory" ref="sessionFactory" />
						</bean>
					</property>
				</bean>
			</property>
		</bean>
	</property>

其中，activityPermissionService用以指定活动权限的存取方式（类型为org.openwebflow.permission.ActivityPermissionService），一般来说ActivityPermissionServiceImpl就满足客户程序的开发要求了，但需要指定它的permissionDao属性，该属性指定一个实体DAO对象（类型为org.openwebflow.permission.ActivityPermissionDao），执行数据库的读取、写入操作。如果你想使用ActivityPermissionServiceImpl默认的表结构，那只需要设置sessionFactory就可以。（没错，该属性值正是Hibernate里面的SessionFactory对象）