# 建立

使用Git克隆下源码。

```
git clone https://github.com/tusdasa/evaluation.git
```

# 编译

本项目在windoes 10(64位)下开发，在windows 10上测试正常，在docker(19.03.5)下运行也正常。

| 工具链 | 版本      |
| ------ | --------- |
| Maven  | 3.6.3     |
| JDK    | 1.8.0.241 |

配置`BUILD_DIR`环境变量
```
> set BUILD_DIR=E:\Project\evaluation\build
> package.bat #打包
> release.bat #拷贝到BUILD_DIR的目录
```	
可在BUILD_DIR环境变量所在的目录得到当前日期的文件夹，包含了所有的jar包

# 运行

> 运行环境

| 软件名                                                       |          版本          |
| :----------------------------------------------------------- | :--------------------: |
| [MongoDB](https://fastdl.mongodb.org/win32/mongodb-win32-x86_64-2012plus-4.2.6-signed.msi) |          4.2           |
| [MySQL](https://mirrors.huaweicloud.com/mysql/Downloads/MySQLInstaller/mysql-installer-community-5.7.30.0.msi) |          5.7           |
| [Redis](https://github.com/microsoftarchive/redis/releases/download/win-3.2.100/Redis-x64-3.2.100.msi) |          3.2           |
| [Elasticsearch](https://mirrors.huaweicloud.com/elasticsearch/6.8.6/elasticsearch-6.8.6.zip) |         6.8.6          |
| [RabbitMQ](https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.8.3/rabbitmq-server-3.8.3.exe) | 3.8.3(Erlang otp 22.3) |
| [MyCat](http://dl.mycat.org.cn/1.6.7.5/2020-4-10/Mycat-server-1.6.7.5-release-20200410174409-win.tar.gz) |        1.6.7.5         |
| [Openresty](https://openresty.org/download/openresty-1.15.8.3-win64.zip) |        1.15.8.3        |
| [Consul](https://www.consul.io/)                             |         1.8.0          |
| [CoreDNS](https://coredns.io/)                               |         1.7.0          |

# 配置

> 配置相关服务依赖

## MongoDB

创建`right`数据库、创建`right`集合。导入以下

```json
{"_id":{"$numberInt":"1"},"_class":"net.tusdasa.evaluation.entity.Right","firstKpiId":[{"$numberInt":"5"}],"secondKpiId":[{"$numberInt":"28"},{"$numberInt":"29"},{"$numberInt":"30"},{"$numberInt":"31"},{"$numberInt":"32"},{"$numberInt":"33"},{"$numberInt":"34"}],"thirdKpiId":[{"$numberInt":"1"},{"$numberInt":"2"},{"$numberInt":"3"},{"$numberInt":"4"},{"$numberInt":"5"},{"$numberInt":"6"},{"$numberInt":"7"},{"$numberInt":"8"},{"$numberInt":"9"},{"$numberInt":"10"},{"$numberInt":"11"},{"$numberInt":"12"},{"$numberInt":"13"},{"$numberInt":"14"},{"$numberInt":"15"},{"$numberInt":"16"},{"$numberInt":"17"},{"$numberInt":"18"},{"$numberInt":"19"},{"$numberInt":"20"}]}
{"_id":{"$numberInt":"3"},"_class":"net.tusdasa.evaluation.entity.Right","firstKpiId":[{"$numberInt":"4"}],"secondKpiId":[{"$numberInt":"25"},{"$numberInt":"26"},{"$numberInt":"27"},{"$numberInt":"35"},{"$numberInt":"36"},{"$numberInt":"38"}],"thirdKpiId":[{"$numberInt":"21"},{"$numberInt":"22"},{"$numberInt":"23"},{"$numberInt":"24"},{"$numberInt":"25"},{"$numberInt":"26"},{"$numberInt":"27"},{"$numberInt":"28"},{"$numberInt":"29"},{"$numberInt":"30"},{"$numberInt":"31"},{"$numberInt":"33"},{"$numberInt":"34"}]}
```
可使用MongoDB Compass图形工具导入

![创建数据库和集合](https://raw.githubusercontent.com/wiki/tusdasa/evaluation/images/000005.png)

将上面的json保持在一个名为`right.json`的文件中

![导入数据](https://raw.githubusercontent.com/wiki/tusdasa/evaluation/images/000006.png)
![导入结果](https://raw.githubusercontent.com/wiki/tusdasa/evaluation/images/000007.png)



## MySQL

创建`evaluation`数据库，导入`evaluation.sql`



## Redis

在`db0`中创建key为`cluster`值为字符串，填入以下数据

```json
{"host":[{"host":"127.0.0.1","port":"8081"}]}
```



## Elasticsearch

解压运行



## RabbitMQ

在安装目录下执行

```
rabbitmq-plugins.bat enable rabbitmq_management #开启rabbitmq web控制台
```

打开[http://localhost:15672/](http://localhost:15672/) 用户名和密码（默认为guest） 

添加用户`evaluation`密码`123456`



![添加用户](https://raw.githubusercontent.com/wiki/tusdasa/evaluation/images/addmquser.png)

![配置权限](https://raw.githubusercontent.com/wiki/tusdasa/evaluation/images/configpermissions.png)



## MyCat

修改`conf/server.xml`

```xml
<user name="root" defaultAccount="true">
  <property name="password">root</property>
  <property name="schemas">evaluation</property>
</user>
```

修改`conf/schema.xml` （主从）

```xml
<?xml version="1.0"?>
<!DOCTYPE mycat:schema SYSTEM "schema.dtd">
<mycat:schema xmlns:mycat="http://io.mycat/">
  <schema name="evaluation" checkSQLschema="false" sqlMaxLimit="100" dataNode="dn1">
  </schema>	
  <dataNode name="dn1" dataHost="master" database="evaluation" />
  <!-- 主从读写分离 -->
  <dataHost name="master" maxCon="1000" minCon="10" balance="1" writeType="0" dbType="mysql" dbDriver="native" switchType="1"  slaveThreshold="100">
<heartbeat>SELECT NOW();</heartbeat>

<writeHost host="master" url="192.168.99.104:3307" user="root" password="root">
<readHost host="slave" url="192.168.99.104:3308" user="user" password="root"></readHost>
</writeHost>
</dataHost>
</mycat:schema>
```

（单机）

```xml
<?xml version="1.0"?>
<!DOCTYPE mycat:schema SYSTEM "schema.dtd">
<mycat:schema xmlns:mycat="http://io.mycat/">
  <schema name="evaluation" checkSQLschema="false" sqlMaxLimit="100" dataNode="dn1">
  </schema>	
  <dataNode name="dn1" dataHost="master" database="evaluation" />
  <!-- 单机 -->
  <dataHost name="master" maxCon="1000" minCon="10" balance="1" writeType="0" dbType="mysql" dbDriver="native" switchType="1"  slaveThreshold="100">
<heartbeat>SELECT NOW();</heartbeat>
<writeHost host="master" url="192.168.99.104:3307" user="root" password="root">
</readHost>
</writeHost>
</dataHost>
</mycat:schema>
```



## Consul

运行

```
> consul agent -dev
```



## CoreDNS

创建`corefile`

```
.:53 {
  bind 0.0.0.0
  
  hosts hostsfile {
    ttl 60
    reload 1m
    fallthrough
  }
  template ANY AAAA {
    rcode NXDOMAIN
  }
  forward . 114.114.114.114
  cache 120
  reload 6s
  log
  errors
}
```

创建`hostsfile`

```
127.0.0.1 mycat.tusdasa.net
127.0.0.1 mongodb.tusdasa.net
127.0.0.1 consul.tusdasa.net
127.0.0.1 redis.tusdasa.net
127.0.0.1 elasticsearch.tusdasa.net
127.0.0.1 rabbitmq.tusdasa.net
127.0.0.1 mail.local.net
127.0.0.1 api.tusdasa.net
```

运行

```
> coredns.exe -conf corefile
```

配置dns为`127.0.0.1`



![DNS配置](https://raw.githubusercontent.com/wiki/tusdasa/evaluation/images/dns.png)



## Openresty
下载openresty，并用项目目录下openresty复制配置文件替换或者直接下载已经打包的openresty(内置了打包的前端工程)[openresty](https://github.com/tusdasa/evaluation/releases)
## 运行服务
将`start.bat`复制在打包的jar目录(BUILD_DIR环境变量所在的目录)。运行即可顺序启动服务。
