# site/place-list

Список рекламных мест.
 
### Входящие параметры
|Параметр|Тип|Описание|
|-----|-----|-----|
|site_id|Int|ID сайта. `Обязательный параметр`|
|geometry_id|Int|ID геометрии.|


### Результат
Возвращается массив с информацией о рекламных местах.

```json
[
    {
        "site_id": 1234,
        "page_id": 4567,
        "page_name": "*",
        "page_preg": ".*",
        "page_order": 0,
        "is_default": true,
        "places": [
            {
                "page_id": 1234567,
                "place_id": 3456789,
                "place_title": "example.com : 240x400 : рекламное место 1",
                "geometry_id": 5,
                "floor_price": 5,
                "cnt_hit_today": 0,
                "cnt_hit_yesterday": 0,
                "cnt_exposure_today": 0,
                "cnt_exposure_yesterday": 0
            }
        ]
    }
]
```