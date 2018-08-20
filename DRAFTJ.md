# master 서버

## elasticsearch 설정

* elasticsearch.yml 설정
<pre><code>
network.host: 0.0.0.0
</code></pre>

## kibana 설정

* kibana.yml 설정
<pre><code>
server.port: 5601
server.host: ${IP}
elasticsearch.url: "http://${IP}:9200"
</code></pre>

## logstash 설정

* pipelines.yml 설정
<pre><code>
- pipeline.id: filebeat
  path.config: "${LOGSTASH_HOME}/config/filebeat.conf" # conf 파일명은 임의로 정하면 됨

- pipeline.id: jdbc
  path.config: "${LOGSTASH_HOME}/config/jdbc.conf" # conf 파일명은 임의로 정하면 됨

- pipeline.id: jmx
  path.config: "${LOGSTASH_HOME}/config/jmx.conf" # conf 파일명은 임의로 정하면 됨
</code></pre>

* filebeat.conf 설정
<pre><code>
input {
    beats {
        port => "5044"
    }
}

filter {
  if [logtype] == "accesslog" {
    grok {
        match => { "message" => "%{COMBINEDAPACHELOG}"}
    }
    geoip {
        source => "clientip"
    }
  }
  else if [logtype] == "syslog" {
    grok {
      match => { "message" => "%{SYSLOGTIMESTAMP:syslog_timestamp} %{SYSLOGHOST:syslog_hostname} %{DATA:syslog_program}(?:\[%{POSINT:syslog_pid}\])?: %{GREEDYDATA:syslog_message}" }
      add_field => [ "received_at", "%{@timestamp}" ]
      add_field => [ "received_from", "%{host}" ]
    }
    date {
      match => [ "syslog_timestamp", "MMM  d HH:mm:ss", "MMM dd HH:mm:ss" ]
    }
  }
  else if [logtype] == "waslog" {
    grok {
      patterns_dir => ["${LOGSTASH_HOME}/config/patterns"] # 임의의 디렉토리, 로그에서 시간 추출 위해 패턴 사용
      match => { "message" => "%{JEUS_TIME:waslog_timestamp} %{GREEDYDATA:waslog_message}" }
    }
  }
  else if [logtype] == "dblog" {
    grok {
      patterns_dir => ["${LOGSTASH_HOME}/config/patterns"] # 임의의 디렉토리, 로그에서 시간 추출 위해 패턴 사용
      match => { "message" => "%{DB_TIME:dblog_timestamp} %{GREEDYDATA:dblog_message}" }
    }
  }
}

output {
  if [logtype] == "accesslog" {
    elasticsearch {
        hosts => [ "localhost:9200" ]
        index => "accesslog-%{+yyyy.MM.dd}"
    }
  }
  else if [logtype] == "syslog" {
    elasticsearch {
        hosts => [ "localhost:9200" ]
        index => "syslog-%{+yyyy.MM.dd}"
    }
  }
  else if [logtype] == "waslog" {
    elasticsearch {
        hosts => [ "localhost:9200" ]
        index => "waslog-%{+yyyy.MM.dd}"
    }
  }
  else if [logtype] == "dblog" {
    elasticsearch {
        hosts => [ "localhost:9200" ]
        index => "dblog-%{+yyyy.MM.dd}"
    }
  }
}
</code></pre>

* patterns 디렉토리 내 설정파일
<pre><code>
JEUS_TIME %{SYSLOG5424SD}%{NAGIOSTIME}
DB_TIME %{DAY} %{CISCOTIMESTAMP}
</code></pre>

* jdbc.conf 설정
<pre><code>
input {
  jdbc {
    jdbc_driver_library => "${LOGSTASH_HOME}/lib/ojdbc14.jar" # 필요한 DB Driver 설정
    jdbc_driver_class => "Java::oracle.jdbc.driver.OracleDriver" # Oracle 설정, 다른 DB 사용 시 변경 필요
    jdbc_connection_string => "jdbc:oracle:thin:@${DB_IP}:${DB_PORT}/${DB_SID}"
    jdbc_user => "${DB_ID}"
    jdbc_password => "${DB_PASSWORD}"
    schedule => "* * * * *"
    statement => "SELECT count(*) from v$session"
  }
}
 filter {
}
output {
    elasticsearch {
        hosts => [ "localhost:9200" ]
        index => "jdbc-%{+yyyy.MM.dd}"
    }
}
</code></pre>

