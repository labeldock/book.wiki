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