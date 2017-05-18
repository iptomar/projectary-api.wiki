| Method | Arguments | User | Function | Description |
| --- | --- | --- | --- | --- |
| GET | /APPLICATION |	[USER] | list | Get Application list |
| POST | /APPLICATION | [USER] | create | Apply for a Project |
| GET | /APPLICATION/:ID/ | [USER] | info | Get Application info |
| POST | /APPLICATION/:ID/ACCEPT | [ADMIN] | accept | Approve a Application |

<hr>

`GET localhost:8080/application`

Returns the complete application's list

#### Response

```
HTTP/1.1 200 OK

{
  "result": "ok",
  "data": [
    {
      "groupid": 2,
      "projectid": 3,
      "submitedin": "2017-05-16T09:53:01.000Z",
      "approvedin": "0000-00-00 00:00:00"
    }
  ]
}
```
<hr>

`POST localhost:8080/application`

Create a new application

#### Body Params
* `groupid`: The group ID from group table
* `projectid`: The Project ID from project table

#### Posted Data
```
{
	"groupid":1,
	"projectid":2
}
```

#### Response

```
HTTP/1.1 200 OK

{
  "result": "ok"
}
```

<hr>

`GET localhost:8080/application/:projectid`

Retrieve information about an application

#### Params
* `projectid`: Is the projectid from project table

#### Response

```
HTTP/1.1 200 OK

{
  "result": "ok",
  "data": [
    {
      "groupid": 1,
      "projectid": 2,
      "submitedin": "2017-05-16T10:03:00.000Z",
      "approvedin": "0000-00-00 00:00:00"
    }
  ]
}
```