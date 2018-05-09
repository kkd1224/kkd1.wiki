## centos 7 firewalld 설정

* firewalld 서비스 실행 확인
<pre><code>
sudo systemctl status firewalld
</code></pre>

* firewalld 서비스 활성화
<pre><code>
sudo systemctl enable firewalld
sudo systemctl start firewalld
</code></pre>

* firewalld 서비스 설정 확인
<pre><code>
sudo firewall-cmd --get-default-zone
sudo firewall-cmd --permanent --zone=public --list-all
</code></pre>

* firewalld 와 ipset를 이용한 특정 대역 외 접속 통제
<pre><code>
firewall-cmd --permanent --new-ipset=whitelist --type=hash:net
firewall-cmd --reload
firewall-cmd --permanent --ipset=whitelist --add-entry="211.45.60.0/24"
firewall-cmd --reload
firewall-cmd --permanent --ipset=whitelist --get-entries
firewall-cmd --permanent --zone=public --add-rich-rule="rule source NOT ipset=whitelist drop"
firewall-cmd --reload
sudo firewall-cmd --permanent --zone=public --list-all
</code></pre>
> http://www.firewalld.org/documentation/man-pages/firewall-cmd 참고