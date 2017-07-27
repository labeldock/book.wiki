## install
```shell
# osx
brew install nginx

# ubuntu
apt install nginx
```

## config path
```shell
#osx
/usr/local/etc/nginx/nginx.conf

#centos7
/etc/nginx/nginx.conf

```

## Proxy pass
```shell
#로컬 프록시
server {
    server_name localhost;
    listen 80;
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header X-Real-IP  $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_set_header X-NginX-Proxy true;
    }
}
```