本地搭建hbase本地测试环境
运行测试用例
allen.demo.DemoTest

* HBaseDataSource负责保存hbase相关配置:zkconf及hbase客户端配置 hbase-site.properties。一个HBaseDataSource对应一个HBase的集群
  - HBaseConfiguration 存储两个配置文件中的配置
  - htablePoolService 负责数据源链接的管理

* HBaseTableConfig类负责保存simpleHbase的用户相关配置，如表设置，字段映射及各种HQL。每个实例对应一个Hbase表相关配置

* SimpleHbaseClient一个实例封装对hbase一张表的操作，初始化需要调用
```java
tClient.setHbaseDataSource(hbaseDataSource);   //设置数据源
tClient.setHbaseTableConfig(hbaseTableConfig);  //设置表
```


