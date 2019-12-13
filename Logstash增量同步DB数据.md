Logstash增量同步DB数据
背景
1、核心数据OpenAPI复用、通用查询
2、数据聚合查询性能问题
3、核心基础数据低成本开发、高可用维护
分阶段引入索引引擎
不足：不能完全实时、Logstash支持到1分钟场景。
            实时可以单独写ES实现
一、介绍
Logstash 是一个开源的数据收集引擎，它具有备实时数据传输能力。它可以统一过滤来自不同源的数据，并按照开发者的制定的规范输出到目的地。本节内容根据我们业务实际需要，介绍从 mysql 导入数据到 Elasticsearch

二、安装
Logstash:官网下载地址
1、Logstash 依赖JDK1.8，确保JDK环境正确。
2、下载和Elasticsearch对应的Logstash版本
3、测试
解压后执行下面命令

输出为下面log时表示 Logstash 运行正常：

三、使用
在生产环境中，Logstash可以需要配置多个输入、过滤器和输出插件。
通常采用配置文件的方法进行配置管理:

根据不同业务需求配置对接的 输入、过滤器和输出。
四、Mysql导入ES配置
输入插件
输入插件允许一个特定的事件源可以读取到 Logstash 管道中，配置在 input {} 中，且可以设置多个。
1、下载mysql驱动包
由于是从mysql导入数据，这里先下载java连接mysql的驱动包，具体版本通过mysql版本确定。
这里下载 mysql-connector-java-5.1.46-bin.jar 放置到logstash根目录。
2、配置文件编辑
新建配置文件 jdbc.conf 并编辑，名称可以自定义:

输出插件
输出插件将事件数据发送到特定的目的地，配置在 output {} 中，且可以设置多个。
1、编辑配置文件
还是上面那个配置文件 jdbc.conf，增加输出项：

执行导入
在logstash目录下执行命令，完成数据的导入：

五、增量更新
如果需要进行增量更新，就需要对SQL进行一些修改。
基于时间的增量更新
1、首先要在数据库字段里增加记录修改日期时间的字段。
2、修改sql：

:sql_last_value 为上一次更新的最后时刻。
更新的前提是必须满足: cc.modifydate > :sql_last_value 。即如果mysql的时间修改为小于sql_last_value的时刻值，是无法进行同步的。
注意:如果你的语句比较复杂，cc.modifydate > :sql_last_value 一定要写在WHERE后面，然后接AND即可。
3、我们的基于时间更新自定义脚本
默认 sql_last_value 记录的是上一次执行的最后时刻，我们只需要在sql中指定 cc.modifydate > :sql_last_value 就应该可以达成效果，但我这边测试还是每次都全部导入一遍，后来只能采用自定义字段的方式来进行操作。\
自定义字段原理解析：
在配置文件中有 use_column_value 字段，决定是否需要记录某个column 的值,如果不配置此项的话，默认 track 的是 timestamp 的值。也就是说 :sql_last_value 记录的是上一次执行的最后时刻。
如果 use_column_value 字段设置为 true， 并且record_last_run 为真,我们就可以自定义我们需要 track 的 column 名称了。

基于其他字段增量更新
同步更新除了支持根据时间同步外，还支持根据某自增列(如：自增ID)字段的变化进行同步。
示例内容如下:

六、多表导入
实现多张数据表导入到 Elasticsearch 中
通过多个jdbc来实现，需要在每一个jdbc配置项中加入 type 配置，然后 elasticsearch 配置项中加入 document_type => “%{type}”

参考资料

https://www.elastic.co/guide/en/logstash/7.2/plugins-inputs-jdbc.html
https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html
https://www.elastic.co/guide/en/logstash/6.6/docker.html

docker es
-d 后台启动
docker run -d -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" --name elasticsearch -v ~/elastic_data:/usr/share/elasticsearch/data docker.elastic.co/elasticsearch/elasticsearch:6.6.2

docker logstash
docker run -p 5043:5043 --link elasticsearch  -it  docker.elastic.co/logstash/logstash:6.6.2

docker build  -t datasearch:v1  .  

docker run -p 5043:5043 --link elasticsearch  -it  datasearch:v1
docker run  -d -v ~/logstash_data:/usr/share/logstash/logstashconf/run_metadata/ -p 5043:5043 --link elasticsearch  --link mysql -it --name logstash-demo  datasearch:v1


七、Mysql Docker安装
1、 docker pull mysql:5.5.62
2、docker run -itd --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root mysql:5.5.62 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
3、create database logstash
mysql -h localhost -uroot -p
4、



实际项目的 Demo

