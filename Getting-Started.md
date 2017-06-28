# Getting Started

Set up the OHIF Viewer (or LesionTracker) application:
  * [Install Meteor](https://www.meteor.com/install)
  * Clone [the Viewers repository](https://github.com/OHIF/Viewers.git)
  * Open a new terminal tab in one of the Application directories (OHIFViewer or LesionTracker)
  * Run Meteor

  ````
  ROOT_URL=http://<serverip>:<port> METEOR_PACKAGE_DIRS="../Packages" meteor --settings ../config/publicOrthancDICOMWeb.json
  ````

The config above uses a publicly hosted instance of the Orthanc DICOM server to provide DICOM studies via DICOMWeb.  This is an easy way to get up and running quickly, but for software developers, there can be advantages to hosting your own DICOM server.  You can control what images are on it, you can use DIMSE or DICOMWeb (see discussion below) and it will respond much faster.  To do that, you would need to do something like:

  * Install [Orthanc from scratch](http://www.orthanc-server.com/download.php), or [via docker](https://github.com/OHIF/Viewers/wiki/Orthanc-with-Docker-Usage)
  * Or use [DCM4CHEE via docker](https://github.com/OHIF/Viewers/wiki/DCM4CHEE-with-Docker-Usage)
  * Upload some data into your archive (e.g. with DCMTK's [storescu](http://support.dcmtk.org/docs/storescu.html) or your archive's web interface)
  * Leave the server running
  * Run Meteor using one of the config files below:


  ````
  ROOT_URL=http://<serverip>:<port> METEOR_PACKAGE_DIRS="../Packages" meteor --settings ../config/orthancDICOMWeb.json
  ROOT_URL=http://<serverip>:<port> METEOR_PACKAGE_DIRS="../Packages" meteor --settings ../config/orthancDIMSE.json
  ROOT_URL=http://<serverip>:<port> METEOR_PACKAGE_DIRS="../Packages" meteor --settings ../config/dcm4cheeDIMSE.json
  ````
  **Note:** In the above, replace <serverip> with the ip address of the server that's running meteor and <port> with the port meteor is configured to listen on

### DIMSE or DICOMWeb?

DIMSE Stands for [DICOM Message Service Element](http://dicom.nema.org/medical/dicom/current/output/chtml/part07/chapter_7.html) and is the standard method through which DICOM archives communicate. We support this messaging standard for the retrieval of study, series, and instance metadata because it is widely support. For certain PACS systems, it also (currently) provides faster query results than DICOMWeb.

[DICOMWeb](https://en.wikipedia.org/wiki/DICOMweb) refers to RESTful DICOM Services and is a recently standardized set of guidelines for exchanging medical images and imaging metadata over the internet. Not all archives fully support it yet, but it is gaining wider adoption.

Which one to use is up to you and depends on your PACS system. DICOMWeb requires no setup on the PACS-side whatsoever, whereas DIMSE may require you to add the 'OHIFDCM' aeTitle to the known DICOM Modalities of your Archive. This is the case for Orthanc, for example (See https://github.com/OHIF/Viewers/wiki/Orthanc-with-DIMSE).