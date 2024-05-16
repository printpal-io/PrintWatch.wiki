## REST API
The official PrintWatch REST API docs.

***

### POST /api/v2/heartbeat
**Description:** 

Issue a heartbeat request to maintain the online status of a printer. The heartbeat request can be used to update settings and to retrieve updated settings from the server if the user makes changes on the [web application](https://app.printpal.io).

**Inputs:**

_Request Body:_ 

> Type: application/json
```
{
    api_key: str
    printer_id: str
    ip: str | None = None
    state : int | None = None
    settings : dict | None = None
    version : str | None = None
    force : bool | None = None
}
```

**Output:**
> Type: application/json
```
{
  statusCode: int = 200 | 217,
  action : str = 'none' | 'pause' | 'resume' | 'cancel',
  settings : dict | None = {}
}
```

Possible values of status are:

`200`: Request successful.

`217`: Invalid API key

See all error codes: [Error Code List](https://github.com/printpal-io/PrintWatch/wiki/Error-Codes#error-codes)

***

### POST /api/v2/notify
**Description:** 

Send an email notification to the user's email.

**Inputs:**

_Request Body:_ 

> Type: application/json
```
{
    api_key: str
    printer_id: str
    ip: str | None = None
    email_addr: str | None = None
    job_name: str | None = None
    notification: str
    time: str | None
    progress: float | None
    printTimeLeft: float | None = None
    printTime : float | None = None
}
```

**Output:**
> Type: application/json
```
{
  statusCode: int = 200,
  actionType : str = 'none', #depreceated
  actionReceived : str = 'none' #depreceated,
  emailResult : bool | str = true
}
```

Possible values of status are:

`200`: Request successful.

See all error codes: [Error Code List](https://github.com/printpal-io/PrintWatch/wiki/Error-Codes#error-codes)

***


### POST /api/v2/infer
**Description:** 

Run inference on a single frame.

**Inputs:**

_Request Body:_ 

> Type: application/json
```
{
    version : str | None
    image_array : str
    api_key : str
    printer_id : str
    ticket_id : str | None = None
    ip : str | None = None
    conf: float
    buffer_length : int | None = None
    buffer_percent : int | None = None
    thresholds : list | None = None
    notification : str | None = None
    scores : list | None = None
    state: int | None = None
    job_name: str | None = None
    progress: float | None
    printTimeLeft: float | None = None
    printTime : float | None = None
    sma_spaghetti : float | None = None
    enable_feedback_images : bool | None = None
    force : bool | None = None
}
```

**Output:**
> Type: application/json
```
{
  statusCode: int = 200 | 210 | 211 | 212  | 213 | 214 | 215 | 216 | 217 | 218,
  boxes : list = [[], ..., []],
  score : float = 0 - 1.0,
  s1 : float = 0 - 1.0,
  scores : list = [],
  defect_detected : bool = false,
  levels : list = [false, false],
  smas : list = [[], ..., []],
  action : str = 'none',
  settings : dict | None = {},
  actionReceived : bool = false,
  interval : float = 10.0
}
```

Possible values of status are:

`200`: Request successful.

See all error codes: [Error Code List](https://github.com/printpal-io/PrintWatch/wiki/Error-Codes#error-codes)

***


## Endpoint
- `https://octoprint.printpal.io` - currently deployed for octoprint users and testing API viability for production scenario.
- `https://{company-name}.printpal.io` - production endpoint once working with your company.

### POST /api/enterprise/v2/infer
**Description:** 

Run inference on a single frame for enterprise customers. 

**Inputs:**

_Request Body:_ 

> Type: application/json
```
{
    b64_image : str,
    api_key : str,
    current_ema : float
}
```

**Body parameters:**

- `b64_image`: The image encoded as a base64 string. The image can be any resolution, but preferable for it to be <= 1920x1080. When fully integrated and deployed, there will be an optimal resolution set. 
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
- `score`: the overall score for this image detection
- `ema`: the new xponentially-moving-average over the last 16 images analyzed.

For advanced info on tracking algorithms and post-processing functions, read here: [printpal.io documentation](https://docs.printpal.io/ai-model-info/TRACKING_ALGORITHM/)


See all error codes: [Error Code List](https://github.com/printpal-io/PrintWatch/wiki/Error-Codes#error-codes)

### Example POST Request using Python

```
import requests
import base64
import os
import json


with open(os.path.join(os.getcwd(),'img.jpg'), 'rb') as im:
    f = im.read()

IMAGE = base64.encodebytes(bytearray(f)).decode('utf8')

response = requests.post('https://octoprint.printpal.io/api/enterprise/v2/infer', 
                     data = json.dumps({
                         'api_key' : 'API_KEY',
                         'b64_image' : IMAGE,
                         'current_ema' : 0.0
                     }).encode('utf8'), 
                     headers={'User-Agent': 'Mozilla/5.0'}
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

***