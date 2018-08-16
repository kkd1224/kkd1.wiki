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

</code></pre>

* jdbc.conf 설정
<pre><code>

</code></pre>

* jmx.conf 설정
<pre><code>

</code></pre>

# Client 서버 

## packetbeat 설정

* packetbeat.yml 설정
<pre><code>

</code></pre>

## metricbeat 설정

* metricbeat.yml 설정
<pre><code>

</code></pre>

## filbeat 설정

* filbeat.yml 설정
<pre><code>

</code></pre>

