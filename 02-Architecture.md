## Rest Architecture
<pre>
 ______________________               ___________________
|                      |             |                   |             ________________
|    Android App       |  json/xml   |   GET / POST      |            |                |
|                      | ----------&gt; |                   |            |                |
|    IOS App           |  request    |   PUT / DELETE    |            |  Database      |
|                      |             |                   |            |                |
|    Browser/Web       |  json/xml   |   Custom Params   |  http/s    |  App Server    | 
|                      | &lt;---------- |                   | &lt;--------&gt; |   Database     |
|  (REST Clients       |  response   |   Http Methods    |            |________________|                
|______________________|             |___________________| 
    Application Layer                    Middle Layer                    Backend Layer
       Frint End                             API 
</pre>

## Example
Hotels.com displays rooms availability for different hotels. Now if someone wants to book Mariott hotel on so and so date then Hotels.com needs to check if the room is available for the date or not.

**Challenges**
* Mariott hotel can't expose or give access to their complete code/database to Hotels.com
* The technology in which Mariott.com & Hotel.com are built might not be same (e.g angular vs non angular)
* Mariott might have signed up with other vendors like make my trip, yatra etc and they can't open up their system to everyone.
* Mariott system front end and backend also might not be in same technology
* If we don't use API concept then if front end is designed in typescript then backend code also needs to be in typescript

**Resolution**
* API resolves the issue by acting as an intermediary between Hotels.com and Mariott.com
* Also it helps Hotels.com to expand their catalog by adding or removing hotels easily

**How it works**
* Hotels.com sends Http request -> Mariott API sends response.
* We will send the request or receive the response in either JSON or XML format
* The API sends the request to the backend code which interacts with the database.
* The API sends response to the front end and it gets displayed on UI  
 <pre>Hotels.com --------> Mariott API ---------> Mariott Backend Code
                                                       |
                                                       v                                                       
                                                     Database 
 </pre>

## REST Constraints
There are 6 constraints that makes any API truly Restful.

**Client Server**
* The REST application should have a client-server architecture
* Client & Servers are separated or decoupled
* So they both can evolve independently 
* Means client can move from one version to another without disturbing the server and vice versa.
* Clients need not to worry about the business logic/data access.
* Servers need not to worry about the front end UI   

**Stateless**
* The server doesn't store any state/session information of the clients
* Clients can store the session information. 
* All the information is contained in the request.
* We can understand what is it doing just by looking at the request as there's no state involved.
* One down side is, it consumes more network bandwidth since all information has to be sent always.

**Cache**
* When a server sends response then it specifies if this is cacheable and for how long.
* Due to this feature, the subsequent requests need not go to server and retrieved from cache.
* This reduces the network latency
* Down side is sometimes users have to deal with stale data.

**Unfirm Interface**
* This is a key differentiator between REST and non REST API
* Different type of application (web, mobile app etc) need an uniform way of interacting with server.

There are basically 4 elements
* Identification Of Resource (by url e.g api/users/1)
* Manipulation of resource through representation (json response is a representation)
* Self descriptive message for each request (all the details should be in the request)
* HATEOS (Hypermedia As The Engine Of application State) - Mention links of each response so other resource can be retrieved.

**Layred System**
* The architecture should be composed of layers
* Each layer is responsible for specific function
* One layer is not aware of another layer except the immediate layer
* Limits the complexity since layers are decoupled.
* Advantage is security. If one layer is attacked then other layers can be safe.
* Disadvantage is the network latency

**Code on Demand**
* Optional constraint
* In addition to the data, it can provide executable codes to the client
* Due to this it has severe security threats.