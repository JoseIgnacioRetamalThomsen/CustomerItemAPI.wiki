# TEST Customers
| #  | Test Description                | Method | Endpoint             | Expected Result       | Pass |
|----|---------------------------------|--------|--------------------|--------------------|------|
| 1  | Add new Customer Success        | POST   | /customers          | 200 OK              | ✅   |
| 2  | Create missing name (optional) | POST   | /customers          | 200 OK              | ✅   |
| 3  | Create wrong field name         | POST   | /customers          | 200 OK              | ✅   |
| 4  | Create bad JSON                 | POST   | /customers          | 400 Bad Request     | ✅   |
| 5  | Create empty body               | POST   | /customers          | 400 Bad Request     | ✅   |
| 6  | Get customer success            | GET    | /customers/6        | 200 OK              | ✅   |
| 7  | Get invalid id                  | GET    | /customers/abc      | 400 Bad Request     | ✅   |
| 8  | Get not found                   | GET    | /customers/999      | 404 Not Found       | ✅   |
| 9  | Delete success                  | DELETE | /customers/1        | 200 OK              | ✅   |
| 10 | Delete invalid id               | DELETE | /customers/abc      | 400 Bad Request     | ✅   |
| 11 | Delete not found                | DELETE | /customers/999      | 404 Not Found       | ✅   |
| 12 | Patch update name               | PATCH  | /customers/6        | 200 OK              | ✅   |
| 13 | Patch missing body              | PATCH  | /customers/6        | 200 OK              | ✅   |
| 14 | Patch not found                 | PATCH  | /customers/999      | 404 Not Found       | ✅   |
| 15 | Create fail — missing email     | POST   | /customers          | 400 Bad Request     | ✅   |
| 16 | Get all customers               | GET    | /customers          | 200 OK              | ✅   |



## Test-1 Add new Customer Success

### Request
 ```
curl -i -X POST http://localhost:8080/customers \
     -H "Content-Type: application/json" \
     -d '{
           "name": "Alice",
           "lastName": "Smith",
           "gender": "F",
           "email": "alice@example.com"
         }'
```

### Response
```
HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 83
Date: Thu, 04 Dec 2025 19:43:05 GMT

{"id":2,"name":"Alice","lastName":"Smith","gender":"F","email":"alice@example.com"}
```

## Test-2 Create missing name

### Request
```
curl -i -X POST http://localhost:8080/customers \
     -H "Content-Type: application/json" \
     -d '{
           "lastName": "manazano",
           "gender": "F",
           "email": "manzano@example.com"
         }'

```

### Response
```
HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 85
Date: Thu, 04 Dec 2025 20:02:10 GMT

{"id":3,"name":null,"lastName":"manazano","gender":"F","email":"manzano@example.com"}
```

## Test-3 Create wrong field name
### Request
```
curl -i -X POST http://localhost:8080/customers \
     -H "Content-Type: application/json" \
     -d '{
           "name": "Alice",
           "sureName": "Smith",
           "gender": "F",
           "email": "alice@example.com"
         }'
```


### Response
```
HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 80
Date: Thu, 04 Dec 2025 20:03:49 GMT

{"id":4,"name":"Alice","lastName":null,"gender":"F","email":"alice@example.com"}```

## Test-4 create bad json 
### Request
```
curl -i -X POST http://localhost:8080/customers \
     -H "Content-Type: application/json" \
     -d '{ BAD_JSON }'
```


### Response
```
HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 54
Date: Thu, 04 Dec 2025 20:04:22 GMT

{"ok":false,"error":"Bad format in request","id":null}
'```

## Test-5 Create empty body
### Request
```
curl -i -X POST http://localhost:8080/customers \
     -H "Content-Type: application/json"
```


### Response
```
HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 54
Date: Thu, 04 Dec 2025 20:05:00 GMT

{"ok":false,"error":"Bad format in request","id":null}
```

## Test-6 Get success
### Request
```
curl -i -X GET http://localhost:8080/customers/1
```

### Response
```
HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 83
Date: Thu, 04 Dec 2025 20:06:11 GMT

{"id":1,"name":"Alice","lastName":"Smith","gender":"F","email":"alice@example.com"}
```

## Test-7 Get invalid id
### Request
```
curl -i -X GET http://localhost:8080/customers/abc
```

### Response
```
HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 54
Date: Thu, 04 Dec 2025 20:06:49 GMT

{"ok":false,"error":"Missing or invalid id","id":null}
```

## Test-8 Get not found
### Request
```
curl -i -X GET http://localhost:8080/customers/999
```

