## Making POST call
<pre>
import io.restassured.RestAssured;
import io.restassured.response.Response;
import io.restassured.response.ResponseBody;
import io.restassured.specification.RequestSpecification;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;  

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

        //5.Add body
        httpRequest.body("{\r\n" + 
                "  \"location\": {\r\n" + 
                "    \"lat\": -38.383494,\r\n" + 
                "    \"lng\": 33.427362\r\n" + 
                "  },\r\n" + 
                "  \"accuracy\": 50,\r\n" + 
                "  \"name\": \"Frontline house\",\r\n" + 
                "  \"phone_number\": \"(+91) 983 893 3937\",\r\n" + 
                "  \"address\": \"29, side layout, cohen 09\",\r\n" + 
                "  \"types\": [\r\n" + 
                "    \"shoe park\",\r\n" + 
                "    \"shop\"\r\n" + 
                "  ],\r\n" + 
                "  \"website\": \"http://google.com\",\r\n" + 
                "  \"language\": \"French-IN\"\r\n" + 
                "}");

        //6.Make the POST call and get response
        Response response = httpRequest.post("/maps/api/place/add/json");

        //7.Validate status code
        assertEquals(response.getStatusCode(), 200);

        //8.Save response body
        ResponseBody resBody = response.getBody();

        //9.Convert response body to string
        String resBodyString = resBody.asString();

        //10.Validate Body contains text
        assertTrue(resBodyString.contains("place_id"));

        //11.Print response
        System.out.println(resBodyString);

    }
}
</pre>


## Making GET call
<pre>
import io.restassured.RestAssured;
import io.restassured.response.Response;
import io.restassured.response.ResponseBody;
import io.restassured.specification.RequestSpecification;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;  

public class GetPlace {

      public static void main(String args[]) {

      //1.Set the base URL
      RestAssured.baseURI = "https://rahulshettyacademy.com";

      //2.Create the request Object
      RequestSpecification httpRequest = RestAssured.given();

      //3.Add query parameter
      httpRequest.queryParam("key", "qaclick123");
      httpRequest.queryParam("place_id","2249b1dcb89cc331e1c7eadd1d908f6b");

      //4.Add header information
      httpRequest.header("ContentType","application/json");


      //6.Make the POST call and get response
      Response response = httpRequest.get("/maps/api/place/get/json");

      //7.Validate status code
      assertEquals(response.getStatusCode(), 200);

      //8.Save response body
      ResponseBody resBody = response.getBody();

      //9.Convert response body to string
      String resBodyString = resBody.asString();

      //10.Validate Body contains text
      assertTrue(resBodyString.contains("address"));

      //11.Print response
      System.out.println(resBodyString);

    }
}
</pre>

## Making PUT call
<pre>
import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.containsString;
import io.restassured.RestAssured;
import io.restassured.path.json.JsonPath;
import io.restassured.response.Response;
import io.restassured.specification.RequestSpecification;

public class UpdatePlace {

     public static void main(String[] args) {

     //1.Set the base URL
     RestAssured.baseURI = "https://rahulshettyacademy.com";

     //2.Create the request Object
     RequestSpecification httpRequest = RestAssured.given();

     //3.Add query parameter
     httpRequest.queryParam("key", "qaclick123");

     //4.Add header information
     httpRequest.header("ContentType","application/json");

     //5.Add body
     httpRequest.body("{\r\n" + 
          "  \"location\": {\r\n" + 
          "    \"lat\": -38.383494,\r\n" + 
          "    \"lng\": 33.427362\r\n" + 
          "  },\r\n" + 
          "  \"accuracy\": 50,\r\n" + 
          "  \"name\": \"Frontline house\",\r\n" + 
          "  \"phone_number\": \"(+91) 983 893 3937\",\r\n" + 
          "  \"address\": \"29, side layout, cohen 09\",\r\n" + 
          "  \"types\": [\r\n" + 
          "    \"shoe park\",\r\n" + 
          "    \"shop\"\r\n" + 
          "  ],\r\n" + 
          "  \"website\": \"http://google.com\",\r\n" + 
          "  \"language\": \"French-IN\"\r\n" + 
          "}");

     //6.Make the POST call and get response
     Response response = httpRequest.post("/maps/api/place/add/json");


     //7.Convert response body to string
     String resBodyString = response.asString();


     //8.Print response
     System.out.println(resBodyString);


     //9. Fetch the place id and save it 
     JsonPath js= new JsonPath(resBodyString);
     String placeid= js.getString("place_id");
     System.out.println(placeid);


     //10.Update request
     RequestSpecification httpRequest1 = RestAssured.given();
     httpRequest1.queryParam("key", "qaclick123");
     httpRequest1.header("ContentType","application/json");
     
     httpRequest1.body("{\r\n" + 
          "\"place_id\":\""+placeid+"\",\r\n" + 
          "\"address\":\"70 Summer walk bis, USA\",\r\n" + 
          "\"key\":\"qaclick123\"\r\n" + 
          "}");
     
     Response response1 = httpRequest1.put("/maps/api/place/update/json");
     String respString = response1.asString();
     assertThat(respString,containsString("Address successfully updated"));
     System.out.println(response1.asString());

   }

}
</pre>