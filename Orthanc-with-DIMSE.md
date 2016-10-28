# Orthanc with DIMSE

To use DIMSE with Orthanc, one must add:

````JSON
"ohif" : [ "OHIFDCM", "localhost", 3000 ]
````

to the DicomModalities section of Orthanc's Configuration.json

It should now be possible to start the OHIF Viewer using

````bash
METEOR_PACKAGE_DIRS="../Packages" meteor --settings ../config/orthancDIMSE.json
````

and have association complete successfully.