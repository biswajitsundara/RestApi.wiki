REST stands for REpresentational State Transfer
* REST is an architectural pattern having 6 constraints.
* REST API/Restful Service implements that pattern

### What is API
API stands for Application Programming Interface, which is intermediary that allows two applications to talk to each other. For example Selenium API takes the command from the test script and sends the command to the web browser and then sends back the response to the test script. Here it acts as an intermediate between test script and web browser.

### What is WebService
WebService simply means a service that's available over internet/web. Example - RESTFul webservices, SOAP webservices. 

### Difference between API and WebService
API means an interface between systems that helps to exchange data/commands and if we put that API over web as the client/server model and following http protocol then that will become webservice. That's why its said all webservices are APIs however not all APIs are webservices.

###  Difference between REST API and RESTful API?
No difference. both are same however there's difference between REST and Restful/REST API.

###  Difference between REST and RESTful API?
`REST` stands for Representational State Transfer and It's an architectural pattern for creating web services.
A `RESTful service` is one that implements that pattern.

### Rest Assured
Rest-Assured is a Java-based library that is used to test RESTful Web Services
* Simply we can say Rest Assured is a jar file that we need to test REST APIs.
* REST API defines a set of operations those can be performed to send requests and receive response from the server via HTTP Protocol. 

### EndPoint
API endpoint is a point at which the interface allows two software programs to communicate with each other. Lets say one program wants to retrieve data from another program then the API will ask the end point/the location or the point from where the data should be fetched and pass that information to the other program. Whether the data is retrieved or not, it will send back the response.

The structure of end point = `{domain/host/baseUrl}/{resource}?{parameters if any}`
<br>Example: https://mycompany.com/users?id=234

The domain/host is also called as baseURL and the parameters as query parameters.

### Query Parameters
API Query parameters can be defined as the optional key-value pairs that appear after the question mark in the URL. They are extensions of the URL that are used to help define specific content or actions based on the data being passed.
<br>Example - In the above url, we are passing the id information to filter out the resource and send the details of the users whose id is 234