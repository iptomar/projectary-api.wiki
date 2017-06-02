This is the current api structure. We will try to keep this as updated as possible.

### User
| Method | Arguments | User | Function | Description |
| --- | --- | --- | --- | --- |
| GET | /USER | [USER] | list | Get User's list |
| PUT | /USER | [USER] | update | Update a User |
| GET | /USER/PENDING | [ADMIN] | pending | Get not confirmed users |
| GET | /USER/:ID | [USER] | info | Get a User |
| POST | /USER/:ID/APPROVE | [ADMIN] | approve | Approve a user |
| POST | /USER |  | createStudent | Create a Student |
| POST | /TEACHER | [ADMIN] | createTeacher | Create a Teacher |
| PUT | /USER/CHPASSWORD | [USER] | chPassword | Change User Password |
| PUT | /USER/:ID/SWLOCK | [ADMIN] | swLock | Switch the lock state of the user |
| POST | /LOGIN |  | login | Login a User |

### Attribute
| Method | Arguments | User | Function | Description |
| --- | --- | --- | --- | --- |
| POST | /ATTRIBUTE | [ADMIN] | create | Create a attribute |
| GET | /ATTRIBUTE | [ADMIN] | list | Get attributes list |


### Project
| Method | Arguments | User | Function | Description |
| --- | --- | --- | --- | --- |
| POST | /PROJECT | [USER] | create | Create a Project |
| GET | /PROJECT | [USER] | list | Get Projects list |
| GET | /PROJECT/:ID | [USER] | info | Get a project |
| PUT | /PROJECT/:ID | [ADMIN] | update | Update Project info |
| GET | /PROJECT/:ID/:APPLICATIONS | [TEACHER] | applInfo | Get applications list |

### Group
| Method | Arguments | User | Function | Description |
| --- | --- | --- | --- | --- |
| POST | /GROUP/CREATE | [USER] | create | Create a Group |
| POST | /GROUP/JOIN | [USER] | join | Join user to a Group |
| DELETE | /GROUP/:ID | [ADMIN] | remove | Delete a Group |
| GET | /GROUP | [ADMIN] | list | Get group's list |
| GET | /GROUP/:ID | [ADMIN] | info | Get group info |
| PUT | /GROUP/:ID | [ADMIN] | update | Update group info |

### Application
| Method | Arguments | User | Function | Description |
| --- | --- | --- | --- | --- |
| GET | /APPLICATION |	[USER] | list | Get Application list |
| POST | /APPLICATION | [USER] | create | Apply for a Project |
| GET | /APPLICATION/:ID/ | [USER] | info | Get Application info |
| GET | /APPLICATION/NASSIGNED/:STATE | [USER] | nAssigned | Get assigned or unassigned application's |
| POST | /APPLICATION/ACCEPT | [ADMIN] | accept | Approve an Application |
| GET | /APPLICATION/USER/:ID | [USER] | userInfo | Get applications from a user |

### School
| Method | Arguments | User | Function | Description |
| --- | --- | --- | --- | --- |
| GET | /SCHOOL |  | list | Get school's list |
| GET | /COURSE/:ID |  | getCourse | Get courses from school |