Postman is a good API client using which we can test APIs manually. In real time the first step is to test the API manually using Postman and then go for automation. Lets look into the CRUD operation using postman.

## How to install
* Download the desktop application - https://www.postman.com/downloads/
* first it will ask you to signup and then you can use it
* There's web plugin too
* However never use web plugin in your project, that's a security breach.
* Always prefer postman desktop app.

## Create a project
* Go to Left Side nav bar and select tab `Collections`
* Click on `New Collection`
* Give the project name `Demo_Project` and click on `Create`
* The project folder will appear on the left side nav bar

## Create a request
* Hover on the created project folder
* You will see three dots, click on it
* It will open up a menu -> Click 'Add request'
* It will open up a dialog to enter the name
* Then click on 'Save To..' button

## Create POST request
* Create a request with name `AddPlace`
* Then click on the request on the side bar to fill details
* By default we will see the method as 'GET'. Change it to `POST`
* Enter the base url in the next text box as `https://rahulshettyacademy.com`
* Append the resource in the url as `/maps/api/place/add/json`
* Under the key column enter the text `Key`
* Under the value column enter text `qaclick123`
* Then go to `body` tab
* Select data as `raw`
* By default the content type will show text, change it to `JSON`
* Then add the data in the text area
* As we have added the content type, we will see an entry is added under headers `Content-Type=application/json`
* Click on `Send`

## Validating the Response
Compare the response with the sample response you have
* It should have a status field "status":"OK"
* It should have place field "place_id": "fdfsdfs42342342"
* Postman tool will also display the status of the request. If it's 200 then OK

## Create GET request
* Create another request under that project `GetPlace`
* Select the method `GET`
* Enter the base url = `https://rahulshettyacademy.com`
* Append the resource = `/maps/api/place/get/json` 
* Enter the query parameter `key=qaclick123`
* Enter another query parameter `place_id=fdfsdfs42342342`
* Click on `Send`
* It will fetch the details of that particular place.

## Create DELETE request
* Create another request under that project `RemovePlace`
* Select the method 'DELETE'
* Enter the base url = `https://rahulshettyacademy.com`
* Append the resource = `/maps/api/place/delete/json` 
* Enter the query parameter `key=qaclick123`
* Go to body and select type as `raw` and content type as `json`
* Add the body `{ "place_id":"fdfsdfs42342342"}`
* click on `Send`
* It will give a response as `status=OK`
* Please note, we can also use `POST` call instead of `DELETE` call
* It depends on how the API is designed. In real time mostly `POST` is used.

## Create UPDATE request
* Create another request under that project `UpdatePlace`
* Select the method `PUT`
* Enter the base url = `https://rahulshettyacademy.com`
* Append the resource = `/maps/api/place/update/json` 
* Enter the query parameter `key=qaclick123`
* Let's say we want to update the address field
* Then add the body
<pre>
{
 "place_id":"bac4af5178c080f88a125a520e268d6e",
 "address":"70 Summer walk, USA",
 "key":"qaclick123"
}
</pre> 
* And we will get the response as
<pre>{
  "msg": "Address successfully updated"
}
</pre> 
* Please note, in real time `POST` is also used instead of `PUT`
* Again it depends on how the API is designed.

