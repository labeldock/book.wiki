# 
## centos
```
systemctl enable --now docker # 서비스 실행
systemctl is-active docker #서비스 실행 상태 확인
systemctl is-enabled docker #부팅 활성화 확인
```

## 이미지 확인
```
docker images
```

## 이미지 받기
```
docker pull ubuntu:14.04
docker images
```

## 이미지를 컨테이너로 생성
```
docker run -it ubuntu:14.04
```

## 컨테이너 확인
```
# 활성 컨테이너만 확인
docker ps

# 비활성 컨테이너 까지 확인
docker ps -a
```

## 컨테이너 접속
```
docker start {{containerid}}
docker attach {{containerid}}

# exit : Ctrl + p + q

docker exec -it {{imageid}} su - ubuntu
```

## 컨테이너로 변경 및 올리기
```
docker commit -m "customized" -a "labeldock" {{container_id}} labeldock/node:1.0
docker push labeldock/node:1.0
```

## 이미지 및 컨테이너 삭제
```
docker rmi Image
docker rm ID_or_Name
```

## 기타 옵션
```
# -d 데몬
docker run -d
# -p 포트
docker run -p 80:80
```


## 선지자 래시피
```
command : "if [-f /build/src]; middleman ; else [] middleman init && middleman"
```


## 스웜

### 스웜 초기화 / 가입
스웜 메니져가 될 호스트로 접속 다음 명령어를 입력함. 이후 다른 스웜들이 스웜에 조인 가능한 명령어를 알려줌.
```
docker swarm init --advertise-addr [ ip ]
```
### 스웜 상태 확인
스웜 메니져에 접속후 다음 을 치면 나옴
```
docker node ls
```

### 스웜 서비스 생성/ 업데이트
```
# 서비스생성
docker service create --name [name] -p 4567:4567 labeldock/circleci-node:1

# 노드제한 --constraint 'node.role == manager'
# 백엔드오버레이옵션 --network=[name]
# scale --replicas 3
# ENV -e KEY=VALUE


# 스케일 수정 (노드의 갯수와 상관없음)
docker service scale [name]=5

# 서비스 비활성
docker service scale [name]=0

# 서비스 삭제
docker service rm [name]

# 상태확인
docker service ps [name]

# 업데이트
docker service update --image labeldock/circleci-node:2 [name]
```

### 백엔드 오버레이 네트워크
```
# 만들기
docker network create --attachable --driver overlay [name]

# 확인
docker network ls
(driver가 overlay인 name)

```


### 메니져 노드에 portainer 설치
```
docker service create --name portainer -p 9000:9000 --constraint 'node.role == manager' --mount "type=bind,source=/var/run/docker.sock,target=/var/run/docker.sock" portainer/portainer
```