* jmx.conf 설정
<pre><code>
input {
  jmx {
    path => "${LOGSTASH_HOME}/config/jmx" # 임의의 디렉토리(파일이 아님) 설정
    polling_frequency => 15
    type => "jmx"
    nb_thread => 4
  }
}
 filter {
}
output {
    elasticsearch {
        hosts => [ "localhost:9200" ]
        index => "jmx-%{+yyyy.MM.dd}"
    }
}
</code></pre>

* jmx 디렉토리 내 설정파일
<pre><code>
{
  "host" : "${WAS_IP}",
  "port" : ${WAS_JMX_PORT},
  "username" : "${WAS_ID}",
  "password": "${WAS_PASSWORD}",
  "alias" : "tomcat", # 임의로 설정
  "queries" : [ # queries는 JMX의 object명 중 필요한 것을 설정하여 사용
  {
    "object_name" : "java.lang:type=Memory",
    "object_alias" : "Memory"
  }, {
    "object_name" : "java.lang:type=Runtime",
    "attributes" : [ "Uptime", "StartTime" ],
    "object_alias" : "Runtime"
  }, {
    "object_name" : "java.lang:type=GarbageCollector,name=*",
    "attributes" : [ "CollectionCount", "CollectionTime" ],
    "object_alias" : "${type}.${name}"
  }, {
    "object_name" : "java.nio:type=BufferPool,name=*",
    "object_alias" : "${type}.${name}"
  } ] 
}
</code></pre>

# Client 서버 

## packetbeat 설정

* packetbeat.yml 설정
<pre><code>
packetbeat.interfaces.device: any

packetbeat.flows:
  timeout: 30s
  period: 10s

packetbeat.protocols: 
- type: http
  ports: [80, 443, 8002, 8080, 9900]

output.elasticsearch:
  hosts: ["${ELASTICSEARCH_IP}:9200"]

setup.dashboards.enabled: true
setup.kibana.host: ${KIBANA_IP}:5601
</code></pre>

## metricbeat 설정

* metricbeat.yml 설정
<pre><code>
metricbeat.modules:
- module: system
  metricsets:
    - cpu
    - filesystem
    - memory
    - network
    - process
  enabled: true
  period: 60s
  processes: ['.*']
  cpu_ticks: false

output.elasticsearch:
  hosts: ["${ELASTICSEARCH_IP}:9200"]

setup.dashboards.enabled: true
setup.kibana.host: ${KIBANA_IP}:5601
</code></pre>

## filbeat 설정

* filbeat_sys.yml 설정
<pre><code>
filebeat.prospectors:
- type: log
  paths:
    - /var/log/messages*
    - /var/log/secure*
  fields:
    logtype: syslog
  fields_under_root: true

output.logstash:
  hosts: ["${LOGSTASH_IP}:5044"] # logstash grok 활용을 위한 연동

setup.dashboards.enabled: true
setup.kibana.host: ${KIBANA_IP}:5601
</code></pre>

* filbeat_web.yml 설정
<pre><code>
filebeat.modules:
- module: apache2
  access:
    enabled: true
    var.paths: ["${WEB_LOG1}/access.log_*", "${WEB_LOG2}/access.log_*"]
  error:
    enabled: true
    var.paths: ["${WEB_LOG3}/error.log_*"]

output.elasticsearch:
  hosts: ["${ELASTICSEARCH_IP}:9200"] # apache2 modules 사용으로 elastic search와 직접 연동

setup.kibana:
  host: ${KIBANA_IP}:5601
</code></pre>

* filbeat_was.yml 설정
<pre><code>
filebeat.prospectors:
- type: log
  paths:
    - ${WAS_LOG1}/JeusServer*.log
    - ${WAS_LOG2}/JeusServer*.log
  exclude_files: ['\.gz$']
  fields:
    logtype: waslog
  fields_under_root: true
  multiline.pattern: '^\[[0-9]{4}'
  multiline.negate: true
  multiline.match: after

output.logstash:
  hosts: ["${LOGSTASH_IP}:5044"] # logstash grok 활용을 위한 연동

setup.dashboards.enabled: true
setup.kibana.host: ${KIBANA_IP}:5601
</code></pre>

* filbeat_db.yml 설정
<pre><code>
filebeat.prospectors:
- type: log
  paths:
    - ${DB_LOG}/alert_*.log
  fields:
    logtype: dblog
  fields_under_root: true
  multiline.pattern: '^[Mon|Tue|Wed|Thu|Fri|Sat|Sun]'
  multiline.negate: true
  multiline.match: after

output.logstash:
  hosts: ["${LOGSTASH_IP}:5044"] # logstash grok 활용을 위한 연동

setup.dashboards.enabled: true
setup.kibana.host: ${KIBANA_IP}:5601
</code></pre>