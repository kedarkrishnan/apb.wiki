# Apb Rest Service Documentation

**Base URL - https://apb.mybluemix.net**

|Api| Request type | Uri|
|:---|:---|:---|
[Get user details](getUser) | GET | /api/user/< userId >
[Register new user](createUser) | POST | /api/user
[Send geo location of user](sendGeo) | POST | /api/geolocation/< userId >?lat=< latitude >&lng=< longitude >&role=< role >
[Get responser details](getResponser) | GET | /api/responser/< responserId >
[Register new responser](createResponser) | POST | /api/responser

> **Tip**
> To See the formatted output of response from API install [Json Formatter](https://chrome.google.com/webstore/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa?hl=en) on chrome.