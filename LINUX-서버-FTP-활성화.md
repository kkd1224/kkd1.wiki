* LINUX 서버 FTP 활성화
<pre><code>

yum -y install vsftpd

vi /etc/vsftpd/vsftpd.conf
# 아래 내용 추가
ftp_username=nobody 

systemctl enable vsftpd.service  
systemctl start vsftpd.service  
</pre></code>