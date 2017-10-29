## General information

Unless otherwise stated, the response and request context data is in `json`

- Ping to check that app is working:  
	any /

- App information:  
	any /_info

## Pet:

- Add a pet in the database:  
	POST /pet  
	Pet information needs to be sent as a json. Possible keys for json are:
	- name, kind, gender, places, owner, color, gender, breed, all of which are expected to be strings
	- weight, height, cuteness_level, hungry_level which are numeric and should return a natural number
	- on parsing

- Update pet information:  
  PUT /pet/{pet_id}  
  Updated information has to be in json just as POST /pet call.

- Find all known pets in the database:  
	GET /pet/all/

- Find all pets by kind:  
	GET /pet/{kind}

- Find all pets by place:  
	GET /pet/{place}

- Find all pets by color:  
	GET /pet/{color}

- Find all pets by breed:  
	GET /pet/{breed}

- Find all pets by gender:  
	GET /pet/{gender}

- Find a pet by ID (Get all its information):  
	GET /pet/{petID}

- Update pet height:  
	PUT /pet/{petID}/{new_height}

- Update pet weight:  
	PUT /pet/{petID}/{new_weight}

- Get pet location history:  
	GET /pet/{petID}/history

- Change pet location:  
	PUT /pet/{petID}/moveto

- Remove pet from the database by ID:  
	DELETE /pet/{petID}

## Users

- Create a user in the database:  
	POST /user
	User information needs to be sent as a json. It must have an email and password  
	example json: {"email": "abc@xyz.com", "password":"some-secret"}  
	other json fields can be:  
	"type" can be:  
								-  "independent" signifying an independent owner
								- "employee" signifying shelter employee who has
								all the information about a shelter

- Delete user by attribute:  
	DELETE /user/{attribute}

- Search a user based on username:  
	GET /user/{username}

- Update user information:  
	PUT /user/{username}

- Find all pets associated with user:  
	GET /user/{username}/pets