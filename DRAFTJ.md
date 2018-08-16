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
  path.config: "${LOGSTASH_HOME}/config/filebeat.conf"

- pipeline.id: jdbc
  path.config: "${LOGSTASH_HOME}/config/jdbc.conf"

- pipeline.id: jmx
  path.config: "${LOGSTASH_HOME}/config/jmx.conf"
</code></pre>
