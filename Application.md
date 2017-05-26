| Method | Arguments | User | Function | Description |
| --- | --- | --- | --- | --- |
| GET | /APPLICATION |	[USER] | list | Get Application list |
| POST | /APPLICATION | [USER] | create | Apply for a Project |
| GET | /APPLICATION/:ID/ | [USER] | info | Get Application info |
| POST | /APPLICATION/:ID/ACCEPT | [ADMIN] | accept | Approve a Application |

<hr>

`GET localhost:8080/application`

Returns the complete application's list

#### User
This route is accessible by `USER`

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
***
`POST localhost:8080/application`

Create a new application

#### User
This route is accessible by `USER`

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
***
`GET localhost:8080/application/:projectid`

Retrieve information about an application

#### User
This route is accessible by `USER`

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
***
`GET localhost:8080/application/nassigned/:state`

Retrieve assigned or not assigned application info

#### User
This route is accessible by `USER`

#### Params
* `state`: When '1' retrieves not assigned applications. With other value retrieves assigned Applications.

#### Response

```
HTTP/1.1 200 OK

{
  "result": "ok",
  "data": [
    {
      "groupid": 2,
      "groupname": "grupo2",
      "projectid": 3,
      "projectname": "projecto de testes",
      "projectdescription": "descricao de testes"
    },
    {
      "groupid": 3,
      "groupname": "grupo 3",
      "projectid": 2,
      "projectname": "projecto de testes",
      "projectdescription": "descricao de testes"
    }
  ]
}
```     
***
`POST localhost:8080/application/accept`

Allows an Admin to Approve an Application

#### User
This route is only accessible by `ADMIN`

#### Body Params
* `groupid` : It's the group id that should be accept

#### Posted Data
```
{
	"groupid":3,
	"projectid":2
}
```

#### Response
```
{
  "result": "ok"
}
```
