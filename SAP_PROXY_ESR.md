# Как прикинуться что ты сервер ESR для абапа?

1. Настраиваем в карлутке get("/rep") для пинга из SM59, get("/rep/{etc}") для слушания HMI-запросов и выдачи ответов
2. Абоп шлёт:

`GET /rep/applcomp/ext service=APPLCOMP&method=release */*`  узнать уровень пиая

`GET /rep/query/ext service=QUERY&method=GENERIC&body=QUERY_REQUEST_XML&release=3.0 text/html`  получить объекты ESR

## /rep/applcomp/ext


