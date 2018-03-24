# simple guide

## nginx (OSX)

install
```
brew install nginx
brew uninstall nginx
```

brew service
```
sudo brew services stop nginx
sudo brew services start nginx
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
config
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
