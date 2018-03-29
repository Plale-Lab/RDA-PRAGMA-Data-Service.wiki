This document describes the current state of PRAGMA Rice Genomics Prototype and its access points. Find the current prototype is shown below.

<img src="https://github.com/Data-to-Insight-Center/RDA-PRAGMA-Data-Service/blob/master/docs/PRAGMA-RG-Prototype.png" width="80%" height="80%" />
 
Both the Data Identity GUI and Galaxy Workflow Server both run in a PRAGMA VM located at SDSC, California. All the users of this prototype enter through this single VM to carry out the analysis. IU, AIST, and SDSC cooperatively have been responsible for the ongoing availability of this VM. The results of analysis for all users is sent to a public repository (MongoDB database) living at AIST, Japan. When results are created, before they are sent off to the data store, a handle is retrieved by contacting the RPID testbed. The RPID testbed runs a local handle server that resolves handles assigned to the data products produced from the Rice Genomics Prototype. 

### PRAGMA Data Service Prototype access points
 
Home page for IRRI data products:

http://rocks-53.sdsc.edu:8079/testGUI/irri-index.html

The Galaxy frontend (The front-end interacts with the Galaxy Workflow Server, also installed within the same VM):

http://rocks-53.sdsc.edu:8080/

The backend of PRAGMA Data Repository (MongoDB) is hosted in AIST VMs. An example query is:

http://rocks-53.sdsc.edu:8079/testGUI/irri-search.html?DataTypePID=20.5000.343/1af9b7467412d3982998&DataTypeName=IRRI%20Rice%20Genomes%20tassel%20workflow
 
The PRAGMA Rice Genomics prototype accesses the RPID Testbed for PID resolution services. RPID is funded by the US National Science Foundation under Grant No. 1659310. RPID project details can be accessed by the link below.

https://rpidproject.github.io/rpid/

### PID Kernel Information type definition records

| Type Record Name | Content Format | Mandatory? | Description | Record Tag |
| :--------------- | :------------- |:-----------| :-----------| :----------|
| creationDate | ISO Date | YES | Specify creation date and time of DO;Use ISO-8601 format, e.g. YYYY-MM-DD HH:MM:SS | PID KI Type |
| digitalObjectLocation | URL| YES| Pointer to the content object location (pointer to DO’s landing page URL) | PID KI Type |
| metadataLocation | URL | YES| Pointer to the DO’s metadata object | PID KI Type |
| checksum | STRING | YES | MD5 Checksum of DO| PID KI Type |
| predecessor | IDENTIFIER | NO | List of DO's predecessor PIDs to describe linkage between DOs | PID KI Type |
| successor | IDENTIFIER | NO | List of DO's successor PIDs to describe linkage between DOs | PID KI Type |

This prototype builds a framework of a repository and persistent identification services for long-term access and discoverability of heterogeneous data objects across scientific domains. The PID Kernel Information, which is a concept brought by RDA PID KI Working Group and Data Type Registry(DTR) together improve sharing and interoperability of scientific DOs by embedding agreed upon minimum metadata in Persistent Identifiers (PID). Such functionality enables easier harvest of data objects from applications and assign PIDs for persistent access, which provides reusable and reproducible features to scientific outcomes. We propose a PID KI type of Galaxy Tassel 5 DOs as listed in table and develop a smart client to enable automatic PID KI capture during Galaxy workflow runtime.