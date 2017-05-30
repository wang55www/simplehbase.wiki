* 本地搭建hbase本地测试环境
* 运行测试用例
allen.demo.DemoTest


SimpleHbaseClient初始化需要调用
```java
tClient.setHbaseDataSource(hbaseDataSource);
tClient.setHbaseTableConfig(hbaseTableConfig);
```

HBaseDataSource负责保存hbase相关配置:zkconf及hbase客户端配置 hbase-site.properties
- HBaseConfiguration 存储两个配置文件中的配置



HBaseTableConfig类负责保存simpleHbase的用户相关配置，如表设置，字段映射及各种HQL