- pipeline.id: vv_return_order_qa

  path.config: "/home/zjdev/app/logstash/config/pipeline.d/vv_return_order_qa.cfg"

#线上配置

- pipeline.id: vv_community

  path.config: "/home/zjdev/app/logstash/config/pipeline.d/vv_community.cfg"

- pipeline.id: vv_stock

  path.config: "/home/zjdev/app/logstash/config/pipeline.d/vv_stock.cfg"

- pipeline.id: vv_district

  path.config: "/home/zjdev/app/logstash/config/pipeline.d/vv_district.cfg"

- pipeline.id: vv_return_order

  path.config: "/home/zjdev/app/logstash/config/pipeline.d/vv_return_order.cfg"

- pipeline.id: vv_act

  path.config: "/home/zjdev/app/logstash/config/pipeline.d/vv_act.cfg"

- pipeline.id: vv_foreground

  path.config: "/home/zjdev/app/logstash/config/pipeline.d/vv_foreground.cfg"

- pipeline.id: vv_actsku

  path.config: "/home/zjdev/app/logstash/config/pipeline.d/vv_actsku.cfg"

  

  

  

cfg

 

  input{

jdbc{

id => "vv_act"

jdbc_driver_library => "/home/zjdev/app/mysql-jdbc/mysql-connector-java-5.1.47-bin.jar"

jdbc_driver_class => "com.mysql.jdbc.Driver"

jdbc_connection_string => "jdbc:mysql://rr-2ze6vlj42x086t925.mysql.rds.aliyuncs.com:3306/vvshop_goods"

jdbc_user => "dbreader"

jdbc_password => "BC9t0Qi7WxZlhet"

schedule => "* * * * *"

clean_run => false

use_column_value => true

tracking_column => update_time

tracking_column_type => timestamp

record_last_run => true

jdbc_paging_enabled => true

jdbc_page_size => 1000

last_run_metadata_path => "/home/zjdev/app/logstash/run_metadata/vv_act.track"

statement => " select act.update_time, act.act_name, act.community_id , stock.up_down as stock_up_down ,act.up_down , spu.up_down as spu_up_down, act.act_id , act.spu_id , act.stock_id , act.spu_name , act.spu_image , act.market_price , act.display_time , act.begin_time , act.end_time , act.expect_time , act.limit_num , act.limit_member_num ,act.limit_order_num , act.act_type*1 as act_type, act.stock_type , act.limit_stock_num*1.0 as limit_stock_num, spu.category_id , spu.spu_describe , act.act_sort, act.platform_rate, act.has_explain , act.explain_title , act.explain_content , act.create_time from vv_community_activity act inner join vv_stock_spu stock on act.stock_id = stock.stock_id and act.spu_id = stock.spu_id inner join vv_spu spu on act.spu_id = spu.spu_id where  act.update_time > :sql_last_value  "

}

}

 

 

filter {

mutate{

convert => {

  "limit_stock_num" => "float"

}

}

}

 

 

output {

stdout {

        codec => json_lines

}

 

elasticsearch {

hosts => ["10.111.11.79:9200","10.111.11.80:9200","10.111.11.81:9200"]

index => "vv_act"

document_id => "%{act_id}"

  template_overwrite => true

}

}

 

 

 

 

input{

jdbc{

id => "vv_district"

jdbc_driver_library => "/home/zjdev/app/mysql-jdbc/mysql-connector-java-5.1.47-bin.jar"

jdbc_driver_class => "com.mysql.jdbc.Driver"

jdbc_connection_string => "jdbc:mysql://rr-2zewuhlndx6nj09a3367.mysql.rds.aliyuncs.com:3306/vvshop_goods"

jdbc_user => "yyread"

jdbc_password => "qMbuI6jxhcf4Dc4HnT"

schedule => "* * * * *"

clean_run => false

use_column_value => true

tracking_column => update_time

record_last_run => true

last_run_metadata_path => "/home/zjdev/app/logstash/run_metadata/vv_district.track"

statement => "SELECT district_id,district_code,district_level,parent_district_code,district_name,district_short_name,district_full_name,longitude,latitude,first_letter,service_status,created_by,created_time,updated_by,updated_time,update_time FROM vv_district WHERE UNIX_TIMESTAMP(update_time) > :sql_last_value"

}

 

}

 

filter {

json {

    source => "message"

        }

# mutate{

# convert => [

#   "store_status","integer"

# ]

# }

}

 

output {

# stdout {

#        codec => json_lines

# }

 

elasticsearch {

hosts => ["10.111.11.79:9200","10.111.11.80:9200","10.111.11.81:9200"]

index => "vv_district"

document_id => "%{district_id}"

template_overwrite => true

}

}

 



