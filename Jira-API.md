We can download and test JIRA rest api

## Install
* Search Jira Download
* Download Jira Software Server | Atlassian
* https://www.atlassian.com/software/jira/download
* Click on Installer
* Give next -> next (don't change anything)
* This will be trial version for 30 days
* After installation -> Select set it up for me
* The user name and password are what you set during installation

## Accessing Application
* Post installation, check https://localhost:8080
* It gets installed a window service, so you can enable and disable
* Task Manager -> Services -> Jira Service
* Go to program files -> JIRA folder and start and stop service also

## Authentication
* JIRA follows the cookie based authentication
* Hit the URL http://jira.example.com:8090/jira/rest/auth/1/session
* With post pay load as "{ "username": "myuser", "password": "mypassword" }"
* It gives Session id in the response.
* In the sub subsequent requests, pass the session id in the header
* headers: {cookie: JSESSIONID=6E3487971234567896704A9EB4AE501F}   
* Ref - https://developer.atlassian.com/server/jira/platform/cookie-based-authentication/

## Create Issue
* url = http://localhost:8080/rest/api/2/issue
* headers = Cookie : the session id, content-Type : application/json
* method = POST
* Body payload
<pre>
{
    "fields": {
       "project":
       {
          "key": "TEST"
       },
       "summary": "REST ye merry gentlemen.",
       "description": "Creating of an issue using project keys and issue type names using the REST API",
       "issuetype": {
          "name": "Bug"
       }
   }
}
</pre>
* Every Jira project has a name and key. The key of the project used here is TEST
* Once we hit the end point, it will generate a response with the issue id
* Ref - https://developer.atlassian.com/server/jira/platform/jira-rest-api-examples/ 

## Get Issue
* We can fetch the issue details using the issue id
* Method = GET
* url = http://localhost:8080/rest/api/2/issue/{IssueId or Key}
* From the response we can get the status, assignee, priority etc.
* We can also search using the status, assignee also, check the documentation.

## Delete Issue
* Use the same url that we use to fetch issue
* url = http://localhost:8080/rest/api/2/issue/{IssueId or Key}
* Method = DELETE

### Update Issue
* Let's say we want to update comment on existing issues
* url = http://localhost:8081/rest/api/2/issue/{IssueId or Key}
* Method = PUT
* Use header information same as POST method
* Body payload 
<pre>
{
   "update": {
   "description": [
         {
            "set": "JIRA should also come with a free pony"
         }
      ],
      "comment": [
         {
            "add": {
               "body": "This request was originally written in French, which most of our developers can't read"
            }
         }
      ]
   }
}
</pre>