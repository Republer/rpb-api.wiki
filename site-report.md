# site/report

Отчет по списку сайтов.  
Подробная информация о построении отчетов описана в на странице [Отчеты](/Republer/rpb-api/wiki/report).

Допустимые колонки для фильтрации:

|Колонка|Тип|Описание|
|-----|----|----|
|dt|Datetime|Дата для статистики|
|site_url|String|URL сайта|
|site_name|String|Название сайта|
|site_regdate|Datetime|Дата регистрации сайта|
|site_status|Enum|Статус сайта - 'active','moderation','suspended','declined','archive','banned','deleted'|