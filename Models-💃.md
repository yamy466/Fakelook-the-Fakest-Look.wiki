## Shortcuts
* [Comment](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#comment)
* [Group](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#group)
* [Like](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#like)
* [Location](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#location)
* [Picture](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#picture)
* [Post](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models-%F0%9F%92%83/#post)
* [Tag](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#tag)
* [User](https://github.com/yamy466/Fakelook-the-Fakest-Look/wiki/Models/#user)

## Comment
| Name | Type | PK / FK | Description |
| --- | ---- | ---- | ----- |
| id | `int` | PK | Comment's id |
| postId | `int` | FK | The post's id that the comment wrote on |
| userId | `int` | FK | The user's id that wrote the comment |
| likes | `int[]` | - | Array of likes id that liked the comment |
| text | `string` | - | The text of the comment |

***

## Group
| Name | Type | PK / FK | Description |
| --- | ---- | ---- | ----- |
| id | `int` | PK | Group's id |
| userId | `int` | FK | The id of the creator user of the group |
| name | `string` | - | The Group's name |
| users | `int[]` | - | Array of users id that are members of the group |

***

## Like
| Name | Type | PK / FK | Description |
| --- | ---- | ---- | ----- |
| id | `int` | PK | like's id |
| postId | `int` | FK | The id of the post that was liked |
| userId | `int` | FK | The id of the user that made the like |

***

## Location
| Name | Type | PK / FK | Description |
| --- | ---- | ---- | ----- |
| id | `int` | PK | Loaction's id |
| postId | `int` | FK | The id of the post that the location is associated with |
| latitude | `float` | - | Location's latitude |
| longitude | `float` | - | Location's longitude |

***

## Picture
| Name | Type | PK / FK | Description |
| --- | ---- | ---- | ----- |
| id | `int` | PK | Picture's id |
| postId | `int` | FK | The id of the post that the picture was posted on |
| picture | `byte[]` | - | The actual picture in array of bytes |

***

## Post
| Name | Type | PK / FK | Description |
| --- | ---- | ---- | ----- |
| id | `int` | PK | Post's id |
| postId | `int` | FK | The id of the post that the picture was posted on |
| userId | `int` | FK | The id of the user who posted the post |
| pictureId | `int` | FK | The post's picture id |
| locationId | `int` | FK |The id of the location where the post posted |
| text | `string?` | - | The text of the post |
| likes | `int[]?` | - | Array of likes id that the post got |
| postedTime | `Date` | - | The time that the post was posted |
| tags | `string[]?` | - | The text of the post's tags |
| taggedUsers | `int[]?` | - | Array of users id of users that where tagged in the post |

***

## Tag
| Name | Type | PK / FK | Description |
| --- | ---- | ---- | ----- |
| text | `string` | PK | Tag's text |
| posts | `int[]` | - | The posts id that the tag is tagged in |

 *** 

## User
| Name | Type | PK / FK | Description |
| --- | ---- | ---- | ----- |
| id | `int` | PK | User's id |
| name | `string` | - | User's name |
| password | `string` | FK | The id of the user who posted the post |
| email | `string` | FK | User's email |
| friends | `int[]?` | FK | Array of users id of the user's friends |
| groups | `int[]?` | - | Array of groups id of the user's groups |
| posts | `int[]?` | - | Array of posts id of the user's posts |




 
