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
