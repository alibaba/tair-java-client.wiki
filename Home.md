Tair用户指南<br>
本文档介绍了Tair客户端的工作原理，以及Java和c++客户端的使用方法和接口介绍。<br>
工作原理<br>
Tair是一个分布式的key/value存储系统，数据往往存储在多个数据节点上。客户端需要决定数据存储的具体节点，然后才能完成具体的操作。<br>
Tair的客户端通过和configserver交互获取这部分信息。configserver会维护一张表，这张表包含hash值与存储其对应数据的节点的对照关系。客户端在启动时，需要先和configserver通信，获取这张对照表。<br>
在获取到对照表后，客户端便可以开始提供服务。客户端会根据请求的key的hash值，查找对照表中负责该数据的数据节点，然后通过和数据节点通信完成用户的请求。<br>
支持的客户端<br>
Tair当前支持Java http://baike.corp.taobao.com/index.php/GetClient和c++语言的客户端。<br>
java客户端使用指南<br>
java版本兼容性<br>
Tair的java客户端需要JDK 1.5或与其兼容的环境。我们使用Sun公司的JDK 1.5在 Linux和Windows上测试过。<br>
依赖<br>
Tair客户端使用mina（  http://mina.apache.org/ ）通信框架与Tair server通信，所以使用Tair java客户端需要确保运行环境中包含mina的jar包以及其依赖的库，mina请使用1.1.x的版本。<br>
配置java客户端<br>
支持的配置项<br>
配置项名称	类型	是否必选	默认值	说明<br>
configServerList	List<String>	是	无	configserver地址列表，ip:port格式<br>
groupName	String	是	无	group的name，一个configserver服务可以管理多个group，所以需要使用groupName加以区分<br>
charset	String	否	UTF-8	字符集，这个选项在将String对象序列化时使用<br>
compressionThreshold	int	否	8192	压缩阀值，单位为字节。当数据的大小超过这个阀值时，客户端将自动采用zip压缩算法压缩数据，并在接受到数据时自动解压。<br>
maxWaitThread	int	否	100	最大等待线程数，当超过这个数量的线程在等待时，新的请求将直接返回超时<br>
timeout	int	否	2000	请求的超时时间，单位为毫秒<br>
初始化Java客户端<br>
// 创建config server列表<br>
List<String> confServers = new ArrayList<String>();<br>
confServers.add("CONFIG_SERVER_ADDREEE:PORT");<br>
confServers.add("CONFIG_SERVER_ADDREEE_2:PORT"); // 可选<br>
<br>
// 创建客户端实例<br>
DefaultTairManager tairManager = new DefaultTairManager();<br>
tairManager.setConfigServerList(confServers);<br>
<br>
// 设置组名<br>
tairManager.setGroupName("GROUP_NAME");<br>
// 初始化客户端<br>
tairManager.init();<br>
如果你的系统使用spring，那么可以使用类似下面的bean配置：<br>
'
<bean id="tairManager" class="com.taobao.tair.impl.DefaultTairManager" init-method="init"><br>
        <property name="configServerList"><br>
                <list><br>
                        <value>CONFIG_SERVER_ADDREEE:PORT</value><br>
                        <value>CONFIG_SERVER_ADDREEE_2:PORT</value> <!-- 可选 --><br>
                </list><br>
        </property><br>
        <property name="groupName"><br>
                <value>GROUP_NAME</value><br>
        </property><br>
</bean><br>
'
接口介绍<br>
预备知识<br>
由于Tair中的value除了用户的数据外，好包括version等元信息。所以返回的用户数据将和元数据一起封装在DataEntry对象中。<br>
Tair客户端的所有接口都不抛出异常，操作的结果状态使用ResultCode表示。如果接口会返回数据，则返回的数据和ResultCode一起封装在Result中。<br>
Result和ResultCode都包含有isSuccess方法，如果该方法返回true，则表示请求成功（当get的数据不存在时，该方法也返回 true）。<br>
基本接口<br>
get接口<br>
get接口用于获取单个数据，要获取的数据由namespace和key指定。<br>
当数据存在时，返回成功，数据存放在DataEntry对象中；<br>
当数据不存在时，返回成功，ResultCode为ResultCode.DATANOTEXSITS，value为null。<br>
示例：<br>
`
Result<DataEntry> result = tairManager.get(namespace, key);<br>
if (result.isSuccess()) {<br>
    DataEntry entry = result.getValue();<br>
    if(entry != null) {<br>
        // 数据存在<br>
    } else {<br>
        // 数据不存在<br>
    }<br>
} else {<br>
    // 异常处理<br>
}<br>
`
<br>
put接口<br>
put接口有3个签名，分别为：<br>
ResultCode put(int namespace, Serializable key, Serializable value); // version为0，即不关心版本；expireTime为0，即不失效<br>
ResultCode put(int namespace, Serializable key, Serializable value, int version); // expireTime为0，即不失效<br>
ResultCode put(int namespace, Serializable key, Serializable value, int version, int expireTime);<br>
示例：<br>
`
ResultCode rc = tairManager.put(namespace, key, value);<br>
if (rc.isSuccess()) {<br>
    // put成功<br>
} else if (ResultCode.VERERROR.equals(rc) {<br>
    // 版本错误的处理代码<br>
} else {<br>
    // 其他失败的处理代码<br>
}<br>
<br>
// version应该从get返回的DataEntry对象中获取<br>
// 出给使用0强制更新，否则不推荐随意指定版本<br>
rc = tairManager.put(namespace, key, value, version);<br>
<br>
// 使用全参数版本的put<br>
rc = tairManager.put(namespace, key, value, version, expireTime);<br>
`
delete接口<br>
delete接口用于删除有namespac和key指定的value。如果请求删除的key不存在，tair也将返回成功。<br>
示例：<br>
// 使用删除接口<br>
`
ResultCode rc = tairManager.delete(namespace, key);<br>
if (rc.isSuccess()) {<br>
    // 删除成功<br>
} else {<br>
    // 删除失败<br>
}<br>
`
