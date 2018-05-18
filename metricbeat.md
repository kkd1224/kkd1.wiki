* metricbeat 다운로드
<pre><code>
https://www.elastic.co/downloads/beats/metricbeat
</code></pre>

* metricbeat 설치
> windows 환경
<pre><code>
1) C:\Program Files 경로에 압축해제

2) 디렉토리 이름을 metricbeat-xxx 에서 metricbeat로 변경

3) PowerShell 를 관리자 권한으로 실행

cd 'C:\Program Files\metricbeat'
PowerShell.exe -ExecutionPolicy UnRestricted -File .\install-service-metricbeat.ps1
</code></pre>

* metricbeat.yml 편집
<pre><code>
output.elasticsearch:
  hosts: [{IP}:9200]
  username: "elastic"
  password: "${PASSWORD}"

setup.kibana:
  host: "{IP}:5601"
  username: "elastic"
  password: "${PASSWORD}"
</code></pre>

* metricbeat.yml 확인
<pre><code>
.\metricbeat.exe test config -c .\metricbeat.yml -e
</code></pre>

* kibana dashboard 설정
<pre><code>
.\metricbeat setup --dashboards
</code></pre>

* metricbeat 시작/중지
<pre><code>
Start-Service metricbeat
Stop-Service metricbeat
services.msc # 상태 확인
</code></pre>