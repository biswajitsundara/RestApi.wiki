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
* We know each endpoint can be accessed using a http method
* So use the http method to access the URL
* This means it will hit the endpoint in the server and generate a response. 
* Example: https://instagram.com/users/self/folows

## Note
Some folks say endpoint is the complete url like `https://google.com/images` however that's not right. Endpoint is only the path that points to the resource like `/images`. In swagger we see the endpoints and the GET/POST methods beside that. Also we might have the `qa` server or `prod` server but the end points do not change. Only the basepath or host changes.

## Reference
https://idratherbewriting.com/learnapidoc/docapis_resource_endpoints.html#:~:text=The%20full%20path%20that%20contains,%2Fsurfreport%2F%7BbeachId%7D%20).