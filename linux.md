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

## 유저추가
```
# -m 폴더 같이 생성 -g 그룹
useradd -m [username] #-g [groupname]
passwd {username}
usermod -aG wheel username #wheel 맴버를 하여 sudo 권한을 준다
userdel -r {username} # 폴더까지 지움
su - [username]
```

## 유저에게 권한을 부여
루트로 시작
```
chmod 640 /etc/sudoers && vim /etc/sudoers && chmod 440 /etc/sudoers

```
```
Defaults targetpw

root	 ALL=(ALL)	 ALL
username1	 ALL=(ALL)	 ALL
username2	 ALL=(ALL)	 NOPASSWD:ALL
username3	 ALL/usr/sbin/useradd
username4	 ALL/bin/find

# targetpw 암호를 물어볼때 사용자의 암호가 유효하게 한다. 
# username1 계정에는 모든 root 권한을 부여 (최초 비밀번호 물어봄)
# username2 계정에는 모든 root 권한을 부여 (최초 비밀번호 안물어봄)
# username3 계정에는 useradd 명령어에 한해서만 root 권한 부여
# username4 계정에는 find 명령어에 한해서만 root 권한 부여
```



## 그룹
```
groups #그룹보기
cat /etc/group #그룹보기

groupadd {groupname}
groupdel {groupname}
gpasswd [groupname] # 패스워드 생성
gpasswd -r [groupname] # 패스워드 삭제
gpasswd -a [username] [groupname] # 유저를 그룹에 편입
gpasswd -d [username] [groupname] # 유저를 그룹에 제거
```

## port 설정
https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-centos-7

```
## 현재 열려있는 포트를 확인
netstat -tulpn | grep LISTEN

## 포트가 외부에서 접속되지 않는다면 포트를 방화벽에 추가합니다.
sudo firewall-cmd --zone=public --add-port=3310/tcp --permanent
sudo firewall-cmd --remove-port=3310/tcp --permanent

## 사용 가능한 포트 확인
firewall-cmd --list-all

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