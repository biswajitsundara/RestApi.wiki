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