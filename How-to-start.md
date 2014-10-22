OpenWebFlow可以使用到任何java程序中，一般建议先准备1-2个Spring IoC配置文件：

* [activiti.cfg.xml](https://github.com/bluejoe2008/openwebflow/wiki/activiti.cfg.xml)，用以配置工作流引擎的基本配置信息；
* [activiti.mvc.xml](https://github.com/bluejoe2008/openwebflow/wiki/activiti.mvc.xml)，如果要用到Web工作流部分，则需要配置该文件，该文件往往作为dispatcher-servlet.xml的一部分（使用import标签引入）；

使用Spring框架加载配置文件之后，即可获取到ProcessEngineTool，这是进行各类操作的钥匙。