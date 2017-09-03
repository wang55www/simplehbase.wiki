Simplehbase的连接池初始化在
com.alipay.simplehbase.config.HBaseDataSource类中的initHtablePool方法
```java
private void initHtablePool() {
        //user can provide the htablePoolService.
        if (htablePoolService != null) {
            return;
        }

        try {
            switch (poolType) {

                case HTablePool:
                    htablePoolService = new HTablePoolAdaptor(new HTablePool(
                            hbaseConfiguration, poolMaxSize, tableFactory));
                    break;

                case SimpleHbaseHTablePool:
                    htablePoolService = new SimpleHbaseHTablePool(
                            hbaseConfiguration, poolMaxSize, tableFactory,
                            flushInterval);
                    break;

                default:
                    throw new SimpleHBaseException("can not init pool.");
            }
        } catch (Exception e) {
            log.error("initHtablePool error.", e);
            throw new SimpleHBaseException("initHtablePool error.", e);
        }
    }
```
通过代码可以看出来，simpleHbase支持两种类型的连接池，一种是Hbase原生的连接池，另外是simplehbase自带开发的连接池
连接池都实现了com.alipay.simplehbase.hbase.HTablePoolService接口。
```java
public interface HTablePoolService {

    /**
     * Get a reference to the specified table from the pool.
     * 
     * @param tableName table name
     * @return a reference to the specified table
     */
    public HTableInterface getTable(String tableName);

    /**
     * Get a reference to the specified table from the pool.
     * 
     * @param tableName table name
     * @return a reference to the specified table
     */
    public HTableInterface getTable(byte[] tableName);

    /**
     * Closes all the HTable instances , belonging to all tables in the table
     * pool.
     * <p/>
     * Note: this is a 'shutdown' of all the table pools.
     */
    public void close();
}
```
Hbase原生的连接池为了也实现此接口这里增加了一个HTablePoolAdaptor适配器类


