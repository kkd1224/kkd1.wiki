## elasticsearch 설정

* OS 설정
<pre><code>
[1]: max file descriptors [4096] for elasticsearch process is too low, increase to at least [65536]
vi /etc/security/limits.conf
elastic hard nofile 65536
elastic soft nofile 65536
elastic hard nproc 65536
elastic sort nproc 65536

[2]: max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]
sysctl -w vm.max_map_count=262144
cat /proc/sys/vm/max_map_count
</code></pre>

* OS방화벽 오픈
<pre><code>
firewall-cmd --permanent --zone=public --add-port=9200/tcp
firewall-cmd --permanent --zone=public --add-port=5601/tcp
firewall-cmd --reload
firewall-cmd --permanent --zone=public --list-all
</code></pre>

* elasticsearch.yml 설정
<pre><code>
network.host: 0.0.0.0
</code></pre>

* kibana.yml 설정
<pre><code>
server.port: 5601
server.host: ${IP}
elasticsearch.url: "http://${IP}:9200"
</code></pre>

* kibana.yml 설정
<pre><code>
vi ~/.bash_profile
export PATH=$PATH:~/logstash-6.2.4/bin

source ~/.bash_profile
</code></pre>

* X-pack 설치
<pre><code>
bin/elasticsearch-plugin install x-pack
bin/elasticsearch
bin/x-pack/setup-passwords interactive
bin/kibana-plugin install x-pack
vi kibana.yml 
elasticsearch.username: "kibana"
elasticsearch.username: "$PASSWORD"
</code></pre>