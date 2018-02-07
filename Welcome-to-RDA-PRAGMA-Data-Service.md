This document describes current state of PRAGMA Rice Genomics Prototype and its access points. Find the current prototype below.

<img src="https://github.com/Data-to-Insight-Center/RDA-PRAGMA-Data-Service/blob/master/docs/PRAGMA-RG-Prototype.png" width="80%" height="80%" />
 
The Data Identity GUI and Galaxy Workflow Server both run in a PRAGMA VM located at SDSC, California. It is through this single VM that all users of the prototype enter and carry out analysis. IU, AIST, and SDSC cooperatively have been responsible for the ongoing availability of this VM. The results of analysis for all users is sent to a public repository (MongoDB database) living at AIST, Japan. When results are created, before they are sent off to the data store, a handle is retrieved by contacting the RPID testbed. The RPID testbed runs a local handle server that resolves handles assigned to the data products produced from the Rice Genomics Prototype. 

The Data Identity GUI is the single entry point for the users of the prototype. It hosts the following access points. The Data Identity GUI and Galaxy Workflow server live in single VM located at SDSC.
 
Home page for IRRI data products:

http://rocks-53.sdsc.edu:8079/testGUI/irri-index.html

The backend of PRAGMA Data Repository (MongoDB) is hosted in AIST VMs. An example query is:  

http://rocks-53.sdsc.edu:8079/testGUI/irri-search.html?DataTypePID=20.5000.343/1af9b7467412d3982998&DataTypeName=IRRI%20Rice%20Genomes%20tassel%20workflow
 
The Galaxy frontend (The front-end interacts with the Galaxy Workflow Server, also installed within the same VM):

http://rocks-53.sdsc.edu:8080/
  
The common home page:

http://rocks-53.sdsc.edu:8079/testGUI/index.html
 
The PRAGMA Rice Genomics prototype accesses the RPID Testbed for PID resolution services. RPID is funded by the US National Science Foundation under Grant No. 1659310. RPID project details can access by the link below.

https://rpidproject.github.io/rpid/
