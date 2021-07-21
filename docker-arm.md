### docker profile
https://hub.docker.com/u/arm64v8/

### docker gitlab (M1)
- Docker desktop 의 전체 메모리 크기를 확인해야 합니다. (기본값 2gb)
- 이 이미지는 3000M 이상 메모리가 있어야 쾌적한 속도가 납니다.
- 100인 이상 사용시엔 4096M 이상이 좋습니다.

#### 도커 컨테이너 생성
> arm 버전은 yrzr/gitlab-ce-arm64v8 을 사용하였지만 잘 안되어 gitlab/gitlab-ce 로 변경해 봄



볼륨컨테이너 생성
```
docker volume create gitlab-config
docker volume create gitlab-data
```

```
docker run \
  --detach \
  --hostname 192.168.1.234 \
  --env GITLAB_OMNIBUS_CONFIG="gitlab_rails['lfs_enabled'] = true; gitlab_rails['gitlab_shell_ssh_port'] = 222" \
  --publish 443:443 --publish 222:222 --publish 80:80 \
  --memory 3000M \
  --privileged \
  --name gitlab \
  --volume gitlab-config:/etc/gitlab:Z \
  --volume gitlab-data:/var/opt/gitlab:Z \
  --volume ~/gitlab/logs:/var/log/gitlab:Z \
  gitlab/gitlab-ce

  # --restart always \
```
#### admin 패스워드 변경
어드민 메뉴는 admin으로 로그인 한 이후 좌상단 menu 드롭박스에 있습니다.
```
docker exec -it gitlab /bin/bash

gitlab-rails console

user = User.find_by_username 'root'
user.password = 'mypassword'
user.password_confirmation = 'mypassword'
user.send_only_admin_changed_your_password_notification!
user.save!
```

### gitlab-runner (M1)

볼륨 컨테이너 생성

```
docker volume create gitlab-runner-config
```

(희망사항 docker volume create gitlab-runner-cache 를 만들어서 캐시관리를 하고싶다.)

컨테이너 생성
```
docker run -d --name="gitlab-runner" --restart="always" \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v gitlab-runner-config:/etc/gitlab-runner \
    -v gitlab-runner-cache:/tmp/cache \
    gitlab/gitlab-runner:latest
```

컨테이너를 gitlab에 연동
```
docker exec -t gitlab-runner gitlab-runner register \
  --non-interactive \
  --locked="false" \
  --run-untagged="true" \
  --access-level="not_protected" \
  --url="http://192.168.1.234" \
  --registration-token="GITLAB_REGISTRATION_TOKEN" \
  --name="runner-shared" \
  --tag-list="docker,dind,build,test,deploy" \
  --executor="docker" \
  --docker-image="alpine" \
  --docker-privileged
```

```
( --cache-dir="/tmp/cache" \ 가 캐시와 관련있는지 확인 )
```

### gitlab-runner (라즈베리파이)
apt로 설치 방법
```
sudo apt install gitlab-runner
```


러너 사용자 등록
```
sudo gitlab-runner install --user=pi --working-directory=/home/pi
sudo gitlab-runner start

```

러너등록 (라즈베리파이인경우 sudo까지)
```
sudo \
gitlab-runner register -n \
--url http://192.168.1.234 \
--registration-token e_we3zKmhUXyC3fmdfJT \
--description runner-alias \
--executor docker \
--docker-image docker:latest \
--docker-volumes /var/run/docker.sock:/var/run/docker.sock
```

### runner 실행 후 이상 조치
```sh
gitlab-rails console

```
```ruby
Ci::Variable.all.find_each do |entry|
  begin
     entry.value; nil
  rescue OpenSSL::Cipher::CipherError
     puts "Invalid CI variable #{entry.id}"
  end
end
```