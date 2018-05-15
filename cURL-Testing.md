## Authentication
### curl OK Request
```bash
curl -X POST -d '{"email":"admin@imperiumpf.me", "password":"admin"}' -H "Content-Type: application/json" https://api.imperiumpf.me/v1/login
```
### Response
```
{"success":true,"data":{"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9hcGkuaW1wZXJpdW0ubWU6ODAwMFwvdjFcL2xvZ2luIiwiaWF0IjoxNTI1OTIzODU1LCJleHAiOjE1MjU5Mjc0NTUsIm5iZiI6MTUyNTkyMzg1NSwianRpIjoicjJGbXJWMjJFWXJrYndoQiIsInN1YiI6MSwicHJ2IjoiN2MzMDU5N2ZhZjRlMWFiZjQzMzhmMzZlMDQ5NmM3Y2M3ZmY3M2YyYyJ9.pqwTPCwkgSZtfheUItm3MvVwwk9TfQ_iXCO2xnwBSoM"}}
```

### curl Failed Request
```bash
curl -X POST -d '{"email":"admin@imperiumpf.me", "password":"nop"}' -H "Content-Type: application/json" https://api.imperiumpf.me/v1/login
```
### Response
```json
{"success":false,"error":"These credentials do not match our records."}
```