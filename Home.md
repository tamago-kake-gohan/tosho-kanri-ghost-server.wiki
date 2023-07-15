## /health
### response
```json
{"message":"ok"}
```

## /api/v1/register
### body
```json
{
  "Email": "<email>",
  "Name": "<string>",
  "Password": "<string>"
}
```
### response
```json
{
  "message": "<string>",
  "status": "error"|"success"
}
```

## /api/v1/login
### body
```json
{
  "Email": "<email>",
  "Password": "<string>"
}
```
### response
```json
{
  "message": "<string>",
  "status": "error"|"success"
}
```