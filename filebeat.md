* filebeat 다운로드
<pre><code>
https://www.elastic.co/downloads/beats/filebeat
</code></pre>

* filebeat 설치
> centos 7 환경
<pre><code>
tar zxvf filebeat-6.2.4-linux-x86_64.tar.gz
</code></pre>

* filebeat.yml 편집
<pre><code>
filebeat.prospectors:
- type: log
  enabled: true
  paths:
    - /var/log/*.log # 로그 경로
	
output.elasticsearch:
  hosts: ["localhost:9200"]
  username: "elastic"
  password: "${PASSWORD}"
  
setup.kibana:
  host: "mykibanahost:5601"
  username: "elastic"  
  password: "${PASSWORD}"
</code></pre>

* apache2 modules 설정
<pre><code>
https://www.elastic.co/guide/en/beats/filebeat/6.2/filebeat-module-apache2.html

bin/elasticsearch-plugin install ingest-user-agent
bin/elasticsearch-plugin install ingest-geoip
</code></pre>

* filebeat.yml 확인
<pre><code>
./filebeat test config -c filebeat.yml -e
</code></pre>

* kibana dashboard 설정
<pre><code>
./filebeat setup --dashboards
</code></pre>

* filebeat 시작
<pre><code>
nohup filebeat &
</code></pre>
> kibana 화면에서 확인 가능