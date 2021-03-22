A payload in API is the actual data pack that is sent with the GET/POST method in HTTP
* It is the crucial information that you submit to the server when you are making an API request. 
* The payload can be sent or received in various formats, including JSON/XML
* The payload can be static or dynamic

## Static Payload
Lets say we want to create an employee using REST services. Basically we will have a json file with the employee information that we will send making a POST call. Static payload means the file is available and we will send the file as it is via the POST call and the employees will be created.

## Problems
There are problems in the static payload.
* Whenever we create an employee then the `id` will be generated. Next time if we try to create the same employee (using static) data then that's not going to work right? so one option is we need to cleanup after creating the employee each time.
* Lets say we have to create 100 employees then having 100 json files for each employee is too much to handle.

## Dynamic Payload
The solution is to go for `dynamic payload` and there are different ways to achieve it.
* **Parameterized Payload** - Have the payload strings in java class with variable names and as per the testcase assign the values them.
* **Using Hashmap** - Read the column values from excel and using hash map build the json payload
* **Serialization/De Serialization** - One of the most efficient and widely used approach using POJO classes  

## Parameterized Payload
Below is a simple example to use parameterized payload. Also lets say we want to create 100 employees then we don't have to add too much code. We can use testNG data provider. The data provider will return an array of the 2D string arrays and that will run multiple times and using this parameterized approach we can make 100 unique API calls.
<pre>
public class ParameterizedPayload {

  public static String getEmployeeInfo(String empName, String dob, String sex, int sal) {

    return "{\r\n" + 
             "   \"name\": \""+empName+"\",\r\n" + 
             "    \"dob\": \""+dob+"\",\r\n" + 
             "    \"sex\": \""+sex+"\",\r\n" + 
             "    \"salary\": "+sal+"\r\n" + 
           "}";
     }

     public static void main(String args[]) {

        httpRequest.body(getEmployeeInfo("Priyanka Jonas","19-Aug-1980","Female",3000));

     }
}

</pre>