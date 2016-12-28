# Our API
### Authentication
Session based at this time. You must log in to access any protected routes.  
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
### Users
#### List
**Route:**  
`GET /users`  
#### Show
**Route:**  
`GET /user/{id}`  
#### Create *Not Implemented*
**Route:**  
`POST /users`
#### Update _Admin or Logged In_
**Route:**  
`PATCH /user/{id}`  
**Parameters:**  
`string first_name`  
`string last_name`  
`boolean admin_toggle` Must have administrative privileges to change.  
`integer gender` The ID of the Gender to assign.  
***
### Genders
#### Swap _Must have administrator privileges._  
This route allows for the changing of all Users with a given to Gender to another Gender in the case of deletion.    
**Route:**  
`PATCH /gender/{id}/replace`  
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
`string icon` This is used as the icon class for the symbolic representation. See [Semantic UI](http://semantic-ui.com/elements/icon.html) for classes available.  
***
### Newsletters
#### Subscribing
**Route:**   
`POST /newsletters/subscription`  
**Parameters:**                
`string email`