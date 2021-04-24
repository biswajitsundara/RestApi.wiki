We can validate the api response using `hamcrest` library. 
* We can check the status code, verify if the value exists for the key
* Check if header contains specific value.

### Validate Field Value
<pre>
 JsonPath jp = new JsonPath(responseString);
 String actualValue = jp.getString(fieldname);
 assertThat(actualValue,equalTo(expvalue));
</pre>

### Validate Header Value
<pre>
String actualValue = response.getHeader(fieldname);
assertThat(actualValue,equalTo(expvalue));
</pre>

### Validate Status Code
<pre>
int actualStatusCode= response.getStatusCode()
assertThat(actualStatusCode,equalTo(expStatusCode));
</pre>

### Complete Code
<pre>
import static org.hamcrest.MatcherAssert.assertThat; 
import static org.hamcrest.Matchers.*;

import io.restassured.RestAssured;
import io.restassured.path.json.JsonPath;
import io.restassured.response.Response;
import io.restassured.response.ResponseBody;
import io.restassured.specification.RequestSpecification;

public class ResponseValidations {

	private static String responseString;
	private static Response response;

	public static void validateFields(String fieldname, String expvalue) {
		JsonPath jp = new JsonPath(responseString);
		String actualValue = jp.getString(fieldname);
		assertThat(actualValue,equalTo(expvalue));
		System.out.println("Value matched : Expected= "+expvalue +" Actual Value= "+actualValue);
	}

	public static void validateHeaders(String fieldname,String expvalue) {
		String actualValue = response.getHeader(fieldname);
		assertThat(actualValue,equalTo(expvalue));
		System.out.println("Value matched : Expected= "+expvalue +" Actual Value= "+actualValue);
	}

	public static void validateStatusCode(int statusCoode) {
		assertThat(response.getStatusCode(),equalTo(statusCoode));
	}

	public static void main(String[] args) {

		//1.Set the base URL
		RestAssured.baseURI = "https://rahulshettyacademy.com";

		//2.Create the request Object
		RequestSpecification httpRequest = RestAssured.given();

		//3.Add query parameter
		httpRequest.queryParam("key", "qaclick123");
		httpRequest.queryParam("place_id","2249b1dcb89cc331e1c7eadd1d908f6b");

		//4.Add header information
		httpRequest.header("ContentType","application/json");

		//5.Make the GET call and get response
		response = httpRequest.get("/maps/api/place/get/json");

		//6.Convert response body to string
		responseString = response.asString();


		//7.Validate Body contains text
		validateStatusCode(200);
		validateFields("name","Frontline house");
		validateHeaders("server","Apache/2.4.18 (Ubuntu)");

		System.out.println(responseString);

	}

}

</pre>