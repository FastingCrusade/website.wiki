## Authentication
All authenticated routes on the API must be requested with an `Authorization` header.
```
Authorization: Bearer <User API token>
```
## Responses
All API routes return a JSON response. It will follow the format:  
```json
{
  "status": "OK",
  "data": "{}",
}
```
If `status` is not `OK` then `data` will contain a human readable error message. The response should also provide an appropriate [HTTP status code](http://www.restapitutorial.com/httpstatuscodes.html).  

All routes listed here should be prefixed by `/api`, for example `GET /api/users`.
***
## Routes
Routes marked *Admin* require the user making the request to have administrative privleges.  
Routes marked *Self* are accessible only for the same user as represented by the token provided.
### Users
#### List
**Route:**  
`GET /users`  
#### Show
**Route:**  
`GET /user/{id}`  
#### Update _Admin|Self_
**Route:**  
`PATCH /user/{id}`  
**Parameters:**  

Name | Type | Description
------- | ------ | -----
first_name | string | 
last_name | string |  
admin_toggle | boolean | Must have administrative privileges to change.  
gender | integer | The ID of the Gender to assign.  

#### Register
**Route:**  
`POST /register`  
**Parameters:**

Name | Type | Description
-----|-----|-----
email | string | The customer's email address.
password | string | The password used for the customer.
nonce | string | The Square nonce.
discount_code | string | _Optional_ Applicable discount code.

#### Login
**Route:**  
`POST /login`  
**Parameters:**  

Name | Type | Description
-----|-----|----
email | string | Email address to identify the customer.
password | string | Password to authenticate customer.

#### Logout
**Route:**  
`GET /logout`

#### Fasts
**Route:**  
`GET /user/{id}/fasts`  

***
### Genders
#### Swap _Admin_  
This route allows for the changing of all Users with a given to Gender to another Gender in the case of deletion.    
**Route:**  
`PATCH /gender/{id}/replace`  
**Parameters:** 
 
Name | Type | Description
----- | ---- | -----
with | integer | The ID for the Gender to serve as replacement.

#### Delete _Admin_ 
**Route:**  
`DELETE /gender/{id}`
#### Create _Admin_
**Route:**  
`POST /genders`  
**Parameters:**   

Name | Type | Description
----- | ----- | ------       
name | string | 
icon | string | This is used as the icon class for the symbolic representation. See [Semantic UI](http://semantic-ui.com/elements/icon.html) for classes available.  

***
### Newsletters
#### Subscribing
**Route:**   
`POST /newsletters/subscription`  
**Parameters:**                

Name | Type | Description
----- | ----- | -----
email | string |

***
### Fasts
#### Create _Admin|Self_
**Route:**  
`POST /fasts`  
**Parameters:**

Name | Type | Description
----- | ----- | -----
user_id | integer | The ID of the user owning the fast.
category_id | integer | The ID of the category the fast belongs in.
subtype | string | _Optional_
start | timestamp | 
end | timestamp | 
description | string | 

#### List
**Route:**  
`GET /fasts`  
**Parameters:**  

Name | Type | Description
------ | ----- | ------
page | integer | _Optional_ Which page in the set to return. Defaults to `1`.


### Comments
#### Comments on Fast
**Route:**  
`GET /fast/{fast_id}/comments`  

#### Comment on Fast _Self_
**Route:**  
`POST /fast/{fast_id}/comments`  
**Parameters:**

Name | Type | Description
-----|------|----
contents | string | The body of the comment.

#### Delete Comment _Self|Admin_
**Route:**  
`DELETE /comments/{comment_id}`  

#### Update Comment _Self_
**Route:**  
`POST /comments/{comment_id}`  

**Parameters:**  

Name | Type | Description
-----|------|-----
contents | string | The body of the comment.

#### Replies on Comment
**Route:**  
`GET /comment/{comment_id}/replies`  

#### Comment on Comment _Self_
This is a "reply" to a comment.

**Route:**
`POST /comment/{comment_id}/replies`

**Parameters:**

Name | Type | Description
-----|-----|-----
contents | string | The body of the comment.