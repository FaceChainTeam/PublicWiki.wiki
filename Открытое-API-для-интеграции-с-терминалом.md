### Событийная двухсторонняя интеграция
#### Авторизация
1. Авторизационный токен предоставляется подключаемым сервисом (цифро-символьная строка длиной не менее 10 знаков)
2. Токен добавляется при регистрации нового подключения, терминал отправляет http запрос по аресу подключаемого сервиса /syncSettings 
```
{ 
    "iid": 1, 
    "terminal_url": "http://192.168.88.163:8080", 
    "sync_key": "dsje876-k879hg-hdj4gh-dsjh45", 
    "action": "init", 
    "settings": "" 
}
``` 
получаем ответ от подключаемого сервиса:
```
{
    "status": "success",
    "message": "",
    "result": "[{\"name\":\"url\",\"title\":\"Сервер АРМ Орион Про\",\"type\":\"text\",\"value\":\"127.0.0.1\\\\SQLSERVER2012\"},{\"name\":\"username\",\"title\":\"Логин\",\"type\":\"text\",\"value\":\"sa\"},{\"name\":\"password\",\"title\":\"Пароль\",\"type\":\"password\",\"value\":\"123456\"}]"
}
``` 
3. Для активации подключения - отправляем аналогичный запрос /syncSettings с настройками:
```
{ 
    "iid": 1, 
    "terminal_url": "http://192.168.88.163:8080", 
    "sync_key": "dsje876-k879hg-hdj4gh-dsjh45", 
    "action": "set", 
    "settings": "[{\"name\":\"url\",\"title\":\"Сервер АРМ Орион Про\",\"type\":\"text\",\"value\":\"127.0.0.1\\\\SQLSERVER2012\"},{\"name\":\"username\",\"title\":\"Логин\",\"type\":\"text\",\"value\":\"sa\"},{\"name\":\"password\",\"title\":\"Пароль\",\"type\":\"password\",\"value\":\"123456\"}]" 
}
``` 
получаем ответ от сервиса:
```
{
    "status": "success"
}
```
### Создание токена для подключения к терминалу
Чтобы подключиться к терминалу мы используем 3 основных параметров:
1. secretKey - Секретный ключ
2. syncKey - динамический ключ авторизации, уникальная строка ключа каждый раз создается в "терминале" при синхронизации и передается в http запросе /syncSettings
3. IID - ID интеграции в ПО "Терминал" O.Vision (передается каждый раз в заголовке запроса)
Смысл авторизации следующий: Терминал генерирует уникальный SyncKey строку, отправляет его и IID в запросе на подключаемый сервис в запросе, а тот создает  Token из SyncKey шифрованием SHA256 используя секретный ключ.

#### Пример на языке golang:
```
func CreateTokenMAC(data, key string) string {
	h := hmac.New(sha256.New, []byte(key))

	// Write Data to it
	h.Write([]byte(data))

	// Get result and encode as hexadecimal string
	sha := hex.EncodeToString(h.Sum(nil))
	return sha
}

...
secretKey := .... // строка секретного ключа
syncKey := .... // UID строка 
tokenString := CreateTokenMAC(syncKey, secretKey)
IID := .... // ID интеграции в "Терминал"

ctx.Header("Content-Type", "application/json")
ctx.Header("Token", tokenString)
ctx.Header("IID", IID)
```    
#### PHP
```
$token = hash_hmac('sha256', $syncKey, $secretKey);
$headers = ["Token" => $token, "IID" => $iid, "Content-Type" => "application/json" ];  
```
#### Pyton
```
import hmac
import hashlib
secret_key = bytes("NhqPtmdSJYdKjVHjA7PZj4Mge3R5YNiP1e3UZjInClVN65XAbvqqM6A7H5fATj0j", "utf-8")
synKey = "PtmdSJYdK-jVHjA7PZj-4Mge3R-5YNiP1e-3UZjInCl6"
token = hmac.new(secret_key, synKey, hashlib.sha256).hexdigest()
iid = ... //ID интеграции
headers = {"Token": token, "IID": iid, "Content-Type": "application/json" }
```

