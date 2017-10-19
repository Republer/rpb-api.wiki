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
|[site/chart](#sitechart)|CSV данные для построения графика по сайтам|
|[site/get-all](#siteget-all)|Получения списка всех сайтов аккаунта|
|[site/get-plug](#siteget-plug)|Получение информации о заглушке|
|[site/set-plug](#siteset-plug)|Сохранение информации о заглушке|
|[site/remove-plug](#siteremove-plug)|Удаление заглушки|
|[site/report-plug](#sitereport-plug)|Отчет по заглушкам|
|[site/set-page](#siteset-page)|Сохранение информации о странице|
|[site/remove-page](#siteremove-page)|Удаление страницы|
|[site/get-place](#siteget-place)|Получение информации о рекламном месте|
|[site/set-place](#siteset-place)|Сохранение информации о рекламном месте|
|[site/place-list](#siteplace-list)|Список рекламных мест|
|[site/report-place](#sitereport-place)|Отчет по рекламным местам|
|[site/chart-place](#sitechart-place)|CSV данные для построения графика по рекламным местам|


# Методы по статистике

|Метод|Описание|
|-----|--------|
|[stat/period](#statperiod)|Отчет по динамике|
|[stat/geometry](#statgeometry)|Отчет по геометриям|
|[stat/dsp](#statdsp)|Отчет по DSP (если доступе)|
|[stat/geo](#statgeo)|Отчет по географии|



# Общие методы

|Метод|Описание|
|-----|--------|
|[geometry/list](#geometry/list)|Получение всех геометрий|
|[misc/get-categories](#miscget-categories)|Получение всех категорий|
|[misc/geo-suggest](#miscgeo-suggest)|Автосаджест по гео объектам|
|[misc/geo-collapse](#miscgeo-collapse)|Схлопываение гео объектов|
|[misc/geo-names](#miscgeo-names)|Получение название гео объектов по списку geo_id|
|[misc/geo-countries](#miscgeo-countries)|Получение списка стран|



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