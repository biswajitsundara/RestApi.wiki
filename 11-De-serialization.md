De serialization comes to play when we map the http response to a java class.
* De serialization is the reverse process of serialization
* In serialization we send the data in the request to the server
* In De serialization we extract the data from the response and map to a pojo class
* The term Deserialization here means the conversion from the String form of JSON to a Class form

## Steps to Deserialize
* In the request body specify the response type `defaultParser(Parser.JSON)`
* Create object of the pojo class from the response `PlaceResponse pr = response.as(PlaceResponse.class)`
* Then extract the values using the object and getMethods.

## De serialization
<pre>
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;

public class Greeting {

     private String message;
     private String name;
     public String getMessage() {
          return message;
     }
     public void setMessage(String message) {
          this.message = message;
     }
     public String getName() {
          return name;
     }
     public void setName(String name) {
          this.name = name;
     }


     public static void main(String args[]) {

          String jsonResponse = "{\r\n" + 
                    "  \"message\": \"Hey Mark\",\r\n" + 
                    "  \"name\": \"Robin\"\r\n" + 
                    "}";
          
          Gson gson = new Gson();          
          Greeting grt = gson.fromJson(jsonResponse, Greeting.class);

          System.out.println(grt.getName());
          System.out.println(grt.getMessage());
     }
}
</pre>