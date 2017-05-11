This is the current api structure. We will try to keep this as updated as possible.

| Method | Arguments | User | Description |
| --- | --- | --- | --- |
| GET | /USER | [USER] | Get User's list |
| PUT | /USER | [USER] | Update a User |
| GET | /USER/:ID | [USER] | Get a User |
| POST | /USER/:ID/APPROVE | [ADMIN] | Approve a user |
| POST | /USER | | Create a Student |
| POST | /TEACHER | [ADMIN] | Create a Teacher |
| POST | /PROJECT | [USER] | Create a Project |
| GET | /PROJECT | [USER] | Get Projects list |
| GET | /PROJECT/:ID | [USER] | Get a project |
| PUT | /PROJECT/:ID | [ADMIN] | Update Project info |
| GET | /PROJECT/:ID/:APPLICATIONS | [TEACHER] | Get applications list |
| POST | /GROUP/CREATE | [USER] | Create a Group |
| POST | /GROUP/JOIN | [USER] | Join user to a Group |
| DELETE | /GROUP/:ID | [ADMIN] | Delete a Group |
| GET | /GROUP | [ADMIN] | Get group's list |
| GET | /GROUP/:ID | [ADMIN] | Get group info |
| PUT | /GROUP/:ID | [ADMIN] | Update group info |
| GET | /APPLICATION |	[USER] | Get Application list |
| POST | /APPLICATION | [USER] | Apply for a Project |
| GET | /APPLICATION/:ID/ | [USER] | Get Application info |
| POST | /APPLICATION/:ID/ACCEPT | [ADMIN] | Approve a Application |
| GET | /SCHOOL | | Get school's list |
| GET | /COURSE/:ID | | Get courses from school |