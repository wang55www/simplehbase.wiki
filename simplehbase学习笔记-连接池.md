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
Hbase原生的连接池为了也实现此接口这里增加了一个HTablePoolAdaptor适配器类。
那么两种连接池有什么区别呢？这里分析了一下SimpleHbaseHTablePool的源码，发现里面很多代码和hbase原生的连接池代码相同，都维护了一个PoolMap<String,HTableInterface>作为连接池的管理容器。其两者主要的区别是SimpleHbaseHTablePool有定时提交的功能，另外一个区别是SimpleHbaseHTablePool的poolType只支持PoolType.Reusable类型而Hbase原生支持所有的poolType
```java
class：org.apache.hadoop.hbase.util.PoolMap.PoolType
protected Pool<V> createPool() {
    switch (poolType) {
    case Reusable:   //SimpleHbase只支持这中类型的连接池的创建
      return new ReusablePool<V>(poolMaxSize);   
    case RoundRobin:
      return new RoundRobinPool<V>(poolMaxSize);
    case ThreadLocal:
      return new ThreadLocalPool<V>();
    }
    return null;
  }
}
```
接下来我们在分析一下两种连接池共同的部分
`private PoolMap<String, HTableInterface> tables;`Key代表表名　而value是这个表对应的链接集合
PoolMap相当于是一个key对应多个value的Map结构

每次调用方调用getTable的时候，首先根据参数tableName来从链接的集合里获取一个链接如果tables里没有对应的key则会创建一个key和链接返回给调用方
```java

    @Override
    public HTableInterface getTable(String tableName) {
        if (closed) {
            throw new SimpleHBaseException("pool is closed.");
        }

        // call the old getTable implementation renamed to findOrCreateTable
        HTableInterface table = findOrCreateTable(tableName);
        // return a proxy table so when user closes the proxy, the actual table
        // will be returned to the pool
        try {
            return new PooledHTable(table);　　//这里将返回的table进行了封装
        } catch (IOException ioe) {
            throw new RuntimeException(ioe);
        }
    }

    private HTableInterface findOrCreateTable(String tableName) {
        HTableInterface table = tables.get(tableName);
        if (table == null) {
            table = createHTable(tableName);
        }
        return table;
    }

    private HTableInterface createHTable(String tableName) {
        return this.tableFactory.createHTableInterface(config,
                Bytes.toBytes(tableName));
    }

```
返回给调用方对象类型是：new PooledHTable(table)　这个类是对HTable进行了封装，其中重写了close方法，调用后将了解返回给连接池而不是直接释放的
```java
class:com.alipay.simplehbase.hbase.SimpleHbaseHTablePool.PooledHTable
        /**
         * Returns the actual table back to the pool
         * 
         * @throws IOException
         */
        public void close() throws IOException {
            returnTable(table);
        }

class:com.alipay.simplehbase.hbase.SimpleHbaseHTablePool
    /**
     * Puts the specified HTable back into the pool.
     * <p>
     * 
     * If the pool already contains <i>maxSize</i> references to the table, then
     * the table instance gets closed after flushing buffered edits.
     * 
     * @param table table
     */
    private void returnTable(HTableInterface table) throws IOException {
        // this is the old putTable method renamed and made private
        String tableName = Bytes.toString(table.getTableName());

        if (closed) {
            this.tables.remove(tableName, table);
            this.tableFactory.releaseHTableInterface(table);
            return;
        }

        if (tables.size(tableName) >= maxSize) {
            // release table instance since we're not reusing it
            this.tables.remove(tableName, table);
            this.tableFactory.releaseHTableInterface(table);
            return;
        }
        tables.put(tableName, table);
    }
```