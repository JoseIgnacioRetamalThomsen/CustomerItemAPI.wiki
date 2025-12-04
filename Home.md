# TEST

## Test-1 Add new Customer Success

### Request
`curl -X POST http://localhost:8080/customers \
     -H "Content-Type: application/json" \
     -d '{
           "name": "Alice",
           "lastName": "Smith",
           "gender": "F",
           "email": "alice@example.com"
         }'`

### Response
`HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 83
Date: Thu, 04 Dec 2025 18:03:09 GMT

{"id":6,"name":"Alice","lastName":"Smith","gender":"F","email":"alice@example.com"}`

## Test-2 Create missing name

### Request
`curl -i -X POST http://localhost:8080/customers \
     -H "Content-Type: application/json" \
     -d '{
           "lastName": "manazano",
           "gender": "F",
           "email": "manzano@example.com"
         }'`

### Response
`curl -i -X POST http://localhost:8080/customers \
     -H "Content-Type: application/json" \
     -d '{
           "lastName": "manazano",
           "gender": "F",
           "email": "manzano@example.com"
         }'`

## Test-3 Create wrong field name
### Request
`curl -i -X POST http://localhost:8080/customers \
     -H "Content-Type: application/json" \
     -d '{
           "name": "Alice",
           "sureName": "Smith",
           "gender": "F",
           "email": "alice@example.com"
         }'`

### Response
`curl -i -X POST http://localhost:8080/customers \
     -H "Content-Type: application/json" \
     -d '{
           "name": "Alice",
           "sureName": "Smith",
           "gender": "F",
           "email": "alice@example.com"
         }'`

## Test-4 create bad json 
### Request
`root@PepeLegion:~# curl -i -X POST http://localhost:8080/customers \
     -H "Content-Type: application/json" \
     -d '{ BAD_JSON }'`

### Response
`HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 54
Date: Thu, 04 Dec 2025 18:15:38 GMT

{"ok":false,"error":"Bad format in request","id":null}`

## Test-5 Create empty body
### Request
`curl -i -X POST http://localhost:8080/customers \
     -H "Content-Type: application/json"`

### Response
`curl -i -X POST http://localhost:8080/customers \
     -H "Content-Type: application/json"`

## Test-6 Get success
### Request
`root@PepeLegion:~# curl -i -X GET http://localhost:8080/customers/6`

### Response
HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 83
Date: Thu, 04 Dec 2025 18:21:08 GMT

{"id":6,"name":"Alice","lastName":"Smith","gender":"F","email":"alice@example.com"}

## Test-7 Get invalid id
### Request
`curl -i -X GET http://localhost:8080/customers/abc`
### Response
`HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 56
Date: Thu, 04 Dec 2025 18:22:42 GMT

{"ok":false,"error":"Missing or invalid 'id'","id":null}`

## Test-8 Get not found
### Request
`root@PepeLegion:~# curl -i -X GET http://localhost:8080/customers/999`
### Response
`HTTP/1.1 404 Not Found
Connection: keep-alive
Content-Type: application/json
Content-Length: 49
Date: Thu, 04 Dec 2025 18:38:15 GMT

{"ok":false,"error":"Not found id=999","id":999}`

## Test-9 Delete
### Request
`root@PepeLegion:~# curl -i -X DELETE http://localhost:8080/customers/1`

### Response
`HTTP/1.1 200 OK
Connection: keep-alive
Content-Type: application/json
Content-Length: 31
Date: Thu, 04 Dec 2025 19:17:59 GMT

{"ok":true,"error":null,"id":1}`

## Test-10 Delete invalid id
### Request
`root@PepeLegion:~# curl -i -X DELETE http://localhost:8080/customers/abc`
### Response
`HTTP/1.1 400 Bad Request
Connection: keep-alive
Content-Type: application/json
Content-Length: 56
Date: Thu, 04 Dec 2025 19:19:32 GMT

{"ok":false,"error":"Missing or invalid 'id'","id":null}`

## Test-11 Delete not found
### Response
`curl -i -X DELETE http://localhost:8080/customers/999`
### Response
`HTTP/1.1 404 Not Found
Connection: keep-alive
Content-Type: application/json
Content-Length: 50
Date: Thu, 04 Dec 2025 19:21:18 GMT

{"ok":false,"error":"Not found id= 999","id":null}`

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
`curl -i -X PATCH http://localhost:8080/customers/999 \
     -H "Content-Type: application/json" \
     -d '{
           "name": "Ghost",
           "lastName": "User",
           "gender": "X",
           "email": "ghost@example.com"
         }'`
