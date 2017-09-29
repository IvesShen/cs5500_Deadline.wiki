# API Calls :

## Pet:

- Add a pet in the database:  
	POST /pet

- Find all known pets in the database:  
	GET /pet/known

- Find all pets matching search query:  
	GET /pet/search/{query}

- Find a pet by ID:  
	GET /pet/{petID}

- Update pet information:  
	PUT /pet/{id}

- Get pet location history:  
	GET /pet/{petID}/history

- Get pet information (breed, color, type, etc):  
	GET /pet/{petID}/info

- Remove pet from the database by ID:  
	DELETE /pet/{ID}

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