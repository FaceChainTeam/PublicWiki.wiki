## API для интеграции сервисов к терминалу
### Методы API:
|Метод|Описание|
|--|--|
|**GET**|`/api/users` Метод возвращяет список пользователей|
|Входные параметры:|  `page` - страница результатов (по умолчанию 1),  `limit` - количество записей на странице (по умолчанию 500)|
|Пример:|`http://192.168.88.100:7070/api/users?page=1&limit=100`|
|Ответ сервера:|```{"status": "success", "results": {"users":[{"id":1,"full_name":"Иванов Иван Иванович", "user_type":"employee","company_name":"AlgoTestCompany","visit_purpose":"","active":1},{"id":26, "full_name":"Петров СеменДенисович", "user_type":"employee","company_name":"AlgoTestCompany","visit_purpose":"","active":1}],"page-information":{"current-page":1,"total-pages":1,"per-page":100}}}```|
|||
|**GET**|`/api/user/{id}` Метод возвращяет пользователя по ID|
|Входные параметры:|`id` (целое число) - ID выбранного пользователя|
|Пример:|`http://192.168.88.100:7070/api/user/1`|
|Ответ сервера:|```{"status": "success","result": {"id": 1, "last_name": "Иванов", "first_name": "Иван", "sec_name": "Иванович", "active": 1, "cards": [{"name": "Карта 1", "number": 126535}],"photo": "/img/cache/img-45243562.jpg", "phone": "+78934002234"}}```|
|||
|**POST**|`/api/user/add` Метод добавляет нового пользователя|
|Входные параметры:|`{"first_name": string, "last_name": string, "sec_name": string,"phone": string, "cards": [{"name": string, "number": number}], "visit_purpose": string, "company_name": string,"photo": base64, "active": bool}`|
|Ответ сервера:|`{"status": "succes", "retult": {"userId": integer}}`|
|||
|**POST**|`/api/user/{id}` Обновление пользователя с ID|
|Входные параметры:|`{"first_name": string, "last_name": string, "sec_name": string,"phone": string, "cards": [{"name": string, "number": number}], "visit_purpose": string, "company_name": string,"photo": base64, "active": bool}`|
|Ответ сервера:|`{"status": "succes", "retult": {"userId": integer}}`|
|||
|**DELETE**|`/api/user/{id}` Метод помечает на удаление пользователя по ID|
|Входные параметры:|`id` (целое число) - ID выбранного пользователя|
|Ответ сервера:|`{"status": "succes", "error": ""}`|

