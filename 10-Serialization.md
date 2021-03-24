Serialization comes to picture when we want to make a `POST` call. 
* RestAssured expects the body to contain data in JSON format 
* Using serialization technique we achieve that
* Serialization means to convert the java object to the string 
* We use POJO class

## Steps to Serialize 
* Create one object of the POJO class
* Initialize the fields using setter methods.
* Pass the object in the request body

## Serialization
Below is a simple example how we are setting the values using the setMethods and then passing the pojo class object to the request body. If we run the below code it will print a json string.

<pre>
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;


public class Message {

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

          Message m = new Message();
          m.setMessage("Hey Mark");
          m.setName("Robin");

          Gson gson = new GsonBuilder().setPrettyPrinting().create();

          String json = gson.toJson(m);
          System.out.println(json);

          //httpRequest.body(json);
     }

}
</pre>

