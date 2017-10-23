### 시스템 정보 출력
```
uname -a
```

### scp 원격복사

```
scp -r /var/www root@10.0.0.1:/var/www
```

### 포트 번호 기준 프로세서 죽이기
4567 포트를 죽일때
```
kill -9 $(lsof -t -i:4567)
```