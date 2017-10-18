## General information

- Ping to check that app is working:  
	any /

- App information:  
	any /_info

## Pet:

- Add a pet in the database:  
	POST /pet

- Find all known pets in the database:  
	GET /pet/all/

- Find all pets matching search query:  
	GET /pet/search/{query}

- Find a pet by ID (Get all its information):  
	GET /pet/{petID}

- Update pet information:  
	PUT /pet/{petID}

- Get pet location history:  
	GET /pet/{petID}/history

- Change pet location:  
	PUT /pet/{petID}/moveto

- Remove pet from the database by ID:  
	DELETE /pet/{petID}

## Users

- Create a user in the database:  
	POST /user

- Delete user by attribute:  
	DELETE /user/{attribute}

- Search a user based on username:  
	GET /user/{username}

- Update user information:  
	PUT /user/{username}

- Find all pets associated with user:  
	GET /user/{username}/pets