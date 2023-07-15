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

## /api/v1/create_teams
### body
```typescript
{
  "Name": string;
  "Emails": string[];
}
```
### response
```typescript
{//MissingUserErrorResponse
  "message": string;
  "status": "error";
  "data": string[];//存在しないメールアドレスの配列
} | 
{//CreateTeamsResponse
  "message": string;
  "status": "success";
  "team_id": number;
}
```

## /api/v1/get_books
### response
```typescript
{
  "message": string;
  "status": "success"|"error";
  "data": {
    id: number;
    title: string;
    state: "available"|"lending"|"unavailable";
    rating: number;//※float64
  }[]
}
```

## /api/v1/add_book
### body
```typescript
{
  "ISBN": string;
}
```
### response
```typescript
{
  "message": string;
  "status": "success"|"error";
}
```

## /api/v1/get_team_books
### param
team_id: number

### response
```typescript
{
  "message": string;
  "status": "success"|"error";
  "data": {
    "id": string;
    "title": string;
    "state": "available"|"lending"|"unavailable";
    "owner_name": string;
  }
}
```

## /api/v1/get_book_detail
### param
user_book_id: number;

### response
```typescript
{
  "message": string;
  "status": "success"|"error";
  "data": {
    "owner_name": string;
    "borrower_name": string;
    "title": string;
    "state": "available"|"lending"|"unavailable";
    "rating": numnber;//※float64
  }
}
```

## /api/v1/update_user_book_state
### body
```typescript
{
  "UserBookId": number;
  "State": "available"|"unavailable";
}
```
### response
```typescript
{
  "message": string;
  "status": "success"|"error";
}
```

## /api/v1/request_rental
### body
```typescript
{
  "UserBookId": number;
  "TeamId": number;
}
```
### response
```typescript
{
  "message": string;
  "status": string;
}
```

## /api/v1/try_auth
### response
```typescript
{
  "is_logged_in": bool
}
```

## /api/v1/process_request
### body
```typescript
{
  "UserBookId": number;
  "Accept": bool;
}
```

### response
```typescript
{
  "message": string
  "status": string
}
```