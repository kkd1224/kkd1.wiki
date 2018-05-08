## elastic-stack 설치

> OS 환경: centos 7

### 1. java 설치

<pre><code>
yum install java -y
</code></pre>

### 2. elasticsearh 설치

<pre><code>
cd ~
wget https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.4.0/elasticsearch-2.4.0.tar.gz
tar xvf elasticsearch-2.4.0.tar.gz
</code></pre>

* install plugin

<pre><code>
cd elasticsearch-2.4.0
bin/plugin install mobz/elasticsearch-head
</code></pre>

* network 설정

<pre><code>
vi config/elasticsearch.yml
network.host: 0.0.0.0   (맨 앞에 스페이스와, ":" 다음에 스페이스를 추가해야 함.)
</code></pre>

### 3. kibana 설치

<pre><code>
cd ~
wget https://download.elastic.co/kibana/kibana/kibana-4.6.2-linux-x86_64.tar.gz
tar xvf kibana-4.6.2-linux-x86_64.tar.gz
</code></pre>

### 4. logstash 설치

<pre><code>
cd ~
wget https://download.elastic.co/logstash/logstash/logstash-2.4.0.tar.gz
tar xvf logstash-2.4.0.tar.gz
</code></pre>

* PATH 설정

<pre><code>
vi ~/.bash_profile
export PATH=$PATH:~/logstash-2.4.0/bin

source ~/.bash_profile
</code></pre>

## elasticsearch, kibana 실행

* elasticsearch 실행

<pre><code>
cd ~
nohup elasticsearch-2.4.0/bin/elasticsearch &
</code></pre>

* kibana 실행

<pre><code>
cd ~
nohup kibana-4.6.2-linux-x86_64/bin/kibana &
</code></pre>

* 기동 확인

<pre><code>
open elasticsearch : http://${IP}:9200/_plugin/head/
open kibana : http://${IP}:5601
</code></pre>

> 클라우드 환경일 경우 클라우드 방화벽 오픈 확인 필요

## logstash 실행

* 데모용 데이터 가져오기

<pre><code>
cd ~
git clone https://github.com/freepsw/demo-spark-analytics.git 
</code></pre>

* 설정파일 수정

<pre><code>
vi ~/demo-spark-analytics/00.stage1/logstash_stage1.conf
</code></pre>
> path와 hosts 부분을 각자 환경에 맞추어 수정

* logstash 기동

<pre><code>
cd ~/demo-spark-analytics/00.stage1
nohup logstash -f logstash_stage1.conf &
</code></pre>

* 결과 확인

<pre><code>
http://{IP}:9200/ba_realtime/_count
</code></pre>
> 결과가 안 나오는 경우는 아래 실시간 데이터 확인 세션에서 결과 확인

## kibana 통해서 실시간 데이터 확인

* 데이터 생성

<pre><code>
cd ~/demo-spark-analytics/00.stage1
python data_generator.py
</code></pre>
> 1,000,000건이 저장된 tracks.csv에서 파일을 읽어서, 랜덤한 시간 간격으로 tracks_live.csv에 쓴다.
> logstash 기동 유지 필요

* kibana 화면 설정

<pre><code>
http://{IP}:5601/
https://github.com/freepsw/demo-spark-analytics/blob/master/00.stage1/kibana_visualization_guide_stage1.pptx
</code></pre>
> 자세한 매뉴얼은 PPT 문서 보면서 따라하면 됨
