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