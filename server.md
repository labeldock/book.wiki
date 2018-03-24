# simple guide

## nginx (OSX:brew)

install
```
brew install nginx
brew uninstall nginx
```

brew service
```
brew services stop nginx
brew services start nginx
```

command
```
nginx -s start
nginx -s reload
nginx -s stop
```

config path
```
/usr/local/etc/nginx/nginx.conf
```
html server
```
server {
  listen       8080;
  server_name  localhost;

  location / {
    root   html;
    index  index.html index.htm;
  }
}
```
proxy server
```
server {
    server_name localhost;
    listen 3300;
    location / {
        proxy_pass http://127.0.0.1:3000;
        
        # http proxy
        proxy_set_header X-Real-IP  $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # socket proxy
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_http_version 1.1;
        
        proxy_set_header Host $http_host;
        proxy_set_header X-NginX-Proxy true;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```