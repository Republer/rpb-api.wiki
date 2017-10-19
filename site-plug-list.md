# site/plug-list

Список заглушек.
 
### Входящие параметры
|Параметр|Тип|Описание|
|-----|-----|-----|
|site_id|Int|ID сайта. `Обязательный параметр`|
|geometry_id|Int|ID геометрии.|


### Результат
Возвращается объект состоящий из двух массивов заглушек (заглушек сайта и заглушек аккаунта).

```json
{
    "site": [
        {
            "plug_id": 123,
            "plug_title": "Заглушка 123",
            "plug_status": "active",
            "cnt_exposure_today": 0,
            "cnt_exposure_yesterday": 0
        }
    ],
    "account": [
        {
            "plug_id": 456,
            "plug_title": "Заглушка 456",
            "plug_status": "active",
            "cnt_exposure_today": 0,
            "cnt_exposure_yesterday": 0
        }
    ]
}