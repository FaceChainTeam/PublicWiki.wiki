### Инициализация интеграционного модуля
Программа, осуществляющая интеграцию должна реализовать метод `GET` для endpoint `/plugins`
Данный endpoint возвращает список строк, идентифицирующих возможные интеграции, реализуемые программой.
В общем случае, ответ в формате `JSON` должен выглядить как:
```
{
    "status": {"code": 0, "message": "success"},
    "data": ["YourCustomIntegration1", "AnotherCustomIntegration2"]
}
```
Терминал вернет строку-идентификатор выбранной интеграции в поле `target` при попытке инициализации соединения (см. ниже)

### Событийная двухсторонняя интеграция
#### Авторизация
1. Авторизационный токен предоставляется подключаемым сервисом (цифро-символьная строка длиной не менее 10 знаков)
2. Токен добавляется при регистрации нового подключения, терминал отправляет `http` запрос по аресу подключаемого сервиса `/syncSettings` 
```
{ 
    "iid": 1, 
    "target": "YourCustomIntegration1", 
    "terminal_url": "http://192.168.88.163:8080", 
    "sync_key": "dsje876-k879hg-hdj4gh-dsjh45", 
    "action": "init", 
    "enable": "true",
    "version": "2.0",
    "settings": "" 
}
``` 
терминал получает ответ от подключаемого сервиса (интеграции), в `data` задаются форматы и значения полей ввода формы настроек интеграции в терминале:
```
{
    "status": {"code":0, "message": "success"},
    "data": "[{\"name\":\"url\",\"title\":\"Адрес БД АРМ Орион Про\",\"type\":\"text\",\"value\":\"127.0.0.1\\\\SQLSERVER2012\"},{\"name\":\"username\",\"title\":\"Логин\",\"type\":\"text\",\"value\":\"sa\"},{\"name\":\"password\",\"title\":\"Пароль\",\"type\":\"password\",\"value\":\"123456\"}]"
}
``` 
3. Для активации подключения, терминал отправляет аналогичный запрос /syncSettings с настройками (обратите внимание на значение поля `action`):
```
{ 
    "iid": 1, 
    "target": "YourCustomIntegration1", 
    "terminal_url": "http://192.168.88.163:8080", 
    "sync_key": "dsje876-k879hg-hdj4gh-dsjh45", 
    "enable": "true",
    "action": "set", 
    "settings": "[{\"name\":\"url\",\"title\":\"Сервер АРМ Орион Про\",\"type\":\"text\",\"value\":\"127.0.0.1\\\\SQLSERVER2012\"},{\"name\":\"username\",\"title\":\"Логин\",\"type\":\"text\",\"value\":\"sa\"},{\"name\":\"password\",\"title\":\"Пароль\",\"type\":\"password\",\"value\":\"123456\"}]" 
}
``` 
и получает ответ от сервиса:
```
{
    "status": {"code":0, "message": "success"}
}
```
При этом, значение поля `enable` отправляемого в модуль интеграции запроса указывает на статус работы интеграции. В том случае, если оно равно `true`&nbsp;&mdash;  модуль должен начать работу по синхронизации данных, иначе&nbsp;&mdash; остановить синхронизацию.

### Создание токена для подключения к терминалу
Чтобы подключиться к терминалу мы используем 3 основных параметров:
1. secretKey - Секретный ключ (вводится в поле "Секретный ключ" формы терминала, должен совпадать с секретным ключом, используемым программой интеграции)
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
#### Python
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

### методы REST API терминала: [Ссылка на файл yaml](https://github.com/FaceChainTeam/PublicWiki/blob/master/docs/terminalapi.yaml)
### методы REST API подключаемого ресурса: [Ссылка на файл yaml](https://github.com/FaceChainTeam/PublicWiki/blob/master/docs/integratorapi_v3.yaml)

Для просмотра файла API используйте [https://editor.swagger.io/](https://editor.swagger.io/)


## Настройка подключения
* Подключение - адрес и порт интегрируемого ресурса
* Секретный ключ - создается на стороне интегрируемого ресурса и в дальнейшем используется для шифрования и расшифрования сообщений. (только источник и приемник знают его)
* Тип интеграции  - облако

![](https://github.com/FaceChainTeam/PublicWiki/blob/master/img/integration.png)

