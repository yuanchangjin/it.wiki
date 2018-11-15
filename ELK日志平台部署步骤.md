# ELK日志平台部署步骤

## 架构简介
      ![image](https://user-images.githubusercontent.com/31587251/48536890-d34f9700-e8ea-11e8-8ef6-142fc7f13f2f.png)

## 1. 配置rabbitMQ
### 创建日志单独的exchange,Queues 

## 2. 安装配置logstash[2.3]
- 下载logstash软件包 执行sudo wget https://download.elastic.co/logstash/logstash/packages/centos/logstash-2.3.4-1.noarch.rpm
- 安装logstash 执行sudo rpm -ivh logstash-2.3.4-1.noarch.rpm
- 配置logstash sudo cd /etc/rc.d/init.d/logstash进入目录，创建logstash配置文件
， sudo vim logstash.conf
- 添加如下内容：

```
input {
    rabbitmq {
	host => "10.202.43.33"
	port => 5672
	queue => "jm_elk_queue"
	durable => "true"
	key => "jm_elk_key"
	user => "admin"
	password => "123123123"
    }
}
output {
        elasticsearch {
			codec => json {
                        charset => "UTF-8"
                }
            hosts =>["10.202.80.113:9200","10.202.80.114:9200","10.202.80.30:9200"]          
			index => "elk.log-%{+YYYY-MM-dd}"
			action=>"index" 
			template=>"/tmp/es-template.template"
			template_name=>"es-template"
			manage_template => true
			template_overwrite=>true

        }  
}
filter {
  date {
        match => [ "timestamp","yyyy-MM-dd HH:mm:ss" ]
  }
}
```

- 配置ES的模板，即上一个步骤output配置中template对应的模板内容


```
{
"template": "elk.log-*",
        "settings": {
            "index": {
                "refresh_interval": "5s"
            }
        },
        "mappings": {
            "_default_": {
                "dynamic_templates": [
                    {
                        "system_field": {
                            "mapping": {
                                "fielddata": {
                                    "format": "disabled"
                                },
                                "index": "not_analyzed",
                                "omit_norms": true,
                                "type": "string"
                            },
                            "match_mapping_type": "string",
                            "match": "system"
                        }
                    },
                    {
                        "level_field": {
                            "mapping": {
                                "fielddata": {
                                    "format": "disabled"
                                },
                                "index": "not_analyzed",
                                "omit_norms": true,
                                "type": "string"
                            },
                            "match_mapping_type": "string",
                            "match": "level"
                        }
                    },
                  
                    {
                        "message_field": {
                            "mapping": {
                                "fielddata": {
                                    "format": "disabled"
                                },
                                "index": "analyzed",
                                "omit_norms": true,
                                "type": "string"
                            },
                            "match_mapping_type": "string",
                            "match": "message"
                        }
                    },
					  
                    {
                        "time_field": {
                            "mapping": {
                                "fielddata": {
                                    "format": "disabled"
                                },
                            	"index": "not_analyzed",    
                                "omit_norms": true,
                                "type": "date"
                            },
                           
                            "match": "time"
                        }
                    },
                    {
                        "string_fields": {
                            "mapping": {
                                "fielddata": {
                                    "format": "disabled"
                                },
                                "index": "analyzed",
                                "omit_norms": true,
                                "type": "string",
                                "fields": {
                                    "raw": {
                                        "ignore_above": 256,
                                        "index": "not_analyzed",
                                        "type": "string"
                                    }
                                }
                            },
                            "match_mapping_type": "string",
                            "match": "*"
                        }
                    }
                ],
                "_all": {
                    "omit_norms": true,
                    "enabled": true
                },
                "properties": {
                    "@timestamp": {
                        "type": "date"
                    },
                    "geoip": {
                        "dynamic": true,
                        "properties": {
                            "ip": {
                                "type": "ip"
                            },
                            "latitude": {
                                "type": "float"
                            },
                            "location": {
                                "type": "geo_point"
                            },
                            "longitude": {
                                "type": "float"
                            }
                        }
                    },
                    "@version": {
                        "index": "not_analyzed",
                        "type": "string"
                    }
                }
            }
        },
        "aliases": {}
}


```


## 3. 安装配置elasticsearch,简称ES
- 参考安装logstash命令安装ES
- 进入 cd /etc/elasticsearch/创建elasticsearch.yml添加如下内容

```
# ======================== Elasticsearch Configuration =========================
#
# ---------------------------------- Cluster -----------------------------------
#
# Use a descriptive name for your cluster:
#配置集群名称
 cluster.name: my-application
#配置当前节点名称
 node.name: node-1
#配置日志索引存放路径
 path.data: /data1/es/data
 path.logs: /data1/es/logs

#配置当前ip
 network.host: 10.202.80.113
#配置端口
 http.port: 9200
#配置ES集群节点的地址
 discovery.zen.ping.unicast.hosts: ["10.202.80.113", "10.202.80.114","10.202.80.30"]

 cluster.routing.allocation.disk.watermark.low: "90%"
#


```

## 4. 安装配置kibana
- 参考安装logstash安装kibana
- kibana安装后需要在其配置文件中修改对应的ES数据源信息
在安装目录（如/opt/kibana/）下的config文件夹中
vim kibana.yml
新增如下配置项

```
elasticsearch.url: "http://10.202.80.113:9200"
```

## 5. 启动ELK
- 启动logstash服务

```
sudo systemctl start logstash.service

```
- 启动ES
```
sudo systemctl start elasticsearch.service
```
- 启动kibana

```
sudo systemctl enable kibana.service
```
## 6. 注意事项
- elk启动失败可以分别查看对应的日志进行排查问题
- 同时以上的elk安装部署脚本也可以通过ansible脚本进行安装配置。目前我这边是让杨杰提供的支持，后期可以自己提供ansible脚本，这样更方便。


