	<!-- 自定义用户组成员关系 -->
	<property name="customMembershipManager" ref="myUserManager" />

以上代码出现在activiti.cfg.xml中processEngineConfiguration的属性定义部分，它用以指定用户——群组成员关系的管理，myUserManager的定义如下：

 	<!-- 自定义的用户管理 -->
	<bean id="myUserManager" class="demo.identity.MyUserManager" />

它是一个实现了org.openwebflow.identity.CustomMembershipManager接口的对象。

默认情况下，Activiti会使用ACT_ID_XXX等数据库表来存取用户、群组、成员关系信息，但这显然不适合业务系统的个性化开发。在OpenWebFlow里面，可以通过CustomMembershipManager来定义用户群组关系管理策略。以下是MyUserManager的代码，仅供参考：

	public class MyUserManager implements CustomMembershipManager
	{
		private Map<String, Group> _groups = new HashMap<String, Group>();
	
		private Map<String, List<Group>> _userGroupMembership = new HashMap<String, List<Group>>();
	
		public void createGroup(String groupId, String groupName)
		{
			GroupEntity group = new GroupEntity(groupId);
			group.setName(groupName);
			_groups.put(groupId, group);
		}
	
		public void createMembership(String userId, String groupId)
		{
			List<Group> groups = _userGroupMembership.get(userId);
			if (groups == null)
			{
				groups = new ArrayList<Group>();
				_userGroupMembership.put(userId, groups);
			}
	
			groups.add(_groups.get(groupId));
		}
	
		@Override
		public List<Group> findGroupsByUser(String userId)
		{
			List<Group> groups = _userGroupMembership.get(userId);
			if (groups == null)
			{
				return new ArrayList<Group>();
			}
	
			return groups;
		}
	
		public Collection<Group> getGroups()
		{
			return _groups.values();
		}
	}