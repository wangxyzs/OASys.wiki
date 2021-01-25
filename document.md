# 部署文档

## 环境要求

JDK 1.8+

Maven 3.6.0+

Docker 20.10.0+

## 下载项目
```
git clone https://github.com/citrucn/OASys.git
```
***
## 部署数据库
安装MySQL8，创建新数据库：oasys，导入SQL文件：oasys.sql

修改oasys-attendance、oasys-announcement、oasys-file、oasys-user模块application.yml中的数据库信息
***
## 部署Nacos
用于服务发现
```
wget https://github.com/alibaba/nacos/releases/download/1.4.0/nacos-server-1.4.0.tar.gz
tar -zxvf nacos-server-1.4.0.tar.gz
cd nacos-server-1.4.0/bin
// Linux启动服务
sh startup.sh -m standalone
// Windos启动服务
cmd startup.cmd -m standalone
```
***
## 部署Kafka
用于聊天模块
```
wget https://mirror.bit.edu.cn/apache/kafka/2.6.0/kafka_2.13-2.6.0.tgz
tar -zxvf kafka_2.13-2.6.0.tgz
cd kafka_2.13-2.6.0
// Linux启动服务
bin/zookeeper-server-start.sh /config/zookeeper.properties
bin/kafka-server-start.sh /config/server.properties
// Windos启动服务
bin/windows/zookeeper-server-start.bat /config/zookeeper.properties
bin/windows/kafka-server-start.bat /config/server.properties
```
***
## 部署MongoDB
用于存储聊天记录
```
docker pull mongo
docker run -p 27017:27017 --name mongo -v /mydata/mongo/db:/data/db -d mongo
```
***
## 部署Minio
用户存储网盘文件和用户头像
```
docker pull minio/minio
docker run -p 9000:9000 --name minio -v /mydata/minio/data:/data -d minio/minio server /data
```
可视化文件管理页面：http://localhost:9000

默认账号密码：minioadmin
***
## 部署Redis
用于缓存网关鉴权所需要的权限和角色的映射集合
```
docker pull redis
docker run -p 6379:6379 --name redis -v /mydata/redis/data:/data -d redis redis-server --appendonly yes
```
***
## 部署Elasticsearch
用于搜索文件
```
docker pull elasticsearch:7.9.3
docker run -p 9200:9200 -p 9300:9300 --name elasticsearch -e "discovery.type=single-node" -e "cluster.name=elasticsearch" \
-v /mydata/elasticsearch/plugins:/usr/share/elasticsearch/plugins -v /mydata/elasticsearch/data:/usr/share/elasticsearch/data \
-d elasticsearch:7.9.3
```
### 安装中文分词插件
```
docker exec -it elasticsearch /bin/bash
elasticsearch-plugin install https://github.com/medcl/elasticsearch-analysis-ik/releases/download/v7.9.3/elasticsearch-analysis-ik-7.9.3.zip
docker restart elasticsearch
```
***
## 部署Canal
用于同步MySQL数据到Elasticsearch

### 修改my.cnf添加以下配置，开启binlog
```
log-bin=mysql-bin # 开启 binlog
binlog-format=ROW # 选择 ROW 模式
server_id=1 # 配置 MySQL replaction 需要定义，不要和 canal 的 slaveId 重复
```
如果是win10，文件位于以下位置
```
C:\ProgramData\MySQL\MySQL Server 8.0\my.ini
```
### 创建账户，授予slave权限
```
CREATE USER canal IDENTIFIED BY 'canal';  
GRANT SELECT, REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'canal'@'%';
FLUSH PRIVILEGES;
```
### 部署Canal Server
```
wget https://github.com/alibaba/canal/releases/download/canal-1.1.5-alpha-2/canal.deployer-1.1.5-SNAPSHOT.tar.gz
tar -zxvf canal.deployer-1.1.5-SNAPSHOT.tar.gz
cd canal.deployer-1.1.5-SNAPSHOT
```
在 /conf/oasys目录下创建并编辑instance.properties文件，内容为
```
canal.instance.gtidon=false

canal.instance.master.address=127.0.0.1:3306
canal.instance.master.journal.name=
canal.instance.master.position=
canal.instance.master.timestamp=
canal.instance.master.gtid=

canal.instance.tsdb.enable=true
#canal.instance.tsdb.url=jdbc:mysql://127.0.0.1:3306/canal_tsdb
#canal.instance.tsdb.dbUsername=canal
#canal.instance.tsdb.dbPassword=canal

#canal.instance.standby.address =
#canal.instance.standby.journal.name =
#canal.instance.standby.position =
#canal.instance.standby.timestamp =
#canal.instance.standby.gtid=

canal.instance.dbUsername=canal
canal.instance.dbPassword=canal
canal.instance.connectionCharset = UTF-8
canal.instance.enableDruid=false

canal.instance.filter.regex=oasys\\.file
canal.instance.filter.black.regex=mysql\\.slave_.*
```
编辑/conf/canal.properties文件，将第92行修改为
```
canal.destinations = oasys
```
运行
```
// Linux启动服务
bin/startup.sh
// Windos启动服务
bin/startup.bat
```
### 部署Canal Adapter
```
wget https://github.com/alibaba/canal/releases/download/canal-1.1.5-alpha-2/canal.adapter-1.1.5-SNAPSHOT.tar.gz
tar -zxvf canal.adapter-1.1.5-SNAPSHOT.tar.gz
cd canal.adapter-1.1.5-SNAPSHOT.tar.gz
```
修改/conf/application.yml文件为
```
server:
  port: 8081
spring:
  jackson:
    date-format: yyyy-MM-dd HH:mm:ss
    time-zone: GMT+8
    default-property-inclusion: non_null

canal.conf:
  mode: tcp
  flatMessage: true
  zookeeperHosts:
  syncBatchSize: 1000
  retries: 0
  timeout:
  accessKey:
  secretKey:
  consumerProperties:
    canal.tcp.server.host: 127.0.0.1:11111
    canal.tcp.zookeeper.hosts:
    canal.tcp.batch.size: 500
    canal.tcp.username:
    canal.tcp.password:

  srcDataSources:
    defaultDS:
      url: jdbc:mysql://127.0.0.1:3306/oasys?useUnicode=true
      username: canal
      password: canal
  canalAdapters:
  - instance: oasys
    groups:
    - groupId: g1
      outerAdapters:
      - name: logger 
      - name: es7
        hosts: 127.0.0.1:9300
        properties:
          mode: transport
          cluster.name: elasticsearch
```
删除/conf/es7目录下的其它文件，创建oasys_file.yml，内容为
```
dataSourceKey: defaultDS
destination: oasys
groupId: g1
esMapping:
  _index: file
  _id: id
#  upsert: true
#  pk: id
  sql: "select id, name, path, type, size, user_id, creator, parent_id, is_shared, create_time, update_time, content_type from file"
#  objFields:
#    _labels: array:;
#  etlCondition: "where create_time>={}"
  commitBatch: 3000
```
运行
```
// Linux启动服务
bin/startup.sh
// Windos启动服务
bin/startup.bat
```
### 全量同步
```
curl http://127.0.0.1:8081/etl/es7/oasys_file.yml -X POST
```