##Reminders
###GET
`GET /api/reminders?u=<user_id>` 

Gets all generated reminders for a specific user.

Returns reminders, grouped by timeframe:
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

Gets all of a user's schools.

Returns:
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

Adds a school for a user.

Data to POST:
```json
{
  "name": "Name of School",
  "due_date": "2017-02-01",
  "is_active": "true"
}
```
###PUT
`PUT /api/schools/<school_id>?u=<user_id>`

Updates a school for a user.

Data to PUT:
```json
{
  "name": "Name of School",
  "due_date": "2017-02-01",
  "is_active": "false"
}
```
###DELETE
`DELETE /api/schools/<school_id>?u=<user_id>`

Deletes a school for a user.

##Users
###POST
`POST /api/users/`

Creates a new user. Returns the new user's ID.

###PUT
`PUT /api/users/<user_id>`

Updates a user.

Data to PUT:
```json
{
  "phone_number": "1234567890",
  "personal_code": "123456",
  "sponsor_code": "123456"
}
```

###DELETE
`DELETE /api/users/<user_id>`

Deletes a user.