#### JS
```
let token = crypto.createHmac('sha256', {!! YOUR_SECRET_KEY !!} )
            .update({!! SYNC_KEY_YOU_GOT_FROM 2 STEP !!})
            .digest('hex')

headers: {
            'Token':  token,
            'IID': settings.iid,
            'Content-Type': 'application/json'
         }
```

### методы REST API:
|Метод|Описание|
|--|--|
|**GET**|`/api/users` Метод возвращает список зарегистрированных пользователей|
|Входные параметры:|  `page` - страница результатов (по умолчанию 1), `limit` - число записей на странице (по умолчанию 30)|
|Ответ сервера:|`{"pagination":{"current_page":1,"total":10,"per_page":1000},"data":[{"id":1, "external_id": "","blocked":false,"first_name":"Иван", "last_name": "Иванов", "middle_name": "Иванович", "type_user": "guest", "blocked": false,   "blocklisted": false, "phone": "700000000", "data": {}, "created_at": "2020-04-01 16:05:34", "updated_at": "2020-04-01 16:05:34", "deleted_at": nil=}]}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**GET**|`/api/users/ids` Метод возвращает список users_id и external_id|
|Входные параметры:|  `page` - страница результатов (по умолчанию 1), `limit` - число записей на странице (по умолчанию 10000)|
|Ответ сервера:|`{"pagination":{"current_page":1,"total":10,"per_page":1000},"data":[{"users_id":2,"external_id": "1"},{"users_id":3,"external_id": "2", "last_updated": "2020-12-17 14:22:37"}]}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**GET**|`/api/user/1` Метод запрашивает пользователя с ID 1|
|Ответ сервера:|`{ "status": "success", "data": {"id": 1, "external_id":"", "first_name": "Admin", "last_name": "", "middle_name": "", "phone": "70000000000", "type_user": "admin", "blocked": false, "blacklisted": false,"photo": "", "data":{},"subdivisions": [{ id: 2, name: "o.vision/Отдел продаж"}], "cards": [{"name": "card1", "number": "123456"}], "deleted": false}}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**GET**|`/api/user/ext/1` Метод запрашивает пользователя с externalID 1|
|Ответ сервера:|`{ "status": "success", "data": {"id": 1, "first_name": "Имя", "last_name": "Фамилия", "middle_name": "Отчество", "phone": "", "type_user": "employee", "blocked": false, "blacklisted": false, "photo": "имя_фото.jpg", "data":{}, "subdivisions": [{ id: 2, name: "o.vision/Отдел продаж","access": "<строка JSON доступ по времени>"}], "cards": [{"name": "card1", "number": "123456"}], "deleted": false}}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**GET**|`/api/user/ext/1/check` Метод проверяет пользователя с externalID 1|
|Ответ сервера:|`{ "status": "success", "result": 6 }` возвращает 0 если не найден ID пользователя |
|||
|**POST**|`/api/user/add` Метод добавляет нового пользователя (PhotoEncrypted - фото в формате base64, photo_url - url фото)|
|Входные параметры:|`{"external_id": "1","first_name": "Иван", "last_name": "Иванов", "middle_name": "", "type_user": "employee", "data": {}, "photo_url": "", "photo_encrypted": "<base64>", "subdivisions": [1, 2], "access": [{ id: 2, name: "o.vision/Отдел продаж","access": "<строка JSON доступ по времени>"}], "cards": [{"name": "card1", "number": "123456"}]}`|
|Ответ сервера:|`{"status":"success", "data": {"id": 1, "external_id": "1", "first_name": "Admin", "last_name": "", "middle_name": "", "phone": "", "type_user": "employee", "blocked": false, "blacklisted": false, "photo": "имя_фото.jpg", "data":{}, "created_at": nil, "updated_at": nil, "deleted_at": nil}}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}` type_user - тип пользователя (guest или employee по умолчанию guest)|
|||
|**PUT**|`/api/user/1` Метод редактирует пользователя с ID 1 |
|Входные параметры:|`{"external_id": "1", "first_name": "Иван", "last_name": "Иванов", "middle_name": "", "type_user": "admin", "data": {}, "photo_url": "", "photo_encrypted": "","subdivisions": [1, 2], "cards": [{"name": "card1", "number": "123456"}]}`|
|Ответ сервера:|`{"status":"success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**PUT**|`/api/user/ext/1` Метод редактирует пользователя с externalID 1 |
|Входные параметры:|`{"external_id": "1", "first_name": "Иван", "last_name": "Иванов", "middle_name": "", "type_user": "admin", "data": {}, "photo_url": "", "photo_encrypted": "", "subdivisions": [1, 2], "cards": [{"name": "card1", "number": "123456"}]}`|
|Ответ сервера:|`{"status":"success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**DELETE**|`/api/user/1` Метод удаляет пользователя с ID 1 |
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**DELETE**|`/api/user/ext/1` Метод удаляет пользователя с externalID 1 |
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
||**Подразделения**|
|**GET**|`/api/subdivisions` Метод возвращает дерево подразделений|
|Ответ сервера:|`{"status": "success", "data":[{"id":1,"name":"o.vision","childs":[{"id":2,"name":"Отдел софта","childs":[]}]}]}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**GET**|`/api/subdivisions/ids` Метод возвращает список subdivisions_id и external_id|
|Входные параметры:|  `page` - страница результатов (по умолчанию 1), `limit` - число записей на странице (по умолчанию 10000)|
|Ответ сервера:|`{"pagination":{"current_page":1,"total":10,"per_page":1000},"data":[{"subdivisions_id":2,"external_id": "1"},{"users_id":3,"external_id": "2"}]}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**GET**|`/api/subdivision/1` Метод запрашивает подразделение с ID 1|
|Ответ сервера:|`{ "status": "success", "data": {"id": 1, "parent_id": "", "name": "Company", "zones_id": "1", "schedules_id": "", "created_at": nil }}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**GET**|`/api/subdivision/ext/1` Метод запрашивает подразделение с externalID 1|
|Ответ сервера:|`{ "status": "success", "data": {"id": 1, "parent_id": "", "name": "Company", "zones_id": "1", "schedules_id": "", "created_at": nil }}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**GET**|`/api/subdivision/ext/1/check` Метод проверяет пользователя с externalID 1|
|Ответ сервера:|`{ "status": "success", "result": 14 }` возвращает 0 если не найден ID подразделения |
|||
|**POST**|`/api/subdivision/add` Метод добавляет новое подразделение (parent_id - внутренний ID родителя)|
|Входные параметры:|`{"external_id": "1","parent_id": "","name": "Company", "zones_id": "1", "schedules_id": "" }`|
|Ответ сервера:|`{ "status": "success", "data": {"id": 1, "external_id": "1", "parent_id": "", "name": "Company", "zones_id": "1", "schedules_id": "", "created_at": nil }}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**PUT**|`/api/subdivision/1` Метод редактирует подразделение с ID 1 (parent_id - внутренний ID родителя)|
|Входные параметры:|`{"external_id": "1", "parent_id": "", "name": "Company", "zones_id": "1", "schedules_id": "" }`|
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**PUT**|`/api/subdivision/ext/1` Метод редактирует подразделение с externalID 1 (parent_id - внутренний ID родителя)|
|Входные параметры:|`{"external_id": "1", "parent_id": "","name": "Company", "zones_id": "1", "schedules_id": "" }`|
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**DELETE**|`/api/subdivision/1` Метод удаляет подразделение с ID 1 |
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**DELETE**|`/api/subdivision/ext/1` Метод удаляет подразделение с externalID 1 |
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**PUT**|`/api/subdivision/ext/1/adduser` Метод добавляет пользователя в подразделение с externalID 1 |
|Входные параметры:|`{"ext_user_id": "100" }`|
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**PUT**|`/api/subdivision/ext/1/deluser` Метод удаляет пользователя из подразделение с externalID 1 |
|Входные параметры:|`{"ext_user_id": "100" }`|
|Ответ сервера:|`{"status": "success"}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||

||**События**|
|**GET**|`/api/getEvents?latestid=1238&event=visit_add&page=1&limit=20` Метод возвращает список всех событий от последней временной метки (`visit_add` - получить проходы, `user_add` - добавленного пользователя, `user_upd` - обновление пользователя, `user_del` - удаление пользователя, `subdivision_add` - добавлено подразделение, `subdivision_upd` - изменено подразделение, `subdivision_del` - удалено подразделение, без фильтра - выводит все события. Доступны несколько фильтров одновременно: `&event=user_add,user_upd,user_del` без пробелов)|
|Ответ сервера:|`{"data": [{"id": 3,"integration": 1,"event": "visit_add","metadata": "{ \"users_id\": 4, "data": \{ \"temperature\": 37.5, \"zona\": \"Главный вход\" \}\", \"purpose\": \"exit\"}", "created_at": "2020-04-22T20:42:58.623409Z"}],"latesttime": 1587588179, "latestid": 124, "pagination": {"current_page":1,"total":10,"per_page":20}}`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|


### Запросы, которые отправляет "Terminal" на интегрированное устройство (требуется реализовать на интегрируемом устройстве):
|Метод|Описание|
|--|--|
|**POST**|`/syncSettings` Метод передает запрос 2 раза, 1. - инициализация соединения, 2. - передача ключа синхронизации и запуск интеграции при значении enable=true |
|Входные параметры инициализации:|  `{"iid": 1, "terminal_url": "http://192.168.1.36:8080", "sync_key": "1c36f982-a86a-4fa5-ae08-cf5a84b05108", "action": "init", "enable": false, "settings": "[]"}`  iid номер интеграции в Terminal|
|Ответ сервера:|`{ "status": "success", "message": "","result": "[{\"name\":\"url\",\"title\":\"Сервер АРМ Орион Про\",\"type\":\"text\",\"value\":\"127.0.0.1\\\\SQLSERVER2012\"},{\"name\":\"username\",\"title\":\"Логин\",\"type\":\"text\",\"value\":\"sa\"},{\"name\":\"password\",\"title\":\"Пароль\",\"type\":\"password\",\"value\":\"123456\"}]" }`|
|Входные параметры запуска:|  `{"iid":80, "terminal_url":"http://192.168.1.114:8080", "sync_key":"920bbaf8-5437-4faa-a7ad-fecf964eeb71", "action":"set", "settings":"[ { \"name\":\"url\", \"title\":\"Сервер облачной синхронизации\", \"type\":\"text\", \"value\":\"127.0.0.1\" }, { \"name\":\"port\", \"title\":\"Порт сервера облачной синхронизации\", \"type\":\"text\", \"value\":\"8080\" }, { \"name\":\"syncUserName\", \"title\":\"Логин\", \"type\":\"text\", \"value\":\"company\" }, { \"name\":\"syncPassword\", \"title\":\"Пароль\", \"type\":\"password\", \"value\":\"123456\" } ]" }`  iid номер интеграции в Terminal|
|Ответ сервера:|`{ "status": "success" }`| 
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|
|||
|**POST**|`/syncEvent` Запрос передает интегрируемому устройству информацию о событии|
|Входные параметры:|  `{"id": 3,"integration": 1,"event": "visit_add","metadata": "{ \"users_id\": 4, "data": \{ \"temperature\": 37.5, \"zona\": \"Главный вход\" \}\", \"purpose\": \"exit\"}", "synckey": "1c36f982-a86a-4fa5-ae08-cf5a44b0510a","created_at": "2020-04-22T20:42:58.623409Z"}`|
|Входные параметры добавления пользователя:|  `{"id": 3,"integration": 1,"event": "user_add","metadata": "{ \"id\": 3, \"external_id\": "2345" }", "created_at": "2020-04-22T20:42:58.623409Z"}`|
|Входные параметры изменение пользователя:|  `{"id": 3,"integration": 1,"event": "user_upd","metadata": "{ \"id\": 3, \"external_id\": "2345" }", "created_at": "2020-04-22T20:42:58.623409Z"}`|
|Входные параметры удаление пользователя:|  `{"id": 3,"integration": 1,"event": "user_del","metadata": "{ \"id\": 3, \"external_id\": "2345" }", "created_at": "2020-04-22T20:42:58.623409Z"}`|
|Ответ сервера:|`{ "status": "success" }`|
|Ответ ошибки: |`{"success": false, "message": "<сообщение об ошибке>"}`|


