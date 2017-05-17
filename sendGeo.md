[Table of content](home)

***
# Send geo location of User

### Request
**Request type**  POST

**Request type** application/Json

**Request Uri** /api/geolocation/< userId >?lat=< latitude >&lng=< longitude >&role=< role >

**Url Parameters**

userId : User id of the user sending geolocation

**Request Parameters**

lat : Latitude of the user

lng : Longitude of the user

role: User role. Valid values user and responser

**Sample**

```
http://localhost:8080/api/geolocation/samPaul?lat=23.33&lng=74.34&role=user
```

### Response
```
null
```