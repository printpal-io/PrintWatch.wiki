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