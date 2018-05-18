> logstash 설치는 logstash tutorial 참고

* jmx input plugin 설치
<pre><code>
bin/logstash-plugin install logstash-input-jmx
</code></pre>

* jmx input 설정
> logstash 설정 파일에서 input 설정 변경
<pre><code>
jmx {
  //Required
  path => "/apps/logstash_conf/jmxconf" # 파일명이 아니라 경로여야 함
  //Optional, default 60s
  polling_frequency => 15
  type => "jmx"
  //Optional, default 4
  nb_thread => 4
}
</code></pre>
> jmx json 설정 파일 생성
<pre><code>
vi /apps/logstash_conf/jmxconf/jmx.conf

{
  //Required, JMX listening host/ip
  "host" : "192.168.1.2",
  //Required, JMX listening port
  "port" : 1335,
  //Optional, the username to connect to JMX
  "username" : "user",
  //Optional, the password to connect to JMX
  "password": "pass",
  //Optional, use this alias as a prefix in the metric name. If not set use <host>_<port>
  "alias" : "test.homeserver.elasticsearch",
  //Required, list of JMX metrics to retrieve
  "queries" : [
  {
    //Required, the object name of Mbean to request
    "object_name" : "java.lang:type=Memory",
    //Optional, use this alias in the metrics value instead of the object_name
    "object_alias" : "Memory"
  }, {
    "object_name" : "java.lang:type=Runtime",
    //Optional, set of attributes to retrieve. If not set retrieve
    //all metrics available on the configured object_name.
    "attributes" : [ "Uptime", "StartTime" ],
    "object_alias" : "Runtime"
  }, {
    //object_name can be configured with * to retrieve all matching Mbeans
    "object_name" : "java.lang:type=GarbageCollector,name=*",
    "attributes" : [ "CollectionCount", "CollectionTime" ],
    //object_alias can be based on specific value from the object_name thanks to ${<varname>}.
    //In this case ${type} will be replaced by GarbageCollector...
    "object_alias" : "${type}.${name}"
  }, {
    "object_name" : "java.nio:type=BufferPool,name=*",
    "object_alias" : "${type}.${name}"
  } ]
}
</code></pre>