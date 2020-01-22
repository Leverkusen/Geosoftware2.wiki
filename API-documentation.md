# 0 Preface

Version 1.0 (v1)

**History of changes**

1. 29.01.2020 - 1.0 (v1) - Initial version

**Base URL**

Base URL of the API is `http://<domain>/api/v1/`

# 1 Weather Events in Germany from DWD (Deutscher Wetterdienst)
### 1.1 GET all extreme weather events
This endpoint provides data about extreme weather events in Germany obtained by DWD ("Deutscher Wetterdienst").
It returns polygons of those districts for which extreme weather phenomenons are predicted. 
For more information see [DWD](https://www.dwd.de/DE/Home/home_node.html).
#### Request
```
GET /dwd/events
```
#### Response

on success:
```
HTTP 1.1 200 OK
{"weatherevents":[
  {
  }
 ]
}
```
on failure/error:
```
HTTP 1.1 500 Internal Server Error
{
 error_message: <String>
}
```
### 1.2 GET precipitation data
This endpoint provides data about precipitation in Germany obtained by DWD ("Deutscher Wetterdienst").
#### Request
```
GET /dwd/radar
```
#### Response

on success:
```
HTTP 1.1 200 OK
{"weatherevents":[
  {
  }
 ]
}
```
on failure/error:
```
HTTP 1.1 500 Internal Server Error
{
 error_message: <String>
}
```
# 2 Twitter
### 2.1 GET The latest geotagged tweets posted in Germany
This endpoint provides the latest tweets from the Twitter API in Germany that are geolocated.
If the Twitter API is not accessible the endpoint returns the latest cached tweets.
#### Request
```
GET /twitter/tweets
```
#### Response

on success:
```
HTTP 1.1 200 OK
{"tweets":[
  {
  }
 ]
}
```
on failure/error:
```
HTTP 1.1 500 Internal Server Error
{
 error_message: <String>
 wenn gecashte Daten in der DB liegen, sollen diese aufgerufen werden
}
```
### 2.2 GET The latest geotagged tweets posted in Germany with a certain language and containing a certain keyword
This endpoint gives all tweets from the twitter API in Germany that are geolocated.
Furthermore the tweets are filtered by a keyword and by a language
If the Twitter API is not accessible the endpoint returns the latest cached tweets.
#### Request
```
POST /twitter/:language/:keyword
```
possible values for :language
     value    | meaning
 ------------- |-------------
 englisch      | only englisch tweets 
german    | only german tweets      
 all | all tweets without language filter      
#### Response

on success:
```
HTTP 1.1 200 OK
{"tweets":[
  {
  }
 ]
}
```
on failure/error:
```
HTTP 1.1 500 Internal Server Error
{
 error_message: <String>
 wenn gecashte Daten in der DB liegen, sollen diese aufgerufen werden
}
```
# 3 Instagram
# NOT YET IMPLEMENTED
### 3.1 GET all Instagram posts from Instagram API
#### Request
This endpoint gives all Instagram post from all users of which we have the token.
```
GET /instagram/posts
```
#### Response

on success:
```
HTTP 1.1 200 OK
{"instagram":[
  {
  }
 ]
}
```
on failure/error:
```
HTTP 1.1 500 Internal Server Error
{
 error_message: <String>
}
```
### 3.1 GET userdata from database
#### Request
This endpoint
```
GET /instagram/:user
```
#### Response

on success:
```
HTTP 1.1 200 OK
{"instagram":[
  {
  }
 ]
}
```
on failure/error:
```
HTTP 1.1 500 Internal Server Error
{
 error_message: <String>
}
```
### 3.3 PUT a Instagram User Data to Database
#### Request
This endpoint puts a user from the database
```
PUT /instagram/:user
```
#### Response

on success:
```
HTTP 1.1 200 OK
{"instagram":[
  {
  }
 ]
}
```
on failure/error:
```
HTTP 1.1 500 Internal Server Error
{
 error_message: <String>
}
```
### 3.4 DELETE a Instagram User Data from Database
#### Request
This endpoint deletes a user from the database
```
DELETE /instagram/:user
```
#### Response

on success:
```
HTTP 1.1 200 OK
{"instagram":[
  {
  }
 ]
}
```
on failure/error:
```
HTTP 1.1 500 Internal Server Error
{
 error_message: <String>
}
```