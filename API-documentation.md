# 0 Preface

Version 1.0 (v1)

**History of changes**

1. 29.01.2020 - 1.0 (v1) - Initial version

**Base URL**

Base URL of the API is `http://<domain>/api/v1/`

# 1 weatherevents in Germany from DWD (Deutscher Wetterdienst)
### 1.1 GET all weatherevents
#### Request
```
GET /dwd/
```
#### Response
```
HTTP 1.1 200 OK
{"weatherevents":[
  {
  }
 ]
}
```

# 2 Twitter
### 2.1 GET all tweets with geotag from Twitter API
#### Request
```
GET /twitter/
```
#### Response
```
HTTP 1.1 200 OK
{"tweets":[
  {
  }
 ]
}
```

### 2.2 GET all tweets with geotag and in a weather event
# 3 Instagram
