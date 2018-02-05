This document describes current state of PRAGMA rice genomics prototype and its access points.
 
The Data Identity GUI and Galaxy Workflow server both run in a PRAGMA VM located at SDSC.   It is through this single VM that all users of the prototype enter and carry out analysis. IU, AIST, and SDSC cooperatively have been responsible for the ongoing availability of this VM. The results of analysis for all users is sent to a public repository (mongoDB database) living at AIST. When results are created, before they are sent off to the data store, a handle is retrieved by contacting the RPID testbed. The RPID testbed runs a local handle server that resolves handles assigned to the data products produced from the rice genomics prototype. 

The Data Identity GUI is the single entry point for the users of the prototype. It hosts the following 3 access points.  The Data Identity GUI and Galaxy workflow server live in single VM located at SDSC.
 
Home page for IRRI data products:
http://rocks-53.sdsc.edu:8079/testGUI/irri-index.html

The backend of PRAGMA Data Repository (MongoDB) is hosted in AIST VMs. An example query is:  
http://rocks-53.sdsc.edu:8079/testGUI/irri-search.html?DataTypePID=20.5000.343/1af9b7467412d3982998&DataTypeName=IRRI%20Rice%20Genomes%20tassel%20workflow
 
The Galaxy frontend:(The front-end interacts with the Galaxy Workflow Server, also installed within the same VM.)
http://rocks-53.sdsc.edu:8080/.  
  
The common home page.
http://rocks-53.sdsc.edu:8079/testGUI/index.html
 
The PRAGMA rice genomics prototype accesses the RPID Testbed for PID resolution services.  
https://rpidproject.github.io/rpid/. 
RPID is funded by the US National Science Foundation under Grant No. 1659310