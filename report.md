# Отчет по ДЗ 5

Я нарешал на **10 баллов**

## 4. Готовый инструмент на localhost

- `initialize`: <br>
```bash
curl -i http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{
            "jsonrpc": "2.0",
            "method": "initialize",
            "params": {
                "protocolVersion": "2025-11-25",
                "capabilities": {},
                "clientInfo": {
                "name": "manual-client",
                "version": "1.0"
                }
            },
            "id": 1
        }'
```
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:30:04 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```
- `notifications/initialized`: моя команда и HTTP-статус <br>
```bash
curl -i http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{
        "jsonrpc": "2.0",
        "method": "notifications/initialized"
        }'
```
```http
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 12:33:47 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
- `tools/list`: моя команда и ответ <br>
```bash
curl -i http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{
        "jsonrpc": "2.0",
        "method": "tools/list",
        "id": 2
        }'
```
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:34:53 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```
- `tools/call`: моя команда и ответ
```bash
curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
        "jsonrpc": "2.0",
        "method": "tools/call",
        "params": {
            "name": "ping",
            "arguments": {}
        },
        "id": 3
        }'
```
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:36:55 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы: <br>
на properties, оно пусто, следственно ничего не принимает, поэтому аргументы не передавал.

## 6. Поиск аудитории на localhost

- Вывод тестов:
```bash
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```
- Список инструментов после регистрации поиска:
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:04:20 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```
- Мои вызовы для `orbit` и `ORBIT` и оба результата:
```bash
curl -i http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "orbit"
      }
    },
    "id": 3
  }'
```
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:05:11 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

```bash
curl -i http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "ORBIT"
      }
    },
    "id": 3
  }'
```
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:05:43 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
```bash
sudo docker build -t hw5-mcp-server .
sudo docker run -d --name hw5-mcp-server -p 127.0.0.1:8000:8000 hw5-mcp-server
```
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:
```
CONTAINER ID   IMAGE            COMMAND                  CREATED         STATUS         PORTS                      NAMES
df7280ae41d7   hw5-mcp-server   "python server.py --…"   5 minutes ago   Up 5 minutes   127.0.0.1:8000->8000/tcp   hw5-mcp-server
```
```http
student@hw5-vm:~/starter$ curl -i http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-03-26" \
  --data '{
        "jsonrpc": "2.0",
        "method": "tools/list",
        "id": 2
        }'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:44:33 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```
```bash
student@hw5-vm:~/starter$ curl -i http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-03-26" \
  --data '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "orbit"
      }
    },
    "id": 3
  }'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:45:53 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```
```bash
student@hw5-vm:~/starter$ curl -i http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-03-26" \
  --data '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "ORBIT"
      }
    },
    "id": 3
  }'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:46:20 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```
## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов): <br>
Visual Studio Code (GitHub Copilot, режим Agent). <br>
Способ подключения: HTTP через SSH-туннель.
Адрес MCP-сервера в конфигурации клиента:
http://127.0.0.1:18000/mcp

SSH-туннель:
ssh -N -L 127.0.0.1:18000:127.0.0.1:8000 student@51.250.2.126
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

![result](image.png)

![result2](image-1.png)