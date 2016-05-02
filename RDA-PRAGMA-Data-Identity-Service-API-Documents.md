RDA-PRAGMA Data Identity Service API Documents

This document describes Web Service API design for RDA-PRAGMA Data Identity Service. It includes APIs listed as below:

(1) Upload data object and related metadata object.

(2) Data object Register with PID and related PID metadata profile.

(3) Set/Get Resource Link (Landingpage Address).

(4) Set metadata Object and set metadata URL.

##Upload data object and related metadata object
API URL: /DO/upload

Parameters: String DOname, String DataType (identifier from DTR) 

Content Type: JSON

Method: POST

Example:

```
POST /DO/upload HTTP/1.0 
Content-Length: 245 
Content-Type: application/json  
{
   "displayName": "Bironella gracilis",
   "scenarioCode": "CCSM4-RCP4.5-2050-30sec-SEA",
   "boundingBox": "95.0, -11.0, 153.0, 21.0",
   "resolution": 0.0083333,
   "lastModified": "2016-01-20T03:28:45",
   "experimentID": 401,
   "downloadingURL": "some_downloading_URL",
   "DOname": "LM Projection Bironella gracilis-PC-170"
}
```

Example Response:

```
HTTP/1.1 201 Created 
Etag: "946B7D1C" 
Date: Sat, 12 Mar 2016 05:39:28 +0000GMT 
Content-Type: application/json 
Connection: close  
{"ok": true, "id": "some_doc_id", "rev": "some_revision_id"}
```

##Data object Register with PID and related PID metadata profile

API URL: /DO/register

Parameters: Java Object (Pojo) InformationType (PID attribute set)

Content Type: JSON

Method: POST

Example:

```
POST /DO/register HTTP/1.0 
Content-Length: 245 
Content-Type: application/json  
{
    “landingpageAddr”:”http://localhost:9002/landingpage.html?ID=&revID=”，
    “creationDate”:”20160301T12:00:00-04:00“,
    “checksum”: “some_checksum”,
    “metadataURL”:” http://localhost:9002/metaObject.html?
ID=161efd69894994fe4722a92369005b16&revid=4-
1d96681e08a30e9b160cd8f66951fd3d”,
    “predecessorID”:” 11723/7628592a-36af-4748-90fc-e406e65e7a30”,
    “successorID”:” 11723/bd8be39c-59de-4021-9893-ad964460d215”
}
```

Example response:

```
HTTP/1.1 201 Created 
Etag: "946B7D1C" 
Date: Sun, 13 Mar 2016 02:12:28 +0000GMT 
Content-Type: application/json 
Connection: close  
{"success": true, "message": "some_pid”}
```

##Set/Get Resource Link (Landingpage Address).
The link to the DO’s landing page may be migrated through time. If the resource is relocated, it must be possible to reflect this change in the identifier. We will use set resource link (landing page address) as an example of API usage.

API URL: /DO/landingpage/set

Parameters: String landingpageAddr, String pid

Content Type: JSON

Method: POST

Example: 

```
POST /DO/landingpage/set HTTP/1.0 
Content-Length: 245 
Content-Type: application/json  
{
    “pid”:”some_pid”,
    “landingpageAddr”:” http://<hostname>:<port>/landingpage.html?ID=&revID=”
}
```

Example response:

```
HTTP/1.1 201 Created 
Etag: "946B7D1C" 
Date: Sun, 13 Mar 2016 02:12:28 +0000GMT 
Content-Type: application/json 
Connection: close  

{"success": true, "message": "some_pid”}
```

##Set metadata Object and set metadata URL

The link to the DO metadata may also be changed if the resource is relocated. The handle record should be able to reflect such change in its attribute set.

API URL: /DO/metadataURL/set

Parameters: String metadataURL, String pid

Content Type: JSON

Method: POST

Example: 

```
POST /DO/metadataURL/set HTTP/1.0 
Content-Length: 245 
Content-Type: application/json  
{
    “pid”:”some_pid”,
    “metadataURL”:”http://<hostname>:<port>/metaObject.html?ID=&revID=”
}
```

Example response:

```
HTTP/1.1 201 Created 
Etag: "946B7D1C" 
Date: Sun, 13 Mar 2016 02:12:28 +0000GMT 
Content-Type: application/json 
Connection: close  
{"success": true, "message": "some_pid”}
```
