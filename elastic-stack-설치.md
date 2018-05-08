## elastic-stack 설치

### 0. OS 환경

<pre><code>
centos 7
</pre></code>

### 1. java 설치

<pre><code>
yum install java -y
</pre></code>

### 2. elasticsearh 설치

<pre><code>
cd ~
wget https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.4.0/elasticsearch-2.4.0.tar.gz
tar xvf elasticsearch-2.4.0.tar.gz
</pre></code>

#### > install plugin

<pre><code>
cd elasticsearch-2.4.0
bin/plugin install mobz/elasticsearch-head
</pre></code>

#### > network 설정

<pre><code>
vi config/elasticsearch.yml
network.host: 0.0.0.0   (맨 앞에 스페이스와, ":" 다음에 스페이스를 추가해야 함.)
</pre></code>

### 3. kibana 설치

<pre><code>
cd ~
wget https://download.elastic.co/kibana/kibana/kibana-4.6.2-linux-x86_64.tar.gz
tar xvf kibana-4.6.2-linux-x86_64.tar.gz
</pre></code>

### 4. logstash 설치

<pre><code>
cd ~
wget https://download.elastic.co/logstash/logstash/logstash-2.4.0.tar.gz
tar xvf logstash-2.4.0.tar.gz
</pre></code>

#### > PATH 설정

<pre><code>
vi ~/.bash_profile
export PATH=$PATH:~/logstash-2.4.0/bin

source ~/.bash_profile
</pre></code>

## elasticsearch, kibana 실행

> cd ~/demo-spark-analytics/sw/elasticsearch-2.4.0
> bin/elasticsearch

> cd ~/demo-spark-analytics/sw/kibana-4.6.2-linux-x86_64
> bin/kibana

open with web browser
open elasticsearch : http://localhost:9200/_plugin/head/
open kibana : http://localhost:5601


