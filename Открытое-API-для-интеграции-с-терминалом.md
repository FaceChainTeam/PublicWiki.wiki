## API для интеграции сервисов к терминалу
### Методы API:
|Метод|Описание|
|--|--|
|**POST**|`/api/login` Метод возвращает токен после авторизации email и password |
|Пример Входных параметров в формате Json:| `{	"email": "admin@my.ru",	"password": "tAPbVbCjtYhXfbgrbpQgNsd" }`| 
| Пример:| `http://http://terminal.ovision.co.uk/api/login` |
|Ответ сервера:|`{"success": {"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJsdW1lbi1qd3QiLCJzdWIiOjEsImlhdCI6MTU4MjA1NDAwOCwiZXhwIjoxNTgyMDU3NjA4fQ.qXpM0_5An5JgjhC-lYfXo8StkRq7y8eJoR0ezpI140Y"}}`|
|||
||Все остальные методы должны авторизоваться вышеуказанным токеном в через параметры заголовка ` 'headers' => ['Accept' => 'application / json','Authorization' => 'Bearer'. $accessToken,]`|
|**GET**|`/api/users` Метод возвращает список пользователей|
|Входные параметры:|  `page` - страница результатов (по умолчанию 1),  `limit` - количество записей на странице (по умолчанию 500)|
|Пример:|`http://api.ovision.beget.tech/api/users?page=1&limit=100`|
|Ответ сервера:|```{"sucess": {"data":[{"id":1,"full_name":"Иванов Иван Иванович", "user_type":"employee","company_name":"AlgoTestCompany","visit_purpose":"","active":1},{"id":26, "full_name":"Петров Семен Денисович", "user_type":"employee","company_name":"AlgoTestCompany","visit_purpose":"","active":1}],"page-information":{"current-page":1,"total-pages":1,"per-page":100}}}```|
|||
|**GET**|`/api/user/{id}` Метод возвращает данные пользователя по ID|
|Входные параметры:|`id` (целое число) - ID выбранного пользователя|
|Пример:|`http://api.ovision.beget.tech/api/user/1`|
|Ответ сервера:|```{"sucess": {"id": 1, "full_name": "Иванов Иван Иванович", "active": 1, "cards": [{"name": "Карта 1", "number": 126535}],"photo": "/img/cache/img-45243562.jpg", "phone": "+78934002234"}}```|
|||
|**POST**|`/api/user/add` Метод добавляет нового пользователя|
|Входные параметры:|`{"full_name": string,"phone": string, "cards": [{"name": string, "number": number}], "visit_purpose": string, "company_name": string,"photo": base64, "active": bool}`|
|Ответ сервера:|`{"sucess": {"user_id": integer}}`|
|||
|**POST**|`/api/user/{id}` Обновление пользователя с ID|
|Входные параметры:|`{"full_name": string,"phone": string, "cards": [{"name": string, "number": number}], "visit_purpose": string, "company_name": string,"photo": base64, "active": bool}`|
|Ответ сервера:|`{"sucess": {"user_id": integer}}`|
|||
|**DELETE**|`/api/user/{id}` Метод помечает на удаление пользователя по ID|
|Входные параметры:|`id` (целое число) - ID выбранного пользователя|
|Ответ сервера:|`{"sucess": "Ok"}`|

