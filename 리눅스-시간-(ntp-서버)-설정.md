셸 명령
```
yum install ntp
```

/etc/ntp.conf
```
...

# Hosts on local network are less restricted.
# 아래 줄 추가
restrict 10.0.0.0 mask 255.255.0.0 nomodify notrap

...

# Use public servers from the pool.ntp.org project.
# Please consider joining the pool (http://www.pool.ntp.org/join.html).
# 아래로 변경
server 3.kr.pool.ntp.org iburst
server 3.asia.pool.ntp.org iburst
server 2.asia.pool.ntp.org iburst
```

셸 명령
```
systemctl start ntpd
systemctl enable ntpd
firewall-cmd --add-service=ntp --permanent
firewall-cmd --reload
```

ntp 클라이언트로는 chrony를 사용하였습니다.

셸 명령
```
yum install chrony
```

/etc/chrony.conf
```
pool dev.2lfilm.com iburst
```

셸 명령
```
systemctl start chronyd
systemctl enable chronyd
```