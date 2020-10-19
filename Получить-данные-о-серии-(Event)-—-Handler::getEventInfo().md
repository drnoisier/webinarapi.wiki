## Handler::getEventInfo()

>Получить данные о серии (Event)
>
>Оптимально использовать запрос для получения данных о серии мероприятий или для получения ключа дополнительного поля — additionalFields.

[Полное описание маршрута](https://help.webinar.ru/ru/articles/3149030)

_**getEventInfo(string $event_ID)**_

**Аргументы:**

_**$event_ID**_ — идентификатор серии (мероприятия). Получить его можно с помощью метода Handler::getAllEventsInfo().