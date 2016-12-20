# Our API
### Authentication
Session based at this time. You must log in to access any protected routes.
### Miscellaneous
#### Register
**Route:**  
`POST /register`  
#### Login
**Route:**  
`POST /login`
#### Logout
**Route:**  
`GET /logout`
#### Deploy _Internal ONLY_
Used to deploy via Github. Should **not** be be used.  
**Route:**  
`POST /deploy`
### Users
#### Create *Not Implemented*
**Route:**  
`POST: /users/`
#### Update _Admin or Logged In_
**Route:**  
`PATCH: /user/{id}`  
**Parameters:**  
`string first_name`  
`string last_name`  
`boolean admin_toggle` Must have administrative privileges to change.  
`integer gender` The ID of the Gender to assign.  
### Genders
#### Swap  
This route allows for the changing of all Users with a given to Gender to another Gender in the case of deletion.  
_Must have administrator privileges._  
**Route:**  
`PATCH: /gender/{id}/replace`  
**Parameters:**  
`integer with` The ID for the Gender to serve as replacement.
#### Delete _Must have administrator privileges._ 
**Route:**  
`DELETE /gender/{id}`
#### Create _Must have administrator privileges._
**Route:**  
`POST /genders`  
**Parameters:**          
`string name`  
`string icon` This is used as the icon class for the symbolic representation.
### Newsletters
#### Subscribing
**Route:**   
`POST: /newsletters/subscription`  
**Parameters:**                
`string email`