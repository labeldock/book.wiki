### SSL 만들기
뜻을 아직 모름 우선 동작은 됨
```
cd ~/ssl
openssl req -sha256 -newkey rsa:4096 -passout pass:hassio -nodes -keyout privkey.pem -x509 -days 730 -out fullchain.pem
```

### Z-WAVE 네트워크키 랜덤 생성
```
cat /dev/urandom | tr -dc '0-9A-F' | fold -w 32 | head -n 1 | sed -e 's/\(..\)/0x\1, /g' -e 's/, $//'\n
```