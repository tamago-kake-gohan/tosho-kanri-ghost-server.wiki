## /health
### typescript
```json
{"message":"ok"}
```

## /api/v1/register
### body
```typescript
{
  "Email": "<email>",
  "Name": "<string>",
  "Password": "<string>"
}
```
### response
```typescript
{
  "message": "<string>",
  "status": "error"|"success"
}
```

## /api/v1/login
### body
```typescript
{
  "Email": "<email>",
  "Password": "<string>"
}
```
### response
```typescript
{
  "message": "<string>",
  "status": "error"|"success"
}
```

## /api/v1/logout

### response
```typescript
{
  "message": "<string>",
  "status": "success"
}
```

## /api/v1/get_teams
### response
```typescript
{
  "message": "",
  "status": "success",
  "teams":{
    id: number;
    name: string;
    owner: number;
  }[]
}
```