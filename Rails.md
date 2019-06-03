## ENV
```
rails server -e production -p 4000
```

## Scaffold 만들기

  - 덮어씌우기 옵션은  --force 를 붙이면 됨
```
bin/rails generate scaffold Raw title:string time:time desc:text
```

## 모델타입
- :primary_key
- :string
- :text
- :integer
- :numeric
- :date
- :datetime
- :time
- :binary
- :boolean
- :float 
- :bigint
- :decimal

## 모델 옵션
- :limit - Requests a maximum column length
- :default - The column's default value. Use nil for NULL
- :null - Allows or disallows
- :precision - Specifies the precision for the :decimal and :numeric columns
- :scale - Specifies the scale for the :decimal and :numeric columns
- :comment - Specifies the comment for the column

## JSON체크 옵션 만들기
[https://gist.github.com/joost](https://gist.github.com/joost/7ee5fbcc40e377369351)

## 재귀 모델 만들기
```ruby
class Model < ApplicationRecord
  belongs_to :parent, class_name: 'Model', required: false
  has_many :models, foreign_key: :parent_id
end
```

## DB 마이그래이션
```
bin/rake db:migrate
bin/rake db:drop

#rails 5
rails db:migrate
rails db:drop
```

## gem restore
```
gem pristine --all
```