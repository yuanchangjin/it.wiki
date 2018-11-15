通过logstash-jdbc插件可以实现定时同步db数据库的数据到es中。方法如下：
1. elk部署步骤请参考[ELK日志平台部署步骤](https://github.com/yuanchangjin/it/wiki/ELK%E6%97%A5%E5%BF%97%E5%B9%B3%E5%8F%B0%E9%83%A8%E7%BD%B2%E6%AD%A5%E9%AA%A4)
2. 安装logstash-jdbc插件
3. 配置jdbc.conf

```
input {
  stdin {
  }
  jdbc {
  # mysql jdbc connection string to our backup databse  后面的test对应mysql中的test数据库
  jdbc_connection_string => "jdbc:mysql://mysql.gydevnew.56qq.com:13306/hcb_dapt"
  # the user we wish to excute our statement as
  jdbc_user => "hcb_open"
  jdbc_password => "dka5tredyiuyocp"
  # the path to our downloaded jdbc driver
  jdbc_driver_library => "/opt/mycat/lib/mysql-connector-java-5.1.35.jar"
  # the name of the driver class for mysql
  jdbc_driver_class => "com.mysql.jdbc.Driver"
  jdbc_paging_enabled => "true"
  jdbc_page_size => "50000"
#以下对应着要执行的sql的绝对路径。
  statement_filepath => "/usr/jdbc.sql"
#定时字段 各字段含义（由左至右）分、时、天、月、年，全部为*默认含义为每分钟都更新（测试结果，不同的话请留言指出）
  schedule => "* * * * *"
#设定ES索引类型
  type => "cc_type"
  }
}

filter {
  json {
  source => "message"
  remove_field => ["message"]
  }
}

output {
  elasticsearch {
#ESIP地址与端口
  hosts => "192.168.255.128:9200"
#ES索引名称（自己定义的）
  index => "cc_index"
#自增ID编号
  document_id => "%{id}"
  }
  stdout {
#以JSON格式输出
  codec => json_lines
  }
}

```
4. 启动logstash,db,es观察日志发现es已有db同步过来的数据了，当db新增了数据后，es也会增量同步数据。