[Table of content](home)

***
# Get Responser Details

### Request
**Request type**  GET

**Request type** application/Json

**Request Uri** /api/responser/< responserId >

**Url Parameters**

responserId : responser id against which the responser details would be searched

**Sample**

```
https://apb.mybluemix.net/api/responser/bobLong
```

### Response
**User NOT Found**
```
null
```
**User Found**
```json
{
  "responserId": "bobLong",
  "responserName": "Bob Long",
  "vehicalNumber": "BL001",
  "deviceId": "KJSHYU3789365KK"
}
```
