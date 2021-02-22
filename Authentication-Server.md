# Routes
## /fakelook
* ### /login
`name : string` `password : string`
> login with name and password

* ### /register
`user : User`
> register to fakelook with given user

* ### /logout
`userId : int`
> logout from fakelook with given user id

* ### /reset
`userId : int` `newPassword : string`
> replace the password of the user with the given id, with the given new password

***

## /google
* ### /login
`name : string` `password : string`
> login with google authentication service

***

## /facebook
* ### /login
`name : string` `password : string`
> login with facebook authentication service