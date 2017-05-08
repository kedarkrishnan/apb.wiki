[Table of content](home)

***
# Register New User

### Request
**Request type**  POST

**Request type** application/Json

**Request Uri** /api/user

**Url Parameters**

None

**Request body**

Should contain the user details Json object. Check sample below.

**Sample**

```
{
	"userId":"samPaul",
	"userName" : "Samuel Paul",
	"deviceId" : "ABGS223457586GHJN",
	"phone" : "0274355222",
	"address":"120, Ronayne Street, Auckland Central",
	"medicalDetails":[
		{"detailType" : "Blood Group", "detailValue":"B+"},
		{"detailType" : "Allergies", "detailValue":"Penuts"},
		{"detailType" : "Diabetic", "detailValue":"Yes"}
	],
	"emergencyContact": [{
		"contactName":"Merlin Paul",
		"phone":"0214567888",
		"relation":"Wife"
	}]
}
```

### Response

**On Success**
```json
{
  "userId": "samPaul",
  "userName": "Samuel Paul",
  "deviceId": "ABGS223457586GHJN",
  "phone": "0274355222",
  "address": "120, Ronayne Street, Auckland Central",
  "medicalDetails": [
    {
      "detailId": 32,
      "userId": null,
      "detailType": "Blood Group",
      "detailValue": "B+"
    },
    {
      "detailId": 42,
      "userId": null,
      "detailType": "Diabetic",
      "detailValue": "Yes"
    },
    {
      "detailId": 52,
      "userId": null,
      "detailType": "Allergies",
      "detailValue": "Penuts"
    }
  ],
  "emergencyContact": [
    {
      "contactId": 12,
      "userId": null,
      "contactName": "Merlin Paul",
      "phone": "0214567888",
      "relation": "Wife"
    }
  ]
}
```
