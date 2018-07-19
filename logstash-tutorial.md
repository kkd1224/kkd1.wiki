* logstash 설정 파일 없이 기동하기
> tar 파일 푼 이후 바로 실행
<pre><code>
bin/logstash -e 'input { stdin {}} output { stdout {}}'
</code></pre>
> 기동 후 "Hello" 입력하면 다음과 같이 출력됨
<pre><code>
{
    "@timestamp" => 2018-05-15T01:10:56.275Z,
       "message" => "Hello",
      "@version" => "1",
          "host" => "tcl-master.skcc.com"
}
</code></pre>

* logstash 간단한 설정 파일로 실행하기
<pre><code>
vi simple.config

input {
  stdin {
    codec => json
  }
}

output {
  stdout {
    codec => rubydebug
  }
}


bin/logstash -f simple.config
</code></pre>
> 기동 후 { "name" : "kkd", "age" : 39 } 입력하면 다음과 같이 출력됨
<pre><code>
{
    "@timestamp" => 2018-05-15T05:34:28.928Z,
          "name" => "kkd",
      "@version" => "1",
          "host" => "tcl-master.skcc.com",
           "age" => 39
}
</code></pre>

* 설정파일 지정하여 실행하기
<pre><code>
vi config/logstash.yml

config.reload.automatic: true
config.reload.interval: 3s

vi config/pipelines.yml

- pipeline.id: test
  path.config: "/elastic-stack/logstash-6.2.4/config/test.conf"

vi config/test.conf

input {
  tcp {
    port => 9900
  }
}

filter {
  grok {
    match => { "message" => "Hello %{WORD:name}" }
  }
}

output {
  stdout {
    codec => rubydebug
  }
}

bin/logstash
</code></pre>
> 테스트
<pre><code>
sudo yum install nc -y
echo 'Hello kkd' | nc localhost 9900
{
          "port" => 39136,
    "@timestamp" => 2018-05-15T05:56:19.820Z,
      "@version" => "1",
       "message" => "Hello kkd",
          "host" => "tcl-master.skcc.com",
          "name" => "kkd"
}
</code></pre>

* grok 패턴 이용하여 apache access 로그 수집하기

> grok 패턴 확인
<pre><code>
https://github.com/logstash-plugins/logstash-patterns-core/blob/master/patterns
</code></pre>
> apache access 로그용 설정파일 생성
<pre><code>
vi config/test.conf

input {
  tcp {
    port => 9900
    type => "apache"
  }
}

filter {
  if [type] == "apache" {
    grok {
      match => {
        message => "%{COMBINEDAPACHELOG}"
        remove_field => "message"
      }
    }

    geoip {
      source => "clientip"
      fields => ["city_name","country_name","location","region_name"]
    }

    date {
      match => ["timestamp", "dd/MMM/yyyy:HH:mm:ss Z"]
      remove_field => "timestamp"
    }
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "accesslog-%{+YYYY.MM.dd}"
    user => "elastic"
    password => "${PASSWORD}"

  }
}

</code></pre>
> access log 샘플 파일
<pre><code>
vi  weblog-sample.log

127.0.0.1 - - [05/May/2018:17:11:55 +0000] "GET / HTTP/1.1" 200 140 "-" "Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/535.19 (KHTML, like Gecko) Chrome/18.0.1025.5 Safari/535.19"

cat weblog-sample.log | nc localhost 9900
</code></pre>
> kibana 에서 데이터 확인

* templete 생성
> kibana devtool 에서 아래 명령어 실행
<pre><code>
PUT _template/access
{
  "index_patterns" : "access*",
  "settings" : { "index.refresh_interval" : "5s" },
  "mappings" : {
    "geoip"  : {
      "dynamic": true,
      "properties" : {
        "ip": { "type": "ip" },
        "location" : { "type" : "geo_point" },
        "latitude" : { "type" : "half_float" },
        "longitude" : { "type" : "half_float" }
      }
    }
  }
}
</code></pre>

* templete 적용

<pre><code>
vi test.conf

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "accesslog-%{+YYYY.MM.dd}"
    user => "elastic"
    password => "${PASSWORD}"
    template_name => "access" # 이 부분 추가
  }
}
</code></pre>

* logstash 상태 확인
<pre><code>
curl localhost:9600/_node?pretty
curl localhost:9600/_node/stats?pretty
</code></pre>

* logstash plugin offline 설치
<pre><code>
인터넷이 되는 logstash 서버에서
bin/logstash-plugin install [PLUGINS]
bin/logstash-plugin prepare-offline-pack --output PLUGINS.zip [PLUGINS]
zip 파일을 offline 서버에 업로드
bin/logstash-plugin install file://파일경로
</code></pre>


