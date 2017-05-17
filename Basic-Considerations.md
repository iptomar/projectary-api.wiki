HTTP Codes
----------
We are using basic HTTP status codes in the API response headers. These HTTP codes are the first thing that should be checked.

| Code | Meaning | Description |
| --- | --- | --- |
| 200 | OK | The request has succeeded |
| 400 | Bad Request | The server cannot or will not process the request due to something that is perceived to be a client error |
| 401 | Unauthorized | The request has not been applied because it lacks valid authentication credentials for the target resource |
| 403 | Forbidden | The server understood the request but refuses to authorize it |
| 404 | Not Found | The origin server did not find a current representation for the target resource or is not willing to disclose that one exists |
| 500 | Internal Server Error | The server encountered an unexpected condition that prevented it from fulfilling the request |

HTTP Methods
----------
The API uses appropriate HTTP methods for each action.

* `GET` : Used for retrieving resources.
* `POST` : Used for creating resources.
* `PUT` :  Used for updating resources.
* `DELETE` : Used for deleting resources.

JSON
----
All data is sent and received as JSON. This means that you have to send `Content-Type: application/json` on every POST or PUT. <br />
All the requests should return a result with state "ok" or "nok".
* `ok` : Is a valid response and is always accompanied with `data`.

`GET localhost:8080/school`

```
HTTP/1.1 200 OK

{"result":"ok","data":[{"id":1,"desc":"ESTT"},{"id":2,"desc":"ESGT"}]}
```
* `nok` : Is a invalid response and is always accompanied with `message`.

`GET localhost:8080/group` (Without authentication)
 
```
HTTP/1.1 401 Bad Request

{ "result": "nok", "message": "access denied"}
```

Authentication 
----
The API is currently using Basic Auth for authentication.
A user only will be able to login if the account is NOT locked and if activated.