## Shortcuts
* [Comment](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/_edit#comment)
* [Group](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#group)
* [Like](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#like)
* [Location](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#location)
* [Member](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#member-)
* [Picture](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#picture)
* [Post](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#post)
* [Tag](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#tag)
* [User](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#user)

## Comment
* id `int` `PK`
>Comment's id

***

* postId `int` `FK`
>The post's id that the comment wrote on

***

* userId `int` `FK`
>The user's id that wrote the comment

***

* likes `int[]`
>Array of likes id that liked the comment

***

* text `string`
>The text of the comment

*** 

## Group
* id `int` `PK`
>Group's id

***

* userId `int` `FK`
>The id of the creator user of the group

***

* members `int[]`
>????????????????????????????????????

***

* name `string`
>Group's name

***

## Like
* id `int` `PK`
>like's id

***

* postId `int` `FK`
>The post that was liked

***

* userId `int` `FK`
>The id of the user that made the like

***

## Location
* id `int` `PK`
>Loaction's id

***

* postId `int` `FK`
>The id of the post that the location is associated with

***

* latitude `float`
>Location's latitude

***

* longitude `float`
>Location's longitude

***

## Member ?????????????????????????????
* id `int` `PK`
>Member's id

***

* userId `int` `FK`
>The id of the user who is the member

***

* groupId `int` `FK`
>The id of the group that the member is member of

***

## Picture
* id `int` `PK`
>Picture's id

***

* postId `int` `FK`
>The id of the post that the picture was posted on

***

* picture `byte[]`
>The actual picture in array of bytes

***

## Post
* id `int` `PK`
>Post's id

***

* userId `int` `FK`
>The id of the user who posted the post

***

* text `string?`
>The text of the post

***

* pictureId `int` `FK`
>The post's picture id

***

* likes `int[]?`
>Array of likes id that the post got

***

* postedTime `Date`
>The time that the post was posted

***

* locationId `int`
>The id of the location where the post posted

***

* tags `string[]?`
>The text of the post's tags

***

* taggedUsers `int[]?`
>Array of users id of users that where tagged in the post

***

## Tag
* text `string` `PK`
>Tag's text

***

* posts `int[]?` ??????????????????????
>The posts id that the tag is tagged in

***

## User
*  id `int` `PK`
>User's id

***

*  name `string`
>User's name

***

*  password `string`
>User's password

***

*  email `string`
>User's email

***

*  friends `int[]?`
>Array of users id of the user's friends

***

* groups `int[]?`
>Array of groups id of the user's groups

***

*  posts `int[]?`
>Array of posts id of the user's posts

***




 
