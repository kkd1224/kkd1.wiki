## 해야할 일

1. elastic-stack 튜토리얼 

`https://github.com/freepsw/demo-spark-analytics`

2. elastic-stack 설치된 docker 생성

## elastic-stack 설치

OS 환경: centos 7

1. java 설치

<pre><code>
yum install java -y
</pre></code>

2. elasticsearh 설치

#### download

<pre><code>
cd ~
wget https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.4.0/elasticsearch-2.4.0.tar.gz
tar xvf elasticsearch-2.4.0.tar.gz
</pre></code>

#### install plugin

<pre><code>
cd elasticsearch-2.4.0
bin/plugin install mobz/elasticsearch-head
</pre></code>

#### network 설정

<pre><code>
vi config/elasticsearch.yml
network.host: 0.0.0.0   (맨 앞에 스페이스와, ":" 다음에 스페이스를 추가해야 함.)
</pre></code>

3. kibana 설치

<pre><code>
cd ~
wget https://download.elastic.co/kibana/kibana/kibana-4.6.2-linux-x86_64.tar.gz
tar xvf kibana-4.6.2-linux-x86_64.tar.gz
</pre></code>

4. logstash 설치











#### 참고

마크다운 작성법 
`https://gist.github.com/ihoneymon/652be052a0727ad59601`

docker 전용 linux 
`docker pull ovirtguestagent/centos7-atomic`

elastic-stack 서비스 등록
`https://sarc.io/index.php/aws/583-elk-linux`

