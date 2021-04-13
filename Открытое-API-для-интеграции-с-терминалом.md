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

### методы REST API со стороны терминала: [Ссылка на файл yaml](https://github.com/FaceChainTeam/PublicWiki/blob/master/docs/terminalapi.yaml)
### Методы REST API со стороны интегратора: [Ссылка на файл yaml](https://github.com/FaceChainTeam/PublicWiki/blob/master/docs/integratorapi.yaml)
Для просмотра файла API используйте [https://editor.swagger.io/](https://editor.swagger.io/)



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

## Настройка подключения
* Подключение - адрес и порт интегрируемого ресурса
* Секретный ключ - создается на стороне интегрируемого ресурса и в дальнейшем используется для шифрования и расшифрования сообщений. (только источник и приемник знают его)
* Тип интеграции  - облако

![](https://github.com/FaceChainTeam/PublicWiki/blob/master/img/integration.png)

