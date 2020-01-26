# 0 Preface

Version 1.0 (v1)

**History of changes**

1. 29.01.2020 - 1.0 (v1) - Initial version

**Base URL**

Base URL of the API is `http://<domain>/api/v1/`

# 1 Weather Warnings in Germany from DWD (Deutscher Wetterdienst)
### 1.1 GET all extreme weather events
This endpoint provides data about extreme weather events in Germany obtained by DWD ("Deutscher Wetterdienst").
It returns polygons of those districts for which extreme weather phenomenons are predicted. 
For more information see [DWD](https://www.dwd.de/DE/Home/home_node.html).
#### Request
```
GET /dwd/warnings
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
GET /twitter/:language/:keyword
```
possible values for :language

  -__englisch:__ only show englisch tweets<br/>
  -__deutsch:__ only show german tweets</br>
  -__all:__ all tweets without language filter</br>
    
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
 error\_message: <String>
 wenn gecashte Daten in der DB liegen, sollen diese aufgerufen werden
}
```
# 3 Instagram
# NOT YET IMPLEMENTED
### 3.1 GET all Instagram posts from Instagram API
#### Request
This endpoint gives all Instagram post from all users of which the app has got the Instagram-token.
```
GET /instagram/posts
```
#### Response
not yet implemented

### 3.1 GET users authentication
#### Request
This endpoint gets the authentication by one user.
```
GET /instagram/:user
```
#### Response
not yet implemented

### 3.3 PUT a Instagram User authentication
#### Request
This endpoint puts a users authentication to the app, that the app has access to its data.
```
PUT /instagram/:user
```
#### Response
not yet implemented

### 3.4 DELETE a Instagram Users authentication 
#### Request
This endpoint deletes a users authentication
```
DELETE /instagram/:user
```
#### Response
not yet implemented

# 4 Flickr
### 4.1 GET all Flickr pictures in Germany
#### Request
This endpoint gives all public Flickr pictures that has a geotag and is located in Germany. The bbox, set for this request got following coordinates (lower-left corner and upper right corner) 

```
GET /flickr
```
##### arguments
  -__bbox__ (required)all tweets without language filter
  -__reload__ (optional)all tweets without language filter
  -__group\_id__ (optional)all tweets without language filter
    The id of the group who's pool you which to get the photo list for. The group\_id will saved with the picture.
    Default: No group\_id. Every public picture in the given bbox will be given and the grou\_id will be set to emtpy 
    String. Following group\_id searches will update this parameter if it's the same picture.

#### Response
on success:
```
HTTP 1.1 200 OK
[{
  "photo_id":String,
  "user_id":String,
  "user_name": String
  "group_id": String
  "title": String,
  "description": String,
  "latitude": String,
  "longitude": String,
  "url": String,
  "timestamp: Date
 },
 {
  ...
 }]  

```
on failure/error:
```
HTTP 1.1 500 Internal Server Error
{
 error_message: <String>
}
```
Excample
"http://www.flickr.com/photos/..."