# Routes
## /fakelook
| Type  | Route | Props | Description |
| --- | ---- | ---- | ----- |
| POST | /login  | `name : string` `password : string` | login with name and password |
| POST  | /register  | `user : User` | register to fakelook with given user |
| GET | /logout | `userId : int` | update existing post with the given post |
| DELETE | /reset  | `userId : int` `newPassword : string` | replace the password of the user with the given id, with the given new password |

***
## /google
| Type  | Route | Props | Description |
| --- | ---- | ---- | ----- |
| POST | /login  | `name : string` `password : string` | login with google authentication service |

***

## /facebook
| Type  | Route | Props | Description |
| --- | ---- | ---- | ----- |
| POST | /login  | `name : string` `password : string` | login with facebook authentication service |