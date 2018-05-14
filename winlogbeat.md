* winlogbeat 다운로드
<pre><code>
https://www.elastic.co/downloads/beats/winlogbeat
</code></pre>

* winlogbeat 설치
<pre><code>
1) C:\Program Files 경로에 압축해제

2) 디렉토리 이름을 winlogbeat-\<version\> 에서 winlogbeat로 변경

3) PowerShell 를 관리자 권한으로 실행

cd 'C:\Program Files\Winlogbeat'
PowerShell.exe -ExecutionPolicy UnRestricted -File .\install-service-winlogbeat.ps1
</code></pre>

* winlogbeat.yml 편집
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

* winlogbeat.yml 확인
<pre><code>
.\winlogbeat.exe test config -c .\winlogbeat.yml -e
</code></pre>

* kibana dashboard 설정
<pre><code>
winlogbeat setup --dashboards
</code></pre>

* winlogbeat 시작/중지
<pre><code>
Start-Service winlogbeat
Stop-Service winlogbeat
services.msc # 상태 확인
</code></pre>