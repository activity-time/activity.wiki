В дальнейшем планируем добавить в путь  api и номер борки - "/api/v0.1"
http://localhost:8080/actions/{id} ->
http://localhost:8080/api/v0.1/actions/{id}

Действия:

Поиск действия по id
GET http://localhost:8080/actions/{id}

Поиск всех действий (определяется по фильтру)
GET http://localhost:8080/actions/{фильтр для действий}

Потоки:

Поиск потока по id
GET http://localhost:8080/streams/{id}

Поиск всех потоков
GET http://localhost:8080/streams/
