https를 사용하기 위해서는 ssl 인증서라는 것이 필요합니다.

이 ssl 인증서는 누구나 발부할 수 있지만 신뢰할 수 있는 기관에서 발부된 인증서만 브라우저에서 문제없이 사용할 수 있습니다.

스스로 발급한 인증서는 브라우저 입장에서는 신뢰할 수 없어 최초 또는 매번 접근시마다 경고 메시지를 표시합니다.

현재 저희는 Let's Encrypt라는 기관에서 인증서를 발급받고 있습니다. 돈을 받고 인증서를 발부해주는 다른 기관과는 달리
Let's Encrypt는 사이트의 소유권만 확인되면 인증서를 발급해줍니다.

여기서는 제가 Let's Encrypt 인증서를 발급받고 내부 서버에 동기화 하는데 사용한 방법들을 설명합니다. 아래에서 사용자는 계속 root라고 생각하시면 됩니다.

### 도메인

저희가 사용중인 2lfilm.com 도메인은 현재 인터넷나야나에서 관리하고 있습니다. 원래는 이 도메인에 대한 도메인 서버는 인터넷나야나 도메인 서버입니다. 이 도메인에 대한 도메인 서버를 제가 사용하는 호스팅 서비스인 vultr쪽 도메인 서버로 변경하였습니다.

도메인 서버 실제 변경이 일어나는데까지는 시간이 좀 걸리는 편입니다. 최대 48시간 이렇게 되어있는데 일반적으로는 훨씬 빠르나, 전 세계의 모든 도메인 서버로 이 정보가 전송되어야 하기 때문에 모두 바뀌는데까지는 시간이 많이 걸릴 수 있습니다.

### 서버

vultr에서 가상 서버를 사용중입니다. vultr 도메인 설정에서 이 도메인과 서버를 연결시켰습니다.

설정은 생성시 기본값을 사용하였고 아래와 같습니다.
```
A 139.180.207.13 300
CNAME * 2lfilm.com 300
MX 2lfilm.com 300 10
NS ns1.vultr.com 300
NS ns2.vultr.com 300
```


### 인증서 발급

일단 인증서 발급을 위해서는 해당 서버로 접속을 해야합니다.

```
ssh 2lfilm.com -l root # 내부 서버가 아니라 외부 서버를 말합니다.
```

2lfilm.com 안으로 접속했다면 인증서를 발급 받고 갱신할 수 있는 lego라는 명령을 설치합니다.
```
wget https://github.com/go-acme/lego/releases/download/v3.3.0/lego_v3.3.0_linux_amd64.tar.gz
tar -xvf lego_v3.3.0_linux_amd64.tar.gz
mv lego /usr/bin
```

lego를 통해 Let's Encrypt 인증서를 발급 받습니다. 2lfilm.com의 모든 서브 도메인(*.2lfilm.com)에 대한 인증서를 발급 받으려면 여러가지 방식의 챌린지중 dns 챌린지를 통해야 합니다. dns 챌린지는 도메인 서버의 설정 변경을 필요로하므로 인증서 발급 자동화를 위해서는 해당 도메인 서버가 api를 통해 설정을 변경하는 것을 지원해야 합니다. <b>먼저 vultr 홈페이지에서 api를 발급받으세요.</b> 그 후 lego라는 프로그램이 인식할 수 있도록 해당 서버에 등록해줍니다.

2lfilm.com:/root/.bashrc
```
export VULTR_API_KEY=발급 받은 키
```
#### 최초 발급

```
lego --dns vultr --accept-tos --domains="*.2lfilm.com" --email="2limageworks@gmail.com" --path=/etc/lego run
```

받은 인증서는 --path에 지정해 준 디렉토리 아래의 certificates 디렉토리 안에 저장됩니다.

#### 갱신

이렇게 받은 인증서는 60일만 사용할 수 있기 때문에 지속적으로 갱신하여 줄 필요성이 있습니다.

```
crontab -e
```

여기서는 매일 0시에 인증서를 갱신하도록 하였습니다. 
이 명령은 인증서의 유효기간이 15일 이하로 남았을때만 재발급을 요청합니다.

crontab
```
0 0 * * * source /root/.bashrc; lego --dns vultr --accept-tos --domains="*.2lfilm.com" --email="2limageworks@gmail.com" --path=/etc/lego renew --days=15
```

### 내부 서버 동기화

이 인증서를 내부에서 접근할 수 없기 때문에 현재는 인터넷에 접속이 가능한 회사 내부 서버인 dev.2lfilm.com에서 매주 월요일 10시에 인증서를 복사하도록 하였습니다. ssh 접속을 위해서는 비밀번호를 쳐야하는데 그렇게 되면 스크립트를 자동화하지 못하므로 비밀번호 없이 2lfilm.com에 접속할 수 있도록 해당서버에 ssh id를 등록합니다.  

dev.2lfilm.com
```
# cat /root/.ssh/id_rsa 가 에러를 낸다면 ssh 키를 생성해야 합니다. ssh-keygen으로 생성하세요.
ssh-copy-id 2lfilm.com # 외부서버를 가리킵니다.
crontab -e
```

인증서가 업데이트 된 후에는 gitea를 재시작 하도록 했습니다. 그래야지만 업데이트 된 인증서를 사용하기 때문입니다.

crontab
```
0 10 * * 1 rsync -r root@2lfilm.com:/etc/lego/ /etc/lego/
10 10 * * 1 systemctl restart gitea
```

### 인터넷에 연결되어 있지 않은 내부 서버의 동기화

대부분의 내부 서버는 인터넷에 접근할 수 없습니다. 이 서버들은 dev.2lfilm.com 에서 인증서를 받아옵니다.

여기서는 msg.2lfilm.com 을 예로 들겠습니다.

msg.2lfilm.com
```
ssh-copy-id dev.2lfilm.com
crontab -e
```

이곳에서는 dev에서 동기화를 진행하고 10분 뒤에 동기화를 진행합니다. 혹시 네트워크 상황 때문에 동기화에 시간이 조금 걸릴수도 있기 때문입니다.

crontab
```
10 10 * * 1 rsync -r root@dev.2lfilm.com:/etc/lego/ /etc/lego/
20 10 * * 1 systemctl restart mattermost
```

### 인증서 사용

예를들어 gitea 같은 서버 프로그램에서 https를 사용하려면 플래그 또는 설정파일에서 cert파일과 key파일을 연결해주어야 합니다.

gitea의 경우 custom/conf/app.ini 파일의 설정을 바꾸어야 합니다.

app.ini
```
PROTOCOL = https
CERT_FILE = /etc/lego/certificates/_.2lfilm.com.crt
KEY_FILE = /etc/lego/certificates/_.2lfilm.com.key
```

이때 인증서가 root로 발급되었기 때문에 사용자도 root여야 인증서를 읽을 수 있습니다.
