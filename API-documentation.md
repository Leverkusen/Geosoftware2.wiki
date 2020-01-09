# 0 Preface

Version 1.0 (v1)

**History of changes**

1. 29.01.2020 - 1.0 (v1) - Initial version

**Base URL**

Base URL of the API is `http://<domain>/api/v1/`

# 1 weatherevents in Germany from DWD (Deutscher Wetterdienst)
### 1.1 GET all weatherevents
This endpoint gives extreme weather data from DWD (Deutscher Wetterdienst) for whole Germany.
It gives polygons of citys and districst in which extreme weathers are predicted.
For more information see [link folgt](https://www.dwd.de/DE/Home/home_node.html).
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
# 2 Twitter
### 2.1 GET all tweets with geotag from Twitter API
This endpoint gives all tweets from the twitter API in Germany that are geolocated.
If the Twitter API is not accessible, the endpoint should response cashed data, if available.
#### Request
```
POST /twitter/tweets
```
#### Response
```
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
### 3.1 GET all Instagram posts from Instagram API
#### Request
This endpoint gives all Instagram post from all users of which we have the token.
```
POST /instagram/post
```
#### Response
```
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
}
```