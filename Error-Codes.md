## Error codes

The REST API uses custom error codes that pertain to the success or status of the request with respect to how it interacted with the server.

All of the custom error codes are summarized below: 

```
{
  "errors": {
    "210": {
      "errorID": 210,
      "Response": "Issue with Image Data",
      "Description": "The Image data in the inference request is not in the correct format."
      },
    "211": {
      "errorID": 211,
      "Response": "Bad inference request",
      "Description": "There was an issue with the inference request or a post-processing algorithm. Use standard input parameters for the API request. If this issue persists, contact support."
      },
    "212": {
      "errorID": 212,
      "Response": "Settings check failed",
      "Description": "Either the API key is not valid, the printer is in use already, or you are making calls too frequently."
      },
    "213": {
      "errorID": 213,
      "Response": "Print time too soon",
      "Description": "Inferencing begins after 5 minutes into the print jobs. Wait until the print job is 5 minutes or more into the print."
      },
    "214": {
      "errorID": 214,
      "Response": "New user added",
      "Description": "This is your first API request with a new API key or printer. Try the inference request again and the response code will be 200."
      },
    "215": {
      "errorID": 215,
      "Response": "Issue with payload data",
      "Description": "The payload does not contain the required information. Try setting the confidence and email settings."
      },
    "216": {
      "errorID": 216,
      "Response": "No inference criteria met",
      "Description": "User does not have a valid API key or meet any of the criteria for inference."
      },
    "217": {
      "errorID": 217,
      "Response": "Invalid API key",
      "Description": "User does not have a valid API key"
      },
    "218": {
      "errorID": 218,
      "Response": "Unavailable print time",
      "Description": "The print time has not been initialized by OctoPrint yet."
    },
    "219": {
      "errorID": 219,
      "Response": "Insufficient Credits",
      "Description": "The user does not have sufficient credits for the operation."
      }
    }
}
```