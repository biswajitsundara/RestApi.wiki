## Rest Architecture
<pre>
 ______________________               ___________________
|   ________________   |             |                   |
|  |                |  |             |                   |                ________________
|  | Android App    |  |             |   GET             |               |                |
|  |________________|  |             |                   |               |                |
|                      |             |   POST            |               |                |
|                      |             |                   |               |                |
|   ________________   |  json/xml   |   DELETE          |  http/s       |                | 
|  |                |  | ----------> |                   | <-------->    |   Database     |
|  | IOS App        |  |   request   |   PUT             |               |                |
|  |________________|  |             |                   |               |   App Server   |
|                      |   json/xml  |   PATCH           |               |                |
|                      | <---------- |                   |               |                | 
|   ________________   |   response  |   Custom Params   |               |                |
|  |                |  |             |                   |               |________________|                 
|  | Browser/Web    |  |             |                   |
|  |________________|  |             |   HTTP Methods    |                     Backend
|     REST Clients     |             |                   | 
|______________________|             |___________________|  

    Application Layer                    Middle Layer
       Frint End                             API 

</pre>