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
                                                     Database 
 </pre>

## REST Constraints
expand
