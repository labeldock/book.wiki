# Unix/Linux 공통

## Bash
[Link to Config wiki](https://github.com/labeldock/config/wiki/bash)

## 시스템 정보 출력
```
uname -a
```

## scp 원격복사

```
scp -r /var/www root@10.0.0.1:/var/www
```

## 포트 번호 기준 프로세서 죽이기
4567 포트를 죽일때
```
kill -9 $(lsof -t -i:4567)
```

# CentOS

## 비밀번호 변경 
```
su
passwd
```

## port 설정
https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-centos-7

```
## 현재 열려있는 포트를 확인
netstat -tulpn | grep LISTEN

## 포트가 외부에서 접속되지 않는다면 포트를 방화벽에 추가합니다.
sudo firewall-cmd --zone=public --add-port=3310/tcp --permanent

## 방화벽을 리로드합니다.
sudo firewall-cmd --reload
```

## netstat나 ifconfig가 없을때
```
yum install net-tools
```

## yum
```
yum install tmux
tum remove tmux
yum list installed
yum search 검색어
```

## 미러

### epel
Fedora Extra Packages for Enterprise Linux (EPEL) repository
이게 있어야 nginx같은 패키지가 깔림
```
yum install epel-release
```

### 미러 정보
```
yum repolist
yum repoinfo
```

### fastmirror 플러그인 비활성화
  - /etc/yum.repos.d/CentOS-Base.repo 의 mirrorlist 주석 baseurl 입력
  - /etc/yum/pluginconf.d/fastestmirror.conf 에서 enable=0 으로 변경하여 fastmirror를 비활성화 함

## rpm 사용법

```sh
### 설치
rpm -ivh 패키지명

### 설치확인
rpm -qa | grep 패키지명

### 제거
rpm -ev 패키지명

### 업그레이드
rpm -Uvh 패키지명
```

## bin파일을 실행가능하게 변경
```
chmod a+x xxx.bin
```
## nginx같은 곳에서 접근가능하게 권한 변경
```
```