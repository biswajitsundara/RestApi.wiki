Here we will see serialization and de serialization in one test. 
* The scenario is `add place`
* First we will set the values in pojo class and pass the object
* Then we will map the response to another pojo class and validate it.

### AddPlace.java
<pre>
import io.restassured.RestAssured;
import io.restassured.parsing.Parser;
import io.restassured.response.Response;
import io.restassured.response.ResponseBody;
import io.restassured.specification.RequestSpecification;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.util.ArrayList;
import java.util.List;  


public class AddPlace {

    public static void main(String args[]) {

        //1.Set the base URL
        RestAssured.baseURI = "https://rahulshettyacademy.com";

        //2.Create the request Object
        RequestSpecification httpRequest = RestAssured.given();

        //3.Add query parameter
        httpRequest.queryParam("key", "qaclick123");

        //4.Add header information
        httpRequest.header("ContentType","application/json");
        
        //5.Serialize the payload and add it in body
        httpRequest.body(PlaceBuilder.getPayLoad()).expect().defaultParser(Parser.JSON);

        //6.Make the POST call and get response
        Response response = httpRequest.post("/maps/api/place/add/json");
        
        //7.Deserialize the response
        PlaceResponse pr = response.as(PlaceResponse.class);
        System.out.println(pr.getPlace_id());       
    }
}
</pre>

### PlaceBuilder.java
<pre>
import java.util.ArrayList;
import java.util.List;

public class PlaceBuilder {

    public static Place getPayLoad() {
        
        Place place = new Place();
        place.setAccuracy("50");
        place.setName("Frontline house");
        place.setLanguage("French-IN");
        place.setPhone_number("(+91) 983 893 3937");
        place.setWebsite("http://google.com");
        
        List<String> typeList = new ArrayList<String>();
        typeList.add("shoe park");
        typeList.add("shop");
        
        Location loc = new Location();
        loc.setLat(-38.383494);
        loc.setLng(33.427362);
        
        place.setTypes(typeList);
        place.setLocation(loc);
        
        return place;
    }
}
</pre>

### Location.java
<pre>
public class Location {

   private double lat;
   private double lng;
   public double getLat() {
      return lat;
   }
   public void setLat(double lat) {
      this.lat = lat;
   }
   public double getLng() {
      return lng;
   }
   public void setLng(double lng) {
      this.lng = lng;
   }
}
</pre> 

### Place.java
<pre>
import java.util.List;

public class Place {

    private String accuracy;
    private String name;
    private String phone_number;
    private String address;
    private String website;
    private String language;
    private Location location;
    private List<String> types;
    
    public String getAccuracy() {
        return accuracy;
    }
    public void setAccuracy(String accuracy) {
        this.accuracy = accuracy;
    }
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    public String getPhone_number() {
        return phone_number;
    }
    public void setPhone_number(String phone_number) {
        this.phone_number = phone_number;
    }
    public String getAddress() {
        return address;
    }
    public void setAddress(String address) {
        this.address = address;
    }
    public String getWebsite() {
        return website;
    }
    public void setWebsite(String website) {
        this.website = website;
    }
    public String getLanguage() {
        return language;
    }
    public void setLanguage(String language) {
        this.language = language;
    }
    public Location getLocation() {
        return location;
    }
    public void setLocation(Location location) {
        this.location = location;
    }
    public List<String> getTypes() {
        return types;
    }
    public void setTypes(List<String> types) {
        this.types = types;
    }   
}
</pre>

### PlaceResponse.java
<pre>
public class PlaceResponse {

     private String status;
     private String place_id;
     private String scope;
     private String reference;
     private String id;
     public String getStatus() {
          return status;
     }
     public void setStatus(String status) {
          this.status = status;
     }
     public String getPlace_id() {
          return place_id;
     }
     public void setPlace_id(String place_id) {
          this.place_id = place_id;
     }
     public String getScope() {
          return scope;
     }
     public void setScope(String scope) {
          this.scope = scope;
     }
     public String getReference() {
          return reference;
     }
     public void setReference(String reference) {
          this.reference = reference;
     }
     public String getId() {
          return id;
     }
     public void setId(String id) {
          this.id = id;
     }
}
</pre>