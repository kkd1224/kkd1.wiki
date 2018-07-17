> RHEL 6.8 환경

* 기존 beat 삭제
<pre><code>
rpm -qa | grep beat
rpm -e {패키지명}
</code></pre>

* 신규 beat 설치
<pre><code>
rpm -ivh {패키지명}
</code></pre>