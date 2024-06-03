## REST API
The official PrintWatch REST API docs.


## Endpoint
- `https://printwatch.io` - use for production deployment and testing. 

### POST /api/v2/infer
**Description:** 

Run inference on a single frame for enterprise customers. 

POST request should be sent as `multipart/form-data`.

![image](https://github.com/printpal-io/PrintWatch/assets/95444610/107df8d6-072d-4df4-aa9f-b0bbc02a37a2)

**Inputs:**

_Request Body:_ 

> Type: multipart/form-data
```
{
    image : Jpeg image,
    api_key : str,
    current_ema : float
}
```

**Body parameters:**

- `image`: The image can be any resolution, but preferable for it to be <= 1920x1080. When fully integrated and deployed, there will be an optimal resolution set. Image in JPEG format.
- `api_key`: authentication key provided.
- `current_ema`: the current exponentially-moving-average on the printer. 

**Output:**
> Type: application/json
```
{
  statusCode: int = 200 | 210 | 211 | 212  | 213 | 214 | 215 | 216 | 217 | 218,
  boxes : list = [[], ..., []],
  score : float = 0 - 1.0,
  ema : float = 0 - 1.0
}
```

Possible values of status are:

`200`: Request successful.

Response Body:

```
{
    "statusCode" : 200,
    "boxes" : [
                  [x1, y1, x2, y2, confidence, class],
                  ..
                  [x1, y1, x2, y2, confidence, class]
              ],
    "score" : 0.5,
    "ema" : 0.12
}
```

- `statusCode`: the response status. Successful status= `200`
- `boxes`: the boxes that can be drawn on the image where failures exist. 
  - `x1`: top-left x-coordinate of the box. Divide by `640` to get the percentage for your original image size. Example: `x1 = 440`.  440/640 = `0.6875`. If the original image has an x dimension of 1920 pixels, then this box will start at: `1920 x 0.6875` = `1320` pixels.
  - `y1`: top-left y-coordinate of the box. Divide by `640` to get the percentage for your original image size. 
  - `x2`: bottom-right x-coordinate of the box. Divide by `640` to get the percentage for your original image size. 
  - `y2`: bottom-right y-coordinate of the box. Divide by `640` to get the percentage for your original image size. 
  - `confidence`: confidence score that this box is a defect. (range 0.0 - 1.0)
  - `class`: type of failure this box corresponds to, see options:
    - `0.0`: spaghetti failure
    - `1.0`: warping failure
    - `2.0`: blobbing failure
- `score`: the overall score for this image detection
- `ema`: the new exponentially-moving-average over the last 16 images analyzed. Read more here: [printpal.io EMA documentation](https://docs.printpal.io/ai-model-info/TRACKING_ALGORITHM/)

For advanced info on tracking algorithms and post-processing functions, read here: [printpal.io documentation](https://docs.printpal.io/ai-model-info/TRACKING_ALGORITHM/)

For the `EMA` value, this is used when deciding to send a notification or to pause the print. Please consult with printpal.io Team members to decide which values of `EMA` to use in your production application.


See all error codes: [Error Code List](https://github.com/printpal-io/PrintWatch/wiki/Error-Codes#error-codes)

### Common errors:
1. SSL issues (`curl_easy_perform() failed: SSL connect error` AND `curl: (35) schannel: next InitializeSecurityContext failed: Unknown error (0x80092012) - The revocation function was unable to check revocation for the certificate.`): this issue can be fixed by adding the `--ssl-no-revoke` option to CURL requests. This is done in c/c++ like the following:
```
// Disable certificate revocation checks
curl_easy_setopt(curl, CURLOPT_SSL_OPTIONS, CURLSSLOPT_NO_REVOKE);
```

To troubleshoot any other errors with c++ and CURL, set the `verbose` option to TRUE:
```
url_easy_setopt(curl, CURLOPT_VERBOSE, 1L);
```

### Example POST Request using Python with file image source

```
import requests

image = {'image': open('img.jpg', 'rb')}

payload = {
            "api_key": "MY_API_KEY", 
            "current_ema" : 0.0
          }

response = requests.post('https://printwatch.io/api/v2/infer', 
                     data = payload, 
                     files = image
             ) 

print(response.json())
```

Will return a response:

```
{
    'boxes': [
               [528.491, 402.719, 603.768, 515.621, 0.863, 0.0], 
               [404.579, 475.378, 435.692, 537.806, 0.775, 0.0], 
               [272.668, 461.436, 316.846, 506.294, 0.773, 0.0]
             ], 
    'score': 0.923, 
    'ema': 0.10858422907404151, 
    'statusCode': 200
}
```

### Example POST Request using Python with IP Camera Source

```
import requests

ipcam_image = requests.get('IP_CAMERA_SNAPSHOT_IP').content

image = {'image': ipcam_image}

payload = {
            "api_key": "MY_API_KEY", 
            "current_ema" : 0.0
          }

response = requests.post('https://printwatch.io/api/v2/infer', 
                     data = payload, 
                     files = image
             ) 

print(response.json())
```

The `IP_CAMERA_SNAPSHOT_IP` should be the in the format: `http://device-ip:port/snapshot_endpoint`. For common streamers on the Raspberry Pi this will be: `http://device-ip:8080/snapshot`.


### Starter code for testing API in a loop with IP Camera Source

```
import requests
from time import sleep

url = 'https://printwatch.io/api/v2/infer'
EMA = 0.0

while True:

    ipcam_image = requests.get('http://172.16.15.167:8080/snapshot').content

    image = {'image': ipcam_image}
    payload = {"api_key": "MY_API_KEY", "current_ema" : EMA}

    resp = requests.post(url=url, data=payload, files=image)
    EMA = resp.json().get('ema')
    print(resp.json())
    sleep(5.0)
```
***