# Documentation for using IPTV management restful API

##### Table of Contents  
[Routes list](#headers)     
[Conventions](#conventions)     
[Status (return) codes](#status_codes)     
[Login procedure](#login_procedure)     
[Customers management](#customers_management)     
[Devices management](#devices_management)     
[Areas ](#areas)     
[Channels](#channels)     



<a name="routes_list"/>
# Routes list

| Route                            | TLS | protected        |Data      | POST  | GET | PUT  |DELETE|
| -------------------------------- |:---:|:----------------:|:--------:|:-----:|:---:|:----:|:----:|
| /api/company/(cn)/login      | X   |x-company_suffix  |          |   X   |  -  |   -  |   -  | 
| /api/company/(cn)/customer       | X   |x-company_suffix  |          |   X   |  X  |   -  |   -  | 
| /api/company/(cn)/customer/(name)| X   |x-company_suffix  |          |   -   |  X  |   X  |   X  | 
| /api/company/(cn)/packages                     | X   |x-company_suffix  |          |   -   |  X |   -  |   -  |  
| /api/company/(cn)/areas                     | X   |x-company_suffix  |          |   -   |  X |   -  |   -  |  
| /api/company/(cn)/package/(pn)/channels                     | X   |x-company_suffix  |          |   -   |  X |   -  |   -  |  
| /api/company/(cn)/customer/(name)/package| X   |x-company_suffix  |          |   X   |  X  |   -  |   - | 
| /api/company/(cn)/customer/(name)/package/(pn)| X   |x-company_suffix  |          |   -   |  -  |   X  |   X  | 
|  /api/company/(cn)/customer/(name)/device                      | X   |x-company_suffix  |          |   -   |  X  |   -  |   -  | 
|  /api/company/(cn)/customer/(name)/device/(dt)                 | X   |x-company_suffix  |          |   -   |  X  |   X  |   X  | 
| /api/company/(cn)/device         | X   |x-company_suffix  |          |   -   |  X  |   -  |   -  | 
| /api/company/(cn)/device/(dt)    | X   |x-company_suffix  |          |   -   |  X  |   X  |   X  | 
| /api/company/(cn)/customer/login    | X   |x-company_suffix  |          |   X   |  -  |   -  |   -  | 


Legend:   
- (cn) -  Company unique value
- (name) - Customer username
- (dt) -  Device unique number
- (pn) - Package number

<a name="conventions"/>
## Basic interface conventions
Content type on all messages should be:    
```
Content-Type: application/json
```
On successful login **x-mt** and **x-ut** headers will be received. Those headers should be present in all future requests to the API.


Root URL on every resource should be used only with **GET** or **POST** method.    
As example, the root URL for device management is:    

/api/company/**(cn)**/customer/**(name)**/device    

where 
**(cn)** is the company unique number 
and
**(name)** is the user's qualified username

**GET** method will return all associated with the parent level records.    
**POST** method will be used for creation of a new record at this level

**GET** example:

**GET**   /api/company/**(cn)**/customer/**(name)**/device

will return a list with **ALL** devices associated with the customer defined in **(name)** placeholder 
```
HTTP/1.1 200 OK
x-rc: 600
content-type: application/json; charset=utf-8
cache-control: no-cache
content-length: 239
accept-ranges: bytes
Date: Fri, 02 Jun 2017 11:05:00 GMT
Connection: keep-alive

{
"success":true,"reason":600,
"data":[{"device_token_id":"3522426","device_token":"b99701cdb268d78e97e6e4dafc753549eff50d9a26039126489ad8b5fe8bcdf3c8b0e929c367c5f7","device_info":"ungulula","device_status":"active","mac":null,"area_id":1}
]
}
```

POST example:    

**POST**   /api/company/**(cn)**/customer/**(name)**/package

with data:    
```
{
  "package_id": "1",
  "start_interval":"2017-06-02 10:20:00",
  "end_interval"  :"2030-06-02 10:20:00"
}
```
will add a package identified with **package_id** to a customer **(name)**

Successor URL may be used only with **GET**, **PUT** and **DELETE** methods.    
It should be used for specific node manipulation as:    

- Get information for assigned package **(pn)**       
GET /api/company/**(cn)**/customer/**(name)**/package/**(pn)**    
- Modify information for assigned package **(pn)**     
PUT /api/company/**(cn)**/customer/**(name**)/package/**(pn)**    
- Delete  assigned package **(pn)**     
DELETE /api/company/**(cn)**/customer/**(name)**/package/**(pn)**      

<a name="status_codes"/>
## Status codes    
On **every** request to the provider's API, respective response contains **x-rc**  header.   
**x-rc** header value should be interpreted against  the resource context.     
Additionally, "**status**" field will be added in the response body with the same value.
```
x-rc: 600
content-type: application/json; charset=utf-8
Connection: keep-alive

{"success":true,"reason":600}
```
```
600 - [OK] No error  
601 - [AUTHN_FAILURE] Not authenticated  
602 - [USER_INACTIVE] Authenticated but inactive  
603 - [APP_EXCEPTION] Application error (exception received)  
604 - [APP_ERROR] Infrastructure error (Rejected promises, timeout etc)  
605 - [MAX_COUNT_REACHED] Maximum number of active devices for this account reached  
606 - [MODEL_UNKNOWN] Device model unknown  
607 - [INSUFFICIENT_DATA] Less data received than declared (ex. settings)  
608 - [DEVICE_INACTIVE] Device inactive  
609 - [HEADERS_MISSING_D] required headers missing in request  (DEPRECATED)  
610 - [ZERO_DATA] Model data not updated - zero rows affected  
611 - [NOT_MODIFIED] Not modified (data timestamps/hashes equal)  
612 - [DATA_NOT_FOUND] Data not found  
613 - [REQUEST_ACTION_UNKNOWN] Request action unknown  
614 - [WRONG_CONTAINER] Provided backend data cannot be interpreted  
615 - [CUSTOMER_AREA_UNKNOWN] Customer default area is not set  
616 - [USERNAME_EXISTS] Customer username already exists  
617 - [DT_UNKNOWN] Credentials OK, but provided DT isn't known for this customer.  
618 - [BACKEND_ERROR] Error returned from the worker (error object is set)  
619 - [INVALID_TOKEN] Tokens are invalid.  
620 - [TOKEN_MISSING] Required tokens missing  
621 - [HEADERS_MISSING] Required headers missing  
622  -[NOT_AUTHORIZED] Resource is not permitted for the provided tokens    

699 - [UNSPECIFIED] Unspecified error
```

<a name="login_procedure"/>
## Login procedure
### URL /api/company/(cn)/customer/login
Methods: POST     

Description:    
In order to receive permission to use IPTV management API, the company should receive a certificate.    
This certificate must be used for the TLS session negotiation  in the communication between the company's and the provider's endpoints.    
Also the company will receive username/password pair for the additional login procedure. Only after successful login, the     
session keys will be issued and the service will be available.    

POST data:   
```
{
  "username": "doe@john.me",
  "password": "123456" #comment: NEVER USE THAT!
}
```
Response:   
```
HTTP/1.1 200 OK
x-rc: 600
x-mt: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJSZW5ld0JlZm9yZSI6MzYwMCwiVWEiOiJjdXJsLzcuMjkuMCIsIkRhdGEiOnsiaWQiOjUsInVzZXJuY
W1lIjoicGV5b0BwZXlvLm1lIiwicmVtb3RlQWRkcmVzcyI6IjEwLjAuMC4zIiwiZGV2aWNlX3Rva2VuX2hhc2giOiI5YWI3YTQyNGI4Zjk4MTEzZGQ
3NWI0OGYzNGYzZTRmNWIxYjMyYjY5OGVlYmMyY2Y2YmQ3ZmU2MTZmMDkxMzQ0In0sImlhdCI6MTQ5NjMxNDIxOCwibmJmIjoxNDk2MzE
0MjE4LCJleHAiOjE0OTY0ODIyMTh9.9LRFFP6xyr1c1Uh8Aj3FzU7NDqa60z7wi4C5oFUVrnA
x-ut: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJSZW5ld0JlZm9yZSI6MzYwMCwiVWEiOiJjdXJsLzcuMjkuMCIsIkRhdGEiOnsiaWQiOjUsImxvZ2luVX
Nlcm5hbWUiOiJwZXlvQHBleW8ubWUiLCJ1c2VybmFtZSI6InBleW9AcGV5by5tZSIsImNvbXBhbnkiOiJHZW5lcmFsIEluYy4iLCJjb21wYW55SW
QiOiIxIiwicmVtb3RlQWRkcmVzcyI6IjEwLjAuMC4zIiwibWF4Q29ubmVjdGlvbnMiOjAsImV4dHJhIjp7ImFkbWluIjp0cnVlfX0sImhhc2giOiI0OWE4
Yzg2NmYxMmI1OTA0ZTkzMTdmNzA1NzdhOTYxYTQ2ZmY3ZDQxMWY1M2QxYWQ0Y2U3Mjc5ZDg4NGE5ZDM5IiwiaWF0IjoxNDk2MzE0M
jE4LCJuYmYiOjE0OTYzMTQyMTgsImV4cCI6MTQ5NjUxNDIxOH0.kMXzxZKnEs4IP-9oekPi3YjjfqLrbMaESptqppRjTT4
vary: origin
content-type: application/json; charset=utf-8
cache-control: no-cache
content-length: 29
Date: Fri, 02 Jun 2017 11:12:17 GMT
Connection: keep-alive

{"success":true,"reason":600
```
<a name="customers_management"/>
## Customers management
### URL  /api/company/(cn)/customer    
Methods: POST  

Description:    
Create new company's customer    

POST data:   
```
{
  "username": "doe",
  "password": "123456",
  "status":"active"
}
```
- **username** - customer's access username
- **password** - customer's access password
- **status** - customer's activation status (active/inactive)

### URL  /api/company/(cn)/customer/(name)    
Methods: GET,PUT, DELETE

Description:    
GET -  Retrieve data for this customer    
PUT -  Modify data for this customer    
DELETE -  Delete data for this customer    

GET result:
```
{
"success":true,"reason":600,
"data":{

"username":"doe",
"status":"active",
"company_id":"1",
"max_connections":5,
"area_id":1
}
}
```

- username - customer's username    
- email - customer's email
- status - customer status    
- company_id - customer's company unique ID    
- max_connections - maximum allowed devices     
- area_id - customer's default area     


PUT data:   
without password change:   
```
  "status"  : "active",
  "email"   : "new@email.aaa",
  "save_credentials":"t",
  "manual_login_force_interval":"0",
  "max_connections":"5",
  "area_id":1

```

with password change:     
```
{
  "status"  : "active",
  "password":"123456",  # comment: <--- NOTE THE PASSWORD FIELD
  "email"   : "new@email.aaa",
  "save_credentials":"t",
  "manual_login_force_interval":"0",
  "max_connections":"5" ,
  "area_id":1
}

```

DELETE.    
The method will delete the corresponding customer. 



## URL  /api/company/(cn)/customer/(name)/package      
METHODS: POST     
Description:     
Attach a package to customer

POST data
```
{
  "package_id": "1",
  "start_interval":"2017-06-02 10:20:00",
  "end_interval"  :"2030-06-02 10:20:00"
}
```
- package_id - Package ID    
- start_interval - Start of the period *(Optional)*    
- end_interval - End of the period *(Optional)*    

**Optional** note:   
If end_interval is omitted, then the interval is calculated based on start_interval value + package validity value.     
If start_interval  AND end_interval are omitted, then the start interval defaults to now() and the end defaults to now() + package validity.     

## URL  /api/company/(cn)/customer/(name)/package      
METHODS: GET     
Description:     
View attached package(s) to customer
Response:   

```
{"success":true,"reason":600,
"data":[
{"customer2package_id":96,
"package_id":1,
"name":"Basic",
"start":"2017-06-02T07:19:00.000Z",
"finish":"2018-06-02T07:19:00.000Z"},
{"customer2package_id":97,
"package_id":16,
"name":"yet another package",
"start":"2017-06-02T07:20:00.000Z",
"finish":"2017-07-02T07:20:00.000Z"
],"rowCount":2}
```
- customer2package_id - This ID must be used when deleting or modifying assigned packages records
- package_id - Package ID 
- start_interval - Start of the period
- end_interval - End of the period


## URL  /api/company/(cn)/customer/(name)/package/(customer2package_id)      
METHODS: PUT,DELETE     
Description:     
Manipulate  attached package(s) to customer

PUT    
Modify attached package.    
PUT data:    
```
{
  "start_interval":"2017-06-02 11:21:01",
  "end_interval"  :"2030-06-02 11:21:01"
}
```

DELETE     
Remove the attached package.     


<a name="devices_management"/>
# Devices

## URL  /api/company/(cn)/customer/(name)/device      
METHODS: GET     
Description:     
Show devices associated with this customer

```
{"success":true,"reason":600,"data":[{"device_token_id":"3522426",
"device_token":"b99701cdb268d78e97e6e4dafc753549eff50d9a26039126489ad8b5fe8bcdf3c8b0e929c367c5f7",
"device_info":"ungulula"
,"device_status":"active",
"mac":null,
"area_id":1}]}
```
- device_token_id  - unique device number.  It should be used for device reference.


## URL  /api/company/(cn)/customer/(name)/device/(device_token_id)      
METHODS: GET,PUT,DELETE

Description:   
Manipulate customer's devices

GET    
Response:   
```
{"success":true,
"data":[{"device_token_id":"3522426",
"device_info":"ungulula",
"device_status":"active",
"mac":null,
"area_id":1}
],"reason":600}
```

- device_status - Enables/disables the device(active/inactive)    
- device_info - Information about the device      
- area_id - area of operation. Defaults to the customer's area     

PUT data:    

```
{
        "device_status"  : "active",
        "device_info"    : "new device",
        "area_id"        : 1
}
```
## URL  /api/company/(cn)/device     
METHODS: GET      
Description:     
View all devices attached to this company.      

## URL  /api/company/(cn)/device/(device_token_id)     
METHODS: GET,PUT,DELETE     
Description:      
Manipulate devices attached to this company       

<a name="areas"/>
# Areas
Areas are a simple way do separate device traffic between different cities. If the company has more than one service access points for each  
   service domain, then they should be described in different areas.     


## URL /api/company/(cn)/areas      
METHODS: GET    

Description:     
Show available areas for this company.     
(alias to:  URL  /api/company/(cn)/customer/(name)/device/(device_token_id)     )

```
{"success":true,
"data":[
{"area_id":1,
"name":"Worldwide"}],
"rowCount":1,"reason":600}
```

- area_id - Unique area ID. Should be used as a reference key.     
- name - Name of the area     

<a name="channels"/>
# Channels
## URL /api/company/(cn)/package/(pn)/channels      
METHODS: GET    

Description:     
Show available channels for a given package    

```
{"success":true,"reason":600,
"data":[
{"channel_id":554,"name":"24 Techno ","hd":0,"adult":0,"timeshift":0},
{"channel_id":1011,"name":"365","hd":0,"adult":0,"timeshift":0},
...],"rowCount":6}
```

- channel_id - a unique channel number
- name - channel name
- hd - Is the channel HD false/true (0/1)
- adult - Is the channel 18+ protected  false/true (0/1)
- timeshift - Available timeshift offset in seconds









