| Method | Arguments | User | Function | Description |
| --- | --- | --- | --- | --- |
| GET | /APPLICATION |	[USER] | list | Get Application list |
| POST | /APPLICATION | [USER] | create | Apply for a Project |
| GET | /APPLICATION/:ID/ | [USER] | info | Get Application info |
| POST | /APPLICATION/:ID/ACCEPT | [ADMIN] | accept | Approve a Application |

<hr>

`POST localhost:8080/attribute`

Create a attribute

#### User
This route is only accessible by `ADMIN`

#### Body Params
* `name`: The attribute added to the db

#### Posted Data
```
{
	"name":"descrição 1"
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
`GET localhost:8080/application`

Get the attribute list

#### User
This route is only accessible by `ADMIN`

#### Response

```
HTTP/1.1 200 OK

{
  "result": "ok",
  "data": [
    {
      "id": 1,
      "name": "descrição 1",
      "createdin": "2017-05-19T14:31:28.000Z"
    }
  ]
}
```
