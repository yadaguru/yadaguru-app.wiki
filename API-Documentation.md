##Reminders
###GET
`GET /api/reminders?u=<user_id>` 
Proposed change:
`GET /api/users/{user_id}/reminders`
Gets all generated reminders for a specific user.

Response:
```json
[{ 
  "timeframe": "Named timeframe (e.g. 'To Do Immediately', 'By 2/1/2017'",
  "reminders": [{
    "id": "1",
    "name": "Name of reminder",
    "message": "Short reminder message",
    "detail": "Detailed reminder message"
  }]
}]
```

##Schools
###GET
`GET /api/schools?u=<user_id>` 
Proposed change:
`GET /api/users/{user_id}/schools`

Gets all of a user's schools.

Response:
```json
[{
  "id": "1",
  "name": "Name of School",
  "due_date": "2017-02-01",
  "is_active": "true"
}]
```
###POST
`POST /api/schools/?u=<user_id>`
Proposed change:
`POST /api/users/{user_id}/schools`

Adds a school for a user.

Request data:
```json
{
  "name": "Name of School",
  "due_date": "2017-02-01",
  "is_active": "true"
}
```
###PUT
`PUT /api/schools/<school_id>?u=<user_id>` 
Proposed change:
`PUT /api/users/{user_id}/schools/{school_id}`

Updates a school for a user.

Request data:
```json
{
  "name": "Name of School",
  "due_date": "2017-02-01",
  "is_active": "false"
}
```
###DELETE
`DELETE /api/schools/<school_id>?u=<user_id>` 
Proposed change:
`DELETE /api/users/{user_id}/schools/{school_id}`

Deletes a school for a user.

##Users
###POST
`POST /api/users/`

Creates a new user. Returns the new user's ID.

###PUT
`PUT /api/users/{user_id}`

Updates a user.

Request data:
```json
{
  "phone_number": "1234567890",
  "personal_code": "123456",
  "sponsor_code": "123456"
}
```

###DELETE
`DELETE /api/users/{user_id}`

Deletes a user.