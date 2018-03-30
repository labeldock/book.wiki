# 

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
docker exec -it {{imageid}}
```



## 선지자 래시피
```
command : "if [-f /build/src]; middleman ; else [] middleman init && middleman"
```