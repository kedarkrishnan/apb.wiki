[Table of content](home)

***
# Get User Details

### Request
**Request type**  GET

**Request type** application/Json

**Request Uri** /api/user/<deviceId>

**Url Parameters**

deviceId : User device id against which the user details would be searched

**Sample**

```
https://apb.mybluemix.net/api/user/ABGS223457586GHJN
```

### Response
**User NOT Found**
```
null
```
**User Found**
```json
{
  "userId": "samPaul",
  "userName": "Samuel Paul",
  "deviceId": "ABGS223457586GHJN",
  "phone": "0274355222",
  "address": "120, Ronayne Street, Auckland Central",
  "medicalDetails": [
    {
      "detailId": 22,
      "userId": "samPaul",
      "detailType": "Diabetic",
      "detailValue": "Yes"
    },
    {
      "detailId": 12,
      "userId": "samPaul",
      "detailType": "Allergies",
      "detailValue": "Penuts"
    },
    {
      "detailId": 2,
      "userId": "samPaul",
      "detailType": "Blood Group",
      "detailValue": "B+"
    }
  ],
  "emergencyContact": [
    {
      "contactId": 2,
      "userId": "samPaul",
      "contactName": "Merlin Paul",
      "phone": "0214567888",
      "relation": "Wife"
    }
  ]
}
```
