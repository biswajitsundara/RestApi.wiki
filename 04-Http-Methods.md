HTTP (`Hyper Text Transfer Protocol`) is designed to enable communication between `client` and `server`. 
* It works as a request-response protocol. 
* There are different methods using which we can establish the communication. 

## GET
* Extracts the information from the server at the specified resource
* For example, get the information of employee id=10
* GET requests can be cached
* GET requests remain in the browser history
* GET requests have length restrictions (the url shouldn't be too large, split up)
* GET requests are only used to fetch data (not modify)
* Check that a valid GET request returns a `200` status code.


## POST
* Sends data to the server.
* For example register a user and the response is the user id with some details.
* We will send data to POST in the body
* POST requests are never cached
* POST requests do not remain in the browser history
* POST requests have no restrictions on data length
* A successful POST request should return a `200` status code.

## DELETE
* This will delete the information from the server
* Delete the resource at the specified URL
* For example, remove the user who is inactive
* After deletion make a GET call and it should return `404` not found status code.
* DELETE request to an unknown resource should return a `non-200` status code.

## PUT
* This will update an existing resource in the server if exists
* Or create a resource if it doesn't exist
* Mostly POST is used instead of PUT in real time
* The same PUT method can be called multiple times and it won't have any issues
* However calling same POST method multiple times will create same resource multiple times.
* The server will give a response of status code `201 (created)` if new resource is created
* Status code `200 (Ok)` is returned if it modifies existing resource.


## PATCH
* This will make partial changes to an existing resource.
* Let's say we have endpoint /users/{{userid}}, and a user has a username. 
* With a PATCH request, we can send `only` the updated username in the request body
* As opposed to POST and PUT which require the full user entity.
* A successful PATCH request should return a `200` status code.
* It should fail if invalid data is supplied in the request ( nothing should be updated)

## HEAD
* HEAD is almost identical to GET, but without the response body.
* if GET /users returns a list of users
* Then HEAD /users will make the same request but will not return the list of users.
* HEAD requests are useful for checking what a GET request will return before actually making a GET request 
* Please note, not every endpoint that supports GET will support HEAD. Depends on the API design. 

## OPTIONS
* OPTIONS request returns data describing what other methods and operations the server supports at the given URL.
* This is a good candidate to test for fatal API errors.
* If an API isn't expecting an OPTIONS request, it's good to put a test case in place that verifies failing behavior.


## CRUD OPERATION
This is also called CRUD operations as every Http method is mapped to a database operation.
* Create - POST
* Retrieve- GET
* Update - PUT
* Delete - DELETE  