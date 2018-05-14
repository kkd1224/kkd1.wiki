* Redis 다운로드
<pre><code>
http://redis.io/download
</code></pre>

* 의존성패키지 설치
> 설치환경: CentOS 7
<pre><code>
sudo yum install gcc.x86_64 gcc-c++.x86_64 wget.x86_64 bzip2-devel.x86_64 pkgconfig.x86_64 openssl-devel.x86_64 make.x86_64 man.x86_64 nasm.x86_64 gmp.x86_64 gdbm-devel.x86_64 readline-devel.x86_64 compat-readline43.x86_64 ncurses-devel.x86_64 db4-devel.x86_64 automake* autoconf* pcre-devel.x86_64 -y
sudo yum install tcl-devel.x86_64 tcl.x86_64 epel-release varnish -y
</code></pre>

* Redis 설치
<pre><code>
tar zxvf redis-4.0.9.tar.gz
cd redis-4.0.9
make

zmalloc.h:51:31: error: jemalloc/jemalloc.h: No such file or directory
이러한 에러가 나면
make distclean
을 실행 후에 다시 
make
make install PREFIX=/elastic-stack/redis # PREFIX로 설치 위치 지정
</code></pre>

* Redis 설정
<pre><code>
cd utils
sudo ./install_server.sh

설정예시
Port           : 6379
Config file    : /elastic-stack/redis/config/6379.conf
Log file       : /elastic-stack/redis/log/redis_6379.log
Data dir       : /elastic-stack/redis/lib/6379
Executable     : /elastic-stack/redis/bin/redis-server
Cli Executable : /elastic-stack/redis/bin/redis-cli
</code></pre>

* Redis 실행/중지
<pre><code>
/etc/init.d/redis_6379 stop
/etc/init.d/redis_6379 start
</code></pre>

* Redis 실행확인
<pre><code>
[elastic@tcl-master /etc/init.d]$ redis-cli
127.0.0.1:6379> ping
PONG
</code></pre>