### Response
```
HTTP/1.1 404 Not Found
Connection: keep-alive
Content-Type: application/json
Content-Length: 48
Date: Thu, 04 Dec 2025 20:07:21 GMT

{"ok":false,"error":"Not found id=999","id":999}
```

## Test-9 Delete
### Request
```
curl -i -X DELETE http://localhost:8080/customers/1
```

### Response
```
HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 31
Date: Thu, 04 Dec 2025 20:10:52 GMT

{"ok":true,"error":null,"id":1}
```

## Test-10 Delete invalid id
### Request
```
curl -i -X DELETE http://localhost:8080/customers/abc
```

### Response
```
HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 54
Date: Thu, 04 Dec 2025 20:11:26 GMT

{"ok":false,"error":"Missing or invalid id","id":null}
```

## Test-11 Delete not found
### Request
```
curl -i -X DELETE http://localhost:8080/customers/999
```
### Response
```
HTTP/1.1 404 Not Found
Connection: keep-alive
Content-Type: application/json
Content-Length: 48
Date: Thu, 04 Dec 2025 20:12:16 GMT

{"ok":false,"error":"Not found id=999","id":999}
```

## Test-12 Patch update name
### Request
`curl -i -X PATCH http://localhost:8080/customers/6 \
     -H "Content-Type: application/json" \
     -d '{
           "name": "AliceUpdated"
         }'`
### Response
`HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 90
Date: Thu, 04 Dec 2025 20:09:26 GMT

{"id":6,"name":"AliceUpdated","lastName":"Smith","gender":"F","email":"alice@example.com"}`

### Check get
`root@PepeLegion:~# curl -i -X GET http://localhost:8080/customers/6
HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 90
Date: Thu, 04 Dec 2025 20:12:57 GMT

{"id":6,"name":"AliceUpdated","lastName":"Smith","gender":"F","email":"alice@example.com"}`

## Test-13 Patch missing body
### Request
`curl -i -X PATCH http://localhost:8080/customers/6 \
     -H "Content-Type: application/json" \
     -d '{}'`
### Response
`HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 90
Date: Thu, 04 Dec 2025 20:29:14 GMT

{"id":6,"name":"AliceUpdated","lastName":"Smith","gender":"F","email":"alice@example.com"}`

### Test-14 Patch not found
### Request
`curl -i -X PATCH http://localhost:8080/customers/999 \
     -H "Content-Type: application/json" \
     -d '{
           "name": "Ghost",
           "lastName": "User",
           "gender": "X",
           "email": "ghost@example.com"
         }'`

### Response
`HTTP/1.1 404 Not Found
Connection: keep-alive
Content-Type: application/json
Content-Length: 48
Date: Thu, 04 Dec 2025 20:34:08 GMT

{"ok":false,"error":"Not found id=999","id":999}`

## Test-15 Create fail missing emai;
### Request
`curl -i -X POST http://localhost:8080/customers \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Alice",
        "lastName": "Smith",
        "gender": "F"
      }'`
### Response
`HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 62
Date: Thu, 04 Dec 2025 20:50:16 GMT

{"ok":false,"error":"Missing required field: email","id":null}`

## Test-16 Get all
### Request
`curl -i -X GET http://localhost:8080/customers`
### Response
`HTTP/1.1 200 OK
Connection: keep-alive
Transfer-Encoding: chunked
Content-Type: application/json
Date: Thu, 04 Dec 2025 20:52:36 GMT

[{"id":13,"name":"Alice","lastName":null,"gender":"F","email":"alice@example.com"},{"id":8,"name":"Alice","lastName":null,"gender":"F","email":"alice@example.com"},{"id":5,"name":"Alice","lastName":"Smith","gender":"F","email":"alice@example.com"},{"id":3,"name":null,"lastName":"Doe","gender":"male","email":"john.doe@example.com"},{"id":10,"name":"Alice","lastName":null,"gender":"F","email":"alice@example.com"},{"id":11,"name":null,"lastName":null,"gender":null,"email":null},{"id":2,"name":null,"lastName":"Doe","gender":"male","email":"john.doe@example.com"},{"id":6,"name":"AliceUpdated","lastName":"Smith","gender":"F","email":"alice@example.com"},{"id":7,"name":null,"lastName":"manazano","gender":"F","email":"manzano@example.com"},{"id":12,"name":null,"lastName":"manazano","gender":"F","email":"manzano@example.com"},{"id":9,"name":null,"lastName":"manazano","gender":"F","email":"manzano@example.com"},{"id":4,"name":"Alice","lastName":"Smith","gender":"F","email":"alice@example.com"}]`