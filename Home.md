# Обращение к API

```
https://api.test-ssp.republer.com/{METHOD}?access_token=token_{ACCESS_TOKEN}
```

Получить `ACCESS_TOKEN` можно в личном кабинете `Republer` в профиле пользователя.
При передаче входящих параметров, методы `GET` и `POST` равнозначны. Передавать можно как в одним методом, так и другим.
  
Срок жизни токена не ограничен, до момента его удаления или смены.  
Токен может иметь ограничение на количество запросов в час и в сутки. При наличии ограничений на токен 
сервер будет добавлять заголовки в ответ на запрос.

* `X-RateDayLimit-Limit` - ограничение на количество запросов в сутки
* `X-RateDayLimit-Remaining` - количество оставшихся запросов в сутки
* `X-RateDayLimit-Reset` - дата и время обнуления счетчика (`timestamp`) 

* `X-RateHourLimit-Limit` - ограничение на количество запросов в час
* `X-RateHourLimit-Remaining` - количество оставшихся запросов  в час
* `X-RateHourLimit-Reset` - дата и время обнуления счетчика (`timestamp`) 

При достижении ограничения сервер начнет отдавать ошибку `429 Too Many Requests`. Подробнее про формат ошибок см. ниже.



# Методы аккаунта

|Метод|Описание|
|-----|--------|
|[account/get](/Republer/rpb-api/wiki/account-get)|Информация о текущем аккаунте|


# Методы пользователя

|Метод|Описание|
|-----|--------|
|[user/get](/Republer/rpb-api/wiki/user-get)|Информация о текущем пользователе|
|[user/get-tokens](/Republer/rpb-api/wiki/user-get-tokens)|Получение списка токенов|
|[user/create-tokens](/Republer/rpb-api/wiki/user-create-tokens)|Создание токена|
|[user/excel-state](/Republer/rpb-api/wiki/user-excel-state)|Список и состояния Excel файлов|
|[user/download-excel](/Republer/rpb-api/wiki/user-download-excel)|Скачать Excel файл|


# Методы сайта

|Метод|Описание|
|-----|--------|
|[site/get](/Republer/rpb-api/wiki/site-get)|Получение информации о сайте|
|[site/set](/Republer/rpb-api/wiki/site-set)|Сохранение информации о сайте|
|[site/suggest](/Republer/rpb-api/wiki/site-suggest)|Автосаджест по сайтам|
|[site/get-code](/Republer/rpb-api/wiki/site-get-code)|Получение кода сайта|
|[site/plug-list](/Republer/rpb-api/wiki/site-plug-list)|Список заглушек сайта|
|[site/report](/Republer/rpb-api/wiki/site-report)|Отчет по списку сайтов|
|[site/chart](/Republer/rpb-api/wiki/site-chart)|CSV данные для построения графика по сайтам|
|[site/get-all](/Republer/rpb-api/wiki/site-get-all)|Получения списка всех сайтов аккаунта|
|[site/get-plug](/Republer/rpb-api/wiki/site-get-plug)|Получение информации о заглушке|
|[site/set-plug](/Republer/rpb-api/wiki/site-set-plug)|Сохранение информации о заглушке|
|[site/remove-plug](/Republer/rpb-api/wiki/site-remove-plug)|Удаление заглушки|
|[site/report-plug](/Republer/rpb-api/wiki/site-report-plug)|Отчет по заглушкам|
|[site/set-page](/Republer/rpb-api/wiki/site-set-page)|Сохранение информации о странице|
|[site/remove-page](/Republer/rpb-api/wiki/site-remove-page)|Удаление страницы|
|[site/get-place](/Republer/rpb-api/wiki/site-get-place)|Получение информации о рекламном месте|
|[site/set-place](/Republer/rpb-api/wiki/site-set-place)|Сохранение информации о рекламном месте|
|[site/place-list](/Republer/rpb-api/wiki/site-place-list)|Список рекламных мест|
|[site/set-place-fp](/Republer/rpb-api/wiki/site-set-place-fp)|Массовая смена Floor Price рекламным местам|
|[site/report-place](/Republer/rpb-api/wiki/site-report-place)|Отчет по рекламным местам|
|[site/chart-place](/Republer/rpb-api/wiki/site-chart-place)|CSV данные для построения графика по рекламным местам|


# Методы по статистике

|Метод|Описание|
|-----|--------|
|[stat/period](/Republer/rpb-api/wiki/stat-period)|Отчет по динамике|
|[stat/geometry](/Republer/rpb-api/wiki/stat-geometry)|Отчет по геометриям|
|[stat/dsp](/Republer/rpb-api/wiki/stat-dsp)|Отчет по DSP (если доступе)|
|[stat/geo](/Republer/rpb-api/wiki/stat-geo)|Отчет по географии|



# Общие методы

|Метод|Описание|
|-----|--------|
|[geometry/list](/Republer/rpb-api/wiki/geometry-list)|Получение всех геометрий|
|[misc/get-categories](/Republer/rpb-api/wiki/misc-get-categories)|Получение всех категорий|
|[misc/geo-suggest](/Republer/rpb-api/wiki/misc-geo-suggest)|Автосаджест по гео объектам|
|[misc/geo-collapse](/Republer/rpb-api/wiki/misc-geo-collapse)|Схлопываение гео объектов|
|[misc/geo-names](/Republer/rpb-api/wiki/misc-geo-names)|Получение название гео объектов по списку geo_id|
|[misc/geo-countries](/Republer/rpb-api/wiki/misc-geo-countries)|Получение списка стран|



# Форматы данных

|Тип|Описание|
|----|----|
|Int|Целое число. `signed long`|
|Float|Дробное 32 битное число.|
|Double|Дробное 64 битное число.|
|String|Текстовая строка|
|Date|Дата в формате `YYYY-MM-DD`|
|Datetime|Дата и время в формате `YYYY-MM-DD hh:mm:ss`|
|Enum|Вариант из списка|
|Url|URL с протоколом [https://ru.wikipedia.org/wiki/URL](https://ru.wikipedia.org/wiki/URL)|
|Domain|Доменное имя - [https://ru.wikipedia.org/wiki/Доменное_имя](https://ru.wikipedia.org/wiki/Доменное_имя)|
|EMail|Валидный E-Mail адрес|