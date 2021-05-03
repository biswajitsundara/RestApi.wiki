We can design a data driven framework using Excel and JsonMap
* The excel sheet will have testcase name, the fieldnames
* We read the excel file based on the testcase name & create a map with the values
* In the request body pass the map

## Excel Sheet

| TC          | Bookname     | Price |
| :---------: | :----------: | :---: |
| BookPayLoad | Harry Potter | 283   |


## Data Table
<pre>
public class DataTable {

     public DataTable(String SheetName, String TestCaseName){

          //Set the variables
     }

     public List<String> getData(){

          List<String> data = new ArrayList<String>();

          //Scans the excel sheet & locate the testcase row
          //Then reads the column values and stores in the list

          return data;
     }

     public Map<String,Object> getDataMap(){

          Map<String,Object> data = new HashMap<String,Object>();

          //Scans the excel sheet & locate the testcase row
          //Then read the column name from the first row
          //read the column value and store it in the map
          
          return data;
     }
}
</pre>

## TestCase

<pre>
DataTable dataTable = new DataTable("ApiData","BookPayLoad");

List<String> data = dataTable.getData();
Map<String,Object> dataMap = new HashMap<String,Object>();

dataMap.put("Bookname",data.get(0));
dataMap.put("Price", data.get(1));

//httpRequest.body(dataMap)

Map<String, Object> dataMaps = dataTable.getDataMap();

//httpRequest.body(dataMaps)
</pre>


## Actual Test
<pre>
public class HashMapPayload {

     public static Map<String,Object> getPayLoad() {

          //This is a nested json so create a separate map
          Map<String, Object>  locationMap = new HashMap<>();
          locationMap.put("lat", "-38.383494");
          locationMap.put("lng", "33.427362");

          //This is an array in the json body
          Object[] typesArray = {"shoe park","shop"};

          //The map to hold all the fields and values
          Map<String, Object>  jsonAsMap = new HashMap<>();
          jsonAsMap.put("location", locationMap);
          jsonAsMap.put("accuracy", "50");
          jsonAsMap.put("name", "Frontline house");
          jsonAsMap.put("phone_number", "(+91) 983 893 3937");
          jsonAsMap.put("address", "29, side layout, cohen 09");
          jsonAsMap.put("types", typesArray);
          jsonAsMap.put("website", "http://google.com");
          jsonAsMap.put("language", "French-IN");

          return jsonAsMap;
     }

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
          httpRequest.body(getPayLoad());

          //6.Make the POST call and get response
          Response response = httpRequest.post("/maps/api/place/add/json");

          //7.Convert response body to string
          String resBodyString = response.getBody().asString();

          //8.Print response
          System.out.println(resBodyString);
     }

}
</pre>

Ref: https://github.com/rest-assured/rest-assured/wiki/Usage#create-json-from-a-hashmap