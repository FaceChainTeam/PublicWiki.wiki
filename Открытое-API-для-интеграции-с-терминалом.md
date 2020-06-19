### Событийная двухсторонняя интеграция
#### Авторизация
1. Авторизационный токен предоставляется подключаемым сервисом (цифро-символьная строка длиной не менее 10 знаков)
2. Токен добавляется при регистрации нового подключения, терминал отправляет http запрос по аресу подключаемого сервиса /syncSetings 
```
{ "iid": 1, "terminal_url": "http://192.168.88.163:8080", "sync_key": "dsje876-k879hg-hdj4gh-dsjh45", "action": "init", "settings": "" }
``` 
получаем ответ от подключаемого сервиса:
```
{
    "status": "success",
    "message": "",
    "result": "[{\"name\":\"url\",\"title\":\"Сервер АРМ Орион Про\",\"type\":\"text\",\"value\":\"127.0.0.1\\\\SQLSERVER2012\"},{\"name\":\"username\",\"title\":\"Логин\",\"type\":\"text\",\"value\":\"sa\"},{\"name\":\"password\",\"title\":\"Пароль\",\"type\":\"password\",\"value\":\"123456\"}]"
}
``` 
3. Для активации подключения - отправляем аналогичный запрос /syncSetings с настройками:
```
{ "iid": 1, "terminal_url": "http://192.168.88.163:8080", "sync_key": "dsje876-k879hg-hdj4gh-dsjh45", "action": "set", "settings": "[{\"name\":\"url\",\"title\":\"Сервер АРМ Орион Про\",\"type\":\"text\",\"value\":\"127.0.0.1\\\\SQLSERVER2012\"},{\"name\":\"username\",\"title\":\"Логин\",\"type\":\"text\",\"value\":\"sa\"},{\"name\":\"password\",\"title\":\"Пароль\",\"type\":\"password\",\"value\":\"123456\"}]" }
``` 
получаем ответ от сервиса:
```
{
    "status": "success"
}
```
### Создание Bearer токена для подключения к терминалу
Чтобы подключиться к терминалу мы используем 3 основных параметров:
1. Токен авторизации (key)
2. SyncKey - динамический ключ авторизации, изменяется и передается каждый раз в http запросе /syncSetings
3. IID - ID интеграции в ПО "Терминал" O.Vision (передается каждый раз в заголовке запроса)
Смысл авторизации следующий: Терминал генерирует уникальный SyncKey строку, отправляет его и IID в запросе на подключаемый сервис в запросе, а тот создает  Bearer token из SyncKey Шифрованием SHA256 используя токен авторизации.

Пример на языке golang:
```
...
token := jwt.NewWithClaims(jwt.SigningMethodHS256, jwt.MapClaims{
   "synckey": config.SyncKey,
})
tokenString, err := token.SignedString([]byte(key))

ctx.Header("Content-Type", "application/json")
ctx.Header("Authorization", "Bearer "+tokenString)
ctx.Header("IID", config.IID)
```    
  

### методы REST API:
|Метод|Описание|
|--|--|
|**POST**|`/api/auth/create` Метод регистрирует нового администратора или охранника|
|Входные параметры:|  `username` - Login пользователя,  `password` - пароль, `first_name` - Имя, `last_name` - Фамилия, `middle_name` - отчество |
|Ответ сервера:|`{"first_name": "Иван", "last_name": "Иванов", "middle_name": "", "type_user": "admin", "data": {}, "photo": ""}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**POST**|`/api/auth/login` Метод авторизирует сервис|
|Входные параметры:|  `{"username": "<login>", "password": "пароль"}`|
|Ответ сервера:|`{"status": "success"}` возвращается заголовок `Authorization: Bearer <token>`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**GET**|`/api/auth/refresh` Метод обновляет сессию 1 раз в 30 минут|
|Входные параметры:|  `Authorization: Bearer <token>`|
|Ответ сервера:|`{"status": "success"}` возвращается новый заголовок `Authorization: Bearer <token>`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**GET**|`/api/auth/user` Метод получает авторизованного пользователя|
|Входные параметры:|  `Authorization: Bearer <token>`|
|Ответ сервера:|`{"data": {"id": 1, "first_name": "Admin", "last_name": "", "middle_name": "", "phone": "", "type_user": "admin", "blocked": false, "blacklisted": false, "photo": "", "data":{}, "created_at": nil, "updated_at": nil, "deleted_at": nil}}` |
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|`|
|||
|**GET**|`/api/users` Метод возвращяет список зарегистрированных пользователей|
|Входные параметры:|  `page` - страница результатов (по умолчанию 1), `limit` - число записей на странице (по умолчанию 30)|
|Ответ сервера:|`{"page-information":{"current-page":1,"total-pages":10,"per-page":1000},"data":[{"id":1,"blocked":false,"first_name":"Иван", "last_name": "Иванов", "middle_name": "Иванович", "type_user": "guest",    "blocklistd": false, "phone": "+700000000", "data": {}, "created_at": "2020-04-01 16:05:34", "updated_at": "2020-04-01 16:05:34", "deleted_at": nil=}]}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**GET**|`/api/user/1` Метод запрашивает пользоватедя с ID 1|
|Ответ сервера:|`{ "status": "success", "data": {"id": 1, "first_name": "Admin", "last_name": "", "middle_name": "", "phone": "", "type_user": "admin", "blocked": false, "blacklisted": false,  "subdivisions": [{ id: 2, name: "o.vision/Отдел продаж"}],"photo": "", "data":{}, "created_at": nil, "updated_at": nil, "deleted_at": nil}}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**POST**|`/api/user/add` Метод добавляет нового пользоватедя|
|Входные параметры:|`{"first_name": "Иван", "last_name": "Иванов", "middle_name": "", "type_user": "admin", "data": {}, "photo": ""}`|
|Ответ сервера:|`{"id": 1, "first_name": "Admin", "last_name": "", "middle_name": "", "phone": "", "type_user": "admin", "blocked": false, "blacklisted": false, "subdivisions": [2] "photo": "", "data":{}, "created_at": nil, "updated_at": nil, "deleted_at": nil}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**POST**|`/api/user/1` Метод редактирует пользоватедя с ID 1 |
|Входные параметры:|`{"first_name": "Иван", "last_name": "Иванов", "middle_name": "", "type_user": "admin", "data": {}, "photo": ""}`|
|Ответ сервера:|`{"id": 1, "first_name": "Admin", "last_name": "", "middle_name": "", "phone": "", "type_user": "admin", "blocked": false, "blacklisted": false, "photo": "", "data":{}, "created_at": nil, "updated_at": nil, "deleted_at": nil}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**DELETE**|`/api/user/1` Метод удаляет пользоватедя с ID 1 |
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**PUT**|`/api/user/1/blocked` Метод блокирует пользоватедя с ID 1 |
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**PUT**|`/api/user/1/unblocked` Метод разблокирует пользоватедя с ID 1 |
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**PUT**|`/api/user/1/blacklisted` Метод помещает пользователя  с ID 1 в черный список |
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**PUT**|`/api/user/1/unblacklisted` Метод убрает пользователя  с ID 1 из черного списка |
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
||**Зональность**|
|**GET**|`/api/zones` Метод возвращяет список зон устройств|
|Входные параметры:|  `page` - страница результатов (по умолчанию 1), `limit` - число записей на странице (по умолчанию 30)|
|Ответ сервера:|`{"count": 1,"items":[{"id":1,"name":"Главный вход","parent_id": nil }]}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**GET**|`/api/zone/1` Метод запрашивает Зону с ID 1|
|Ответ сервера:|`{"id":1,"name":"Главный вход","parent_id": nil }`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**POST**|`/api/zone/add` Метод добавляет новую зону|
|Входные параметры:|`{"name":"Второй этаж","parent_id": 1 }`|
|Ответ сервера:|`{"id": 2, "name":"Второй этаж","parent_id": 1}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**POST**|`/api/zone/1` Метод редактирует зону с ID 1 |
|Входные параметры:|`{"name":"Главный вход - зона 1","parent_id": nil }`|
|Ответ сервера:|`{"id":1,"name":"Главный вход - зона 1","parent_id": nil}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**DELETE**|`/api/zone/2` Метод удаляет зону с ID 2 |
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
||**Карточки**|
|**GET**|`/api/cards/{uid}` Метод возвращяет список карточек пользователя `uid (int)`|
|Ответ сервера:|`{"count": 1,"items":[{"id":1,"name":"Карточка","users_id": 2, "serial": "", "number": "", "full_number": 12387542, "expire_date": nil, "active": true }]}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**GET**|`/api/card/1` Метод запрашивает карточку с ID 1|
|Ответ сервера:|`{"id":1,"name":"Карточка","users_id": 2, "serial": "", "number": "", "full_number": 12387542, "expire_date": nil, "active": true }`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**POST**|`/api/card/add` Метод добавляет новую карту|
|Входные параметры:|`{"name":"Карточка","users_id": 2, "serial": "", "number": "", "full_number": 12387542, "expire_date": nil, "active": true }`|
|Ответ сервера:|`{"id": 2, "name":"Карточка","users_id": 2, "serial": "", "number": "", "full_number": 12387542, "expire_date": nil, "active": true }}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**POST**|`/api/card/1` Метод редактирует карту с ID 1 |
|Входные параметры:|`{"id":1,"name":"Карточка 2","users_id": 2, "serial": "", "number": "", "full_number": 12387542, "expire_date": nil, "active": true }`|
|Ответ сервера:|`{"id":1,"name":"Карточка 2","users_id": 2, "serial": "", "number": "", "full_number": 12387542, "expire_date": nil, "active": true }`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**DELETE**|`/api/card/2` Метод удаляет карту с ID 2 |
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
||**Визиты**|
|**GET**|`/api/visitors?latestvisit=1587588178` Метод возвращает список визитов от последней временной метки|
|Ответ сервера:|`{"status": "success","data": [{"users_id": 3,"Photo": "user_8f4614b0881be4323c994fd3ee3b547a.png","full_name": "Сергей Щелконогов","blacklist": false, "blocked": false,"type_user": "guest", "data": "{ \"temperature\": 36.6, \"zone\": \"Ovision Office\" }", "organization": [{ "id": 2, "name": "Company/Subvision"}], "purpose": "exit", "CreatedAt": "2020-04-22T20:42:58.623409Z"}],"latestvisit": 1587588179 }`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
||**Подразделения**|
|**GET**|`/api/subdivisions` Метод возвращает дерево подразделений|
|Ответ сервера:|`{"status": "success", "data":[{"id":1,"name":"o.vision","childs":[{"id":2,"name":"Отдел софта","childs":[]}]}]}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|