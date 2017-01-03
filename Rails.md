## Scaffold 만들기

  - 덮어씌우기 옵션은  --force 를 붙이면 됨
```
bin/rails generate scaffold Raw title:string time:time desc:text
```

## DB 마이그래이션
```
bin/rake db:migrate
bin/rake db:drop
```