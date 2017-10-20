# misc/get-categories

Получение всех категорий.
 
### Входящие параметры
Без входящих параметров


### Результат
Массив категорий. Категориях первого уровня возможна вложенность.

```json
[
    {
        "cat_id": 508,
        "cat_name": "Автомобили",
        "cat_name_origin": "Automotive",
        "child": [
            {
                "cat_id": 510,
                "parent_id": 508,
                "cat_name": "Авто Ремонт",
                "cat_name_origin": "Auto Repair"
            }
        ]
    }
]
```
