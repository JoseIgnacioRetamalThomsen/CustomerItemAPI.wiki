# Items Test

| #  | Test Description              | Method | Endpoint          | Expected Result             | Pass |
|----|-------------------------------|--------|-------------------|-----------------------------|------|
| 1  | Create item success           | POST   | /items            | 201 Created                      | ✅ |
| 2  | Create missing name           | POST   | /items            | 400 Bad Request              | ✅ |
| 3  | Create wrong field name       | POST   | /items            | 400 Bad Request              | ✅ |
| 4  | Create bad JSON               | POST   | /items            | 400 Bad Request              | ✅ |
| 5  | Create empty body             | POST   | /items            | 400 Bad Request              | ✅ |
| 6  | Get item success              | GET    | /items/1          | 200 OK                       | ✅ |
| 7  | Get invalid id                | GET    | /items/abc        | 400 Bad Request              | ✅ |
| 8  | Get not found                 | GET    | /items/999        | 404 Not Found                | ✅ |
| 9  | Delete success                | DELETE | /items/1          | 200 OK                       | ✅ |
|10  | Delete invalid id             | DELETE | /items/abc        | 400 Bad Request              | ✅ |
|11  | Delete not found              | DELETE | /items/999        | 404 Not Found                | ✅ |
|12  | Patch update name             | PATCH  | /items/3          | 200 OK                       | ✅ |
|13  | Patch missing body            | PATCH  | /items/3          | 200 OK (no change)           | ✅ |
|14  | Get all items                 | GET    | /items            | 200 OK + JSON array          | ✅ |



## Test-1 Create item success
### Request
```
curl -i -X POST http://localhost:8080/items \
     -H "Content-Type: application/json" \
     -d '{
           "name": "Laptop",
           "size": 15,
           "weight": 1200,
           "color": "Silver"
         }'
```
### Response
```
HTTP/1.1 201 Created
Connection: keep-alive
Content-Type: application/json
Content-Length: 69
Date: Thu, 04 Dec 2025 19:46:59 GMT

{"id":1,"name":"Laptop","size":15.0,"weight":1200.0,"color":"Silver"}
```

## Test-2 Create missing name
### Request
```
curl -i -X POST http://localhost:8080/items \
     -H "Content-Type: application/json" \
     -d '{
           "size": 15,
           "weight": 1200,
           "color": "Silver"
         }'
```
### Response
```
HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 61
Date: Thu, 04 Dec 2025 20:23:00 GMT

{"ok":false,"error":"Missing required field: name","id":null}
```

## Test-3 Create wrong field name
### Request
```
curl -i -X POST http://localhost:8080/items \
     -H "Content-Type: application/json" \
     -d '{
           "nameP": "Phone",
           "size": 15,
           "weight": 1200,
           "color": "Silver"
         }'
```
### Response
```
HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 61
Date: Thu, 04 Dec 2025 20:24:35 GMT

{"ok":false,"error":"Missing required field: name","id":null}
```

## Test-4 Create bad json
### Request
```
curl -i -X POST http://localhost:8080/items\
     -H "Content-Type: application/json" \
     -d '{ BAD_JSON }'
```
### Response
```
HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 54
Date: Thu, 04 Dec 2025 20:26:20 GMT

{"ok":false,"error":"Bad format in request","id":null}
```

## Test-5 Create empty body
```
curl -i -X POST http://localhost:8080/items \
     -H "Content-Type: application/json"
```
### Response
```
HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 54
Date: Thu, 04 Dec 2025 20:27:27 GMT

{"ok":false,"error":"Bad format in request","id":null}
```

## Test-6 Get success
### Request
```
curl -i -X GET http://localhost:8080/items/1
```

### Response
```
HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 69
Date: Thu, 04 Dec 2025 20:30:02 GMT

{"id":1,"name":"Laptop","size":15.0,"weight":1200.0,"color":"Silver"}
```

## Test-7 Get invalid id
### Request
```
curl -i -X GET http://localhost:8080/items/abc
```

### Response
```
HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 54
Date: Thu, 04 Dec 2025 20:30:36 GMT

{"ok":false,"error":"Missing or invalid id","id":null}
```

## Test-8 Get not found
### Request
```
curl -i -X GET http://localhost:8080/items/999
```

### Response
```
HTTP/1.1 404 Not Found
Connection: keep-alive
Content-Type: application/json
Content-Length: 48
Date: Thu, 04 Dec 2025 20:31:16 GMT

{"ok":false,"error":"Not found id=999","id":999}
```

## Test-9 Delete
### Request
```
curl -i -X DELETE http://localhost:8080/items/1

```

### Response
```
HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 31
Date: Thu, 04 Dec 2025 20:31:53 GMT

{"ok":true,"error":null,"id":1}
```

## Test-10 Delete invalid id
### Request
```
curl -i -X DELETE http://localhost:8080/items/abc
```

### Response
```
HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 54
Date: Thu, 04 Dec 2025 20:32:30 GMT

{"ok":false,"error":"Missing or invalid id","id":null}
```

## Test-11 Delete not found
### Request
```
curl -i -X DELETE http://localhost:8080/items/999
```

### Response
```
HTTP/1.1 404 Not Found
Connection: keep-alive
Content-Type: application/json
Content-Length: 48
Date: Thu, 04 Dec 2025 20:32:58 GMT

{"ok":false,"error":"Not found id=999","id":999}
```

## Test-12 Patch update name
### Request
```
curl -i -X PATCH http://localhost:8080/items/2 \
     -H "Content-Type: application/json" \
     -d '{
           "name": "PhoneUpdated"
         }'
```

### Response
```
HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 75
Date: Thu, 04 Dec 2025 20:48:45 GMT

{"id":3,"name":"PhoneUpdated","size":15.0,"weight":1200.0,"color":"Silver"}

```
### Check get
```
HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 75
Date: Thu, 04 Dec 2025 20:49:22 GMT

{"id":3,"name":"PhoneUpdated","size":15.0,"weight":1200.0,"color":"Silver"}

```
## Test-13 Patch missing body
### Request
```
curl -i -X PATCH http://localhost:8080/items/2 \
     -H "Content-Type: application/json" \
     -d '{}'

```

### Response
```
HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 75
Date: Thu, 04 Dec 2025 20:50:49 GMT

{"id":3,"name":"PhoneUpdated","size":15.0,"weight":1200.0,"color":"Silver"}
```

## Test-14  Get all
### Request
```
curl -i -X GET http://localhost:8080/items
```

### Response
```
HTTP/1.1 200 OK
Connection: keep-alive
Transfer-Encoding: chunked
Content-Type: application/json
Date: Thu, 04 Dec 2025 20:51:38 GMT

[{"id":3,"name":"PhoneUpdated","size":15.0,"weight":1200.0,"color":"Silver"},{"id":2,"name":"Laptop","size":15.0,"weight":1200.0,"color":"Silver"},{"id":4,"name":"TV","size":15.0,"weight":1200.0,"color":"Silver"}]
```
