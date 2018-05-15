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

