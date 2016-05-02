RDA-PRAGMA Data Identity Service API Documents

This document describes Web Service API design for RDA-PRAGMA Data Identity Service. It includes APIs listed as below:

(1) Upload data object and related metadata object
(2) Data object Register with PID and related PID metadata profile
(3) Set/Get Resource Link (Landingpage Address)
(4) Set metadata Object and set metadata URL

##Upload data object and related metadata object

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
