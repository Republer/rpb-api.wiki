# site/set-video-imps

Сохранение информации о Video Impression
 
|Параметр|Тип|Описание|
|----|----|----|
|vimp_id|Int|ID Video Impression. `Обязательный при редактировании.`|
|place_id|Int|ID плейса. `Обязательный параметр.`|
|vimp_title|String|Название. `Обязательный при создании Video Impression`|
|vimp_linearity|Enum|Линейность. Варианты: `linear`, `overlay`|
|vimp_startdelay|Int|Задержка перед показом ролика. `Обязательный при создании Video Impression`|
|vimp_durationmin|Int|Минимальная длина рекламного ролика в секундах. `Обязательный при создании Video Impression`|
|vimp_durationmax|Int|Максимальная длина рекламного ролика в секундах. `Обязательный при создании Video Impression`|
|vimp_status|Enum|Статус. Варианты: `active`, `suspended`|
|vimp_pluglink|URL|Заглушка (Ссылка на VAST)|




### Результат
Возвращается ID созданного Video Impression. Название поля: `new_vimp_ids`

