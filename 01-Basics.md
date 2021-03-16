### BasePath
* This is the address of the server where APIs are hosted.
* This is also called BaseURI/domain/Host etc.
* Example: https://google.com
* Example: https://amazon.com

## End Point
* This is the location from where APIs can access the resource
* The endpoint shows the end path of a resource URL only, not the base path common to all endpoints.
* If we refer swagger documentation it shows the end points and how to access them using http methods (like GET/POST)
* Example: /users/self/follows
* Example: /campaigns/actions/send

## URL
* Stands for Uniform Resource Locator
* URL = BasePath + EndPoint
* Or URL = BasePath/{resource}/{path_parameter}?{key=value}
* We know each endpoint can be accessed using a http method
* So use the http method to access the URL
* This means it will hit the endpoint in the server and generate a response. 
* Example: https://instagram.com/users/self/folows

## Path Parameters
* This is part of the endpoint
* Path Parameters comes before query parameters
* This is separated by `slash(/)` from the resource
* This simply means to locate resource from a collection
* We can also say this is a sub resource or child resource
* Here Orders is the resource and 1111 is the path parameter
* This will pick the order id 1111 from all the orders
* Syntax : `resource/{path_parameter}`
* Example: `/orders/1111`

## Query Parameters
* This is part of the endpoint
* This comes after the path parameter 
* This simply means to filter the resources
* This is represented with a key value pair
* Query params appear after the question mark `(?)`
* This will fetch the user information whose id is = 123
* Syntax: `resource/?key=value`
* Example: `users/?id=123`

## Headers/Cookies
* Additional information sent with the request.
* Usually the authentication information, content type etc.
* Once cookie is set, it will be for the entire session.

## Note
Some folks say endpoint is the complete url like `https://google.com/images` however that's not right. Endpoint is only the path that points to the resource like `/images`. In swagger we see the endpoints and the GET/POST methods beside that. Also we might have the `qa` server or `prod` server but the end points do not change. Only the basepath or host changes.

## Reference
https://idratherbewriting.com/learnapidoc/docapis_resource_endpoints.html#:~:text=The%20full%20path%20that%20contains,%2Fsurfreport%2F%7BbeachId%7D%20).