# 비밀번호 변경 
```
su
passwd
```

# port 설정
https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-centos-7

```
# 현재 열려있는 포트를 확인
netstat -tulpn | grep LISTEN

# 포트가 외부에서 접속되지 않는다면 포트를 방화벽에 추가합니다.
sudo firewall-cmd --zone=public --add-port=3310/tcp --permanent

# 방화벽을 리로드합니다.
sudo firewall-cmd --reload
```

# 미러
## 미러 정보
```
yum repolist
yum repoinfo
```

## fastmirror 플러그인 비활성화
  - /etc/yum.repos.d/CentOS-Base.repo 의 mirrorlist 주석 baseurl 입력
  - /etc/yum/pluginconf.d/fastestmirror.conf 에서 enable=0 으로 변경하여 fastmirror를 비활성화 함

## epel
Fedora Extra Packages for Enterprise Linux (EPEL) repository
이게 있어야 nginx같은 패키지가 깔림
```
yum install epel-release
```

## 잘 사용한 미러사이트
```
 * base: ftp.iij.ad.jp
 * epel: mirror.dmmlabs.jp
 * extras: ftp.iij.ad.jp
 * updates: ftp.iij.ad.jp
```