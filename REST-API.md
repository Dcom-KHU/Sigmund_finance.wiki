## User List
> GET /api/users

```json
{ 
  "user_list":
    [
      {
        "_id":"5bf0c8203feb4a0fe4f32141",
        "status":"Attending",
        "position":"Admin",
        "is_active":true,
        "name":"admin1name",
        "grade":4,
        "student_id":"2015104184",
        "phone":"01033334444",
        "email":"kairos@adsfas.com"
      },
    ]
}
```

## User Detail

> GET /api/users/[_id]

```json
{
  "user":
    {
      "status":"Attending",
      "position":"Admin",
      "is_active":true,
      "reg_date":"2018-11-18T02:02:08.611Z",
      "_id":"5bf0c8203feb4a0fe4f32141",
      "user_id":"admin1",
      "password":"password",
      "name":"admin1name",
      "grade":4,
      "student_id":"2015104184",
      "phone":"01033334444",
      "email":"kairos@adsfas.com",
      "lastlogin":"2018-11-18T02:02:08.611Z",
      "__v":0
    },
  "user_finances":
    [
      {
        "use_date":"2018-11-18T02:02:12.305Z",
        "usage":"dues",
        "income":30000,
        "outcome":0,
        "_id":"5bf0c8243feb4a0fe4f32144"
      },
    ]
}
```

## Create User
> POST /users/create

```json
{
    "user_id": [user_id],
    "password": [password],
    "name": [name],
    "grade": [grade],
    "student_id": [student_id],
    "phone": [phone],
    "email": [email],
}
```