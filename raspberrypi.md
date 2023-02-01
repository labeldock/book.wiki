### 라즈베리파이 업그레이드


```
sudo apt update
sudo apt full-upgrade
```

### 라즈베리파이 패키지 정리

```
sudo apt update
sudo apt --fix-broken install
```

### 블루투스 확인

```
hciconfig
```


### 블루투스 장치 모듈 확인

```
dmesg | grep -i bluetooth
```

다음과 같이 나옴
```
[   38.499572] Bluetooth: Core ver 2.22
[   38.499739] Bluetooth: HCI device and connection manager initialized
[   38.499771] Bluetooth: HCI socket layer initialized
[   38.499794] Bluetooth: L2CAP socket layer initialized
[   38.499832] Bluetooth: SCO socket layer initialized
```

블루투스 연동 모듈 서비스가 있는지 확인
```
sudo systemctl status hciuart.service

# 활성되지 않았다면
sudo systemctl enable hciuart.service
```


```
dmesg | grep -i bluetooth
```


### 블루투스 서비스
```
sudo systemctl status bluetooth
sudo systemctl start bluetooth
```

### 블루투스 잘안될때

```
Failed to start Configure Bluetooth Modems connected by UART
```

아래 커맨드를 사용하라는데 제대로 되지 않음
```
sudo apt install raspberrypi-sys-mods
```


### 잘안될때 2
SAP 비활성화 (SIM Access Profile)
```
sudo mkdir /etc/systemd/system/bluetooth.service.d/
vi /etc/systemd/system/bluetooth.service.d/01-disable-sap-plugin.conf
```

### .local 잘안될때

#### mdns.allow 파일 (Not tested)
다음 명령어로 파일을 만든다
```
nano /etc/mdns.allow
```

다음을 입력후 저장한다 (ctrl+o, ctrl+x)
```
.local.
.local
```


