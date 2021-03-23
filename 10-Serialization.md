Rest Assured expects the body in the JSON format and the response also. 
* Serialization means to convert the java object to the string 
* De-serialization is the reverse process (string to object)
* Using POJO classes we can achieve this.

## Serialization
Lets see how can we achieve serialization using the POJO classes. Here the setMethods are used to set the values.
<pre>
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
          m.setMessage("Robin");
          
          httpRequest.body(m);
     }

}
</pre>

## De Serialization
In De Serialization the response will be mapped to the class object and using the getMethods we can fetch the values.

## Libraries
We need to have following libraries 
* GSON (or Jackson for JSON)
* Jaxb (for XML)