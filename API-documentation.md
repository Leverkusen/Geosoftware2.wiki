# 0 Preface

Version 1.0 (v1)

**History of changes**

1. 29.01.2020 - 1.0 (v1) - Initial version

**Base URL**

Base URL of the API is `http://<domain>/api/v1/`

# 1 Weather Warnings in Germany from DWD (Deutscher Wetterdienst)
### 1.1 Request warnings
This endpoint requests weather warnings for each county/district in Germany from DWD's Web Feature Service and stores it in our internal database. <br><br>
For more information visit the [DWD Geoserver](https://maps.dwd.de/geoserver/web/). <br><br>
[Here](https://maps.dwd.de/geoserver/dwd/wms?service=WMS&version=1.1.0&request=GetMap&layers=dwd%3AWarnungen_Landkreise&bbox=5.0%2C47.0%2C16.0%2C55.25&width=768&height=576&srs=EPSG%3A4326&format=application/openlayers) you can find a preview of the provided data.
#### Request
```
POST '/dwd/events/init'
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
### 1.2 Load warnings
This endpoint loads the data about weather warnings from our internal database.
#### Request
```
GET 'dwd/events/warnings'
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
# 2 Radar precipitation data in Germany from DWD (Deutscher Wetterdienst)
# NOT YET IMPLEMENTED
### 2.1 Request precipitation data
This endpoint requests precipitation data in Germany from DWD's Web Map Service and stores it in our internal database. <br><br>
For more information visit the [DWD Geoserver](https://maps.dwd.de/geoserver/web/). <br><br>
[Here](https://maps.dwd.de/geoserver/dwd/wms?service=WMS&version=1.1.0&request=GetMap&layers=dwd%3AFX-Produkt&bbox=-523.462%2C-4658.645%2C376.538%2C-3758.645&width=767&height=768&srs=EPSG%3A1000001&format=application/openlayers) you can find a preview of provided the data.
#### Request
```
POST '/dwd/radar/init'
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
### 2.2 Load precipitation data
This endpoint loads the data about weather precipitation data from our internal database.
#### Request
```
GET 'dwd/radar/precipitation'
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
# 3 Twitter
### 3.1 Request the latest geotagged tweets in Germany from Twitter's Search API
This endpoint provides tweets from Twitter's Search API and stores them in our database. <br> <br>
For more information visit the [Twitter Search API documentation](https://developer.twitter.com/en/docs/tweets/search/api-reference/get-search-tweets).
#### Request
```
POST /twitter/init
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
### 3.2 Load tweets 
This endpoint provides the latest tweets from our database. The provided tweets will be spatially filtered by including only those which are located within warning locations.
#### Request
```
GET /twitter/tweets
```
##### arguments
* __bbox__ (optional)
   Filter the response with an BoudingBox. Only gives back the points within this. An array of four values. [lowerleftcorner.longitude, lowerleftcorner.latitude, upperright.longitude, upperright.latitude]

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
# 4 Instagram
# NOT YET IMPLEMENTED
### 4.1 GET all Instagram posts from Instagram API
#### Request
This endpoint gives all Instagram post from all users of which the app has got the Instagram-token.
```
GET /instagram/posts
```
#### Response
not yet implemented

### 4.1 GET users authentication
#### Request
This endpoint gets the authentication by one user.
```
GET /instagram/:user
```
#### Response
not yet implemented

### 4.2 PUT a Instagram User authentication
#### Request
This endpoint puts a users authentication to the app, that the app has access to its data.
```
PUT /instagram/:user
```
#### Response
not yet implemented

### 4.3 DELETE a Instagram Users authentication 
#### Request
This endpoint deletes a users authentication
```
DELETE /instagram/:user
```
#### Response
not yet implemented

# 5 Flickr
### 5.1 GET public pictures from Flickr
#### Request
This endpoint gives all public Flickr pictures that has a geotag and are located in Germany (BoundingBox: '5.98865807458, 47.3024876979, 15.0169958839, 54.983104153' -> lower-left corner and upper right corner).
It uses the [flickr.photos.search Function](https://www.flickr.com/services/api/flickr.photos.search.html) of the [Flickr API](https://www.flickr.com/services/api) which gives back the ID of a picture. Furthermore the endpoint uses the [flickr.photos.getInfo](https://www.flickr.com/services/api/flickr.photos.getInfo.html) to get details to every picture.

```
GET /flickr
```
##### arguments
  * __reload__ (optional) schould the data be reloaded from the Flickr API or just loaded from our server? ("1"=yes, please, "0" no, i don't have time for that<br/>
  * __group_id__ (optional)<br/>
   The ID of the group who's pool you which to get the photo list for. The group_id will saved with the picture. 
   Default: No group_id -> Every public picture in Germany will be returned and the group_id will be set to emtpy String (""). Following group_id searches will update this parameter for elements with the identical photo_id.
  * __keyword__ (optional)
   String to search for pictures with a title or description containing the given keyword.
  * __bbox__ (optional)
   Filter the response with an BoudingBox. Only gives back the points within this. An array of four values. [lowerleftcorner.longitude, lowerleftcorner.latitude, upperright.longitude, upperright.latitude]
  * NOT WORKING RIGHT NOW: __location_filter__ (optional) give a parameter that filters the geotagged photos more detailed
   current supportet values:    
     * _dwd_: only return photos being inside of a current weather event reported by DWD more see in [1 Weather Warnings in Germany from DWD [Deutscher Wetterdienst](#1-Weather-Warnings-in-Germany-from-DWD-Deutscher-Wetterdienst)

#### Response
on success:
```
HTTP 1.1 200 OK
[{
  "photo_id":String,
  "user_id":String,
  "user_name": String,
  "group_id": String,
  "title": String,
  "description": String,
  "location": Point,
  "latitude": String, [will be gone in the future ]
  "longitude": String, [will be gone in the future ]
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
#### Excample
  * Request
```
/flickr?group_id=14643952@N25&reload=true&location_filter=[dwd]
```
  * Response
```
HTTP 1.1 200 OK
[{
  "photo_id":"49443610992",
  "user_id":"12345678@N00",
  "user_name": "test_user01",
  "group_id": "14643952@N25",
  "title": "Wonderful Picture",
  "description": "this is the description of a wonderful picture",
  "latitude":  "47.559322",
  "longitude": "10.133407",
  "url": "http://www.flickr.com/photos/...",
  "timestamp: ISODate("2020-01-01T10:11:12Z")
 },
 {
  ...
 },
 ...]  

```
