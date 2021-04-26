Spec builders are used to optimize the code in rest assured. 
* Two spec builders are there `RequestSpecBuilder` & `ResponseSpecBuilder`
* Both are `classes` in Rest Assured
* We can set the common things like setCookies,headers, authentication to request spec builders
* Similarly the status code check, contentType can be validated using response spec builders
* Then we just need to use that spec builder for different tests
* This way we don't have to repeat things again and again

## The code
<pre>
import org.testng.annotations.BeforeTest;
import org.testng.annotations.Test;

import io.restassured.RestAssured;
import io.restassured.builder.RequestSpecBuilder;
import io.restassured.builder.ResponseSpecBuilder;
import io.restassured.http.ContentType;
import io.restassured.response.Response;
import io.restassured.response.ValidatableResponse;
import io.restassured.specification.RequestSpecification;
import io.restassured.specification.ResponseSpecification;

public class SpecBuilderTest {

     RequestSpecification reqspec;
     ResponseSpecification resspec;

     @BeforeTest
     public void setup() {
          RequestSpecBuilder reqbuilder = new RequestSpecBuilder();
          reqbuilder.setBaseUri("https://rahulshettyacademy.com");
          reqbuilder.addQueryParam("key", "qaclick123");
          reqbuilder.setContentType(ContentType.JSON);
          reqspec = reqbuilder.build();

          ResponseSpecBuilder resbuilder = new ResponseSpecBuilder();
          resbuilder.expectStatusCode(200);
          resbuilder.expectContentType(ContentType.JSON);
          resspec = resbuilder.build();

     }


     public static String getPlaceData() {
          return "{\r\n" + 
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
                    "}";
     }


     @Test
     public void addPlace() {

          RequestSpecification spec = RestAssured.given().spec(reqspec);
          spec.body(getPlaceData());
          Response resp = spec.post("/maps/api/place/add/json");
          ValidatableResponse res = resp.then().spec(resspec);

          System.out.println(resp.asPrettyString());
     }

     @Test
     public void getPlace() {

          RequestSpecification spec = RestAssured.given().spec(reqspec);
          spec.queryParam("place_id","2249b1dcb89cc331e1c7eadd1d908f6b");
          Response resp = spec.get("/maps/api/place/get/json");
          ValidatableResponse res = resp.then().spec(resspec);

          System.out.println(resp.asPrettyString());
     }
}
</pre>

