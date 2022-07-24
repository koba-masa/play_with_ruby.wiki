## 概要
### デフォルト値
```Ruby
FactoryBot.define do
  factory :hokkaido do
    code { '01' }
    name { '北海道' }
    sapporo

    trait :sapporo do
       city_name { '札幌市' }
    end

    trait :hakodate do
       city_name { '函館市' }
    end
  end
end
```
### すでに設定されている値を使用する

```Ruby
FactoryBot.define do
  factory :hokkaido do
    code { '01' }
    name { '北海道' }
    sapporo

    trait :sapporo do
       city_name { '札幌市' }
       full_address { "#{name}{city_name}" }
    end

    trait :hakodate do
       city_name { '函館市' }
       full_address { "#{name}{city_name}" }
    end
  end
end
```