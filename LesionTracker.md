## Installation
### Windows Installer
On Windows, the easiest way to install LesionTracker is using the provided Windows Installer.

1. After you have obtained the latest version of LesionTracker installer, double-click the installer to install the application.
2. When you start the installer, setup wizard will pop up.
3. Click Install to start the installation.
4. LesionTracker will install prerequisites if they do not exist before installing LesionTracker
5. Click the Next if you accept the installation.
6. Read the license agreement, and if you agree, click **I accept the terms in the license agreement** and then click the Next.
7. Select a location to install LesionTracker and click the Next to continue.
8. Click the Install to start the installation.
8. Click Finish to complete the installation.
10. When installation is done,
* You will see the final dialog which gives the URLs to connect to LesionTracker viewer and Orthanc Server. 
    * It will launch computer's default browser and display LesionTracker image viewer if you click 'http://localhost:3000'
    * It will launch computer's default browser and enables to upload studies to Orthanc Server if you click 'http://localhost:8042'.
    
* Also, LesionTracker installer will create two shortcuts named LesionTracker and Orthanc Server on the Desktop.
    * It will launch computer's default browser and display LesionTracker image viewer if you click LesionTracker application on the Desktop.
    * It will launch computer's default browser and enables to upload studies to Orthanc Server if you click Orthanc Server application.
11. Click the Done and Close to close the installation window.
12. After the installation is completed,
* You can find the project folder in C:\Program Files\OHIF\LesionTracker if you use default installation location.
* You will find 4 program executables in the project folder:
    * **Start Services.exe:** Starts LesionTracker, MongoDB and Orthanc services manually.
    * **Stop Services.exe:** Stops LesionTracker, MongoDB and Orthanc services manually.
    * **Turn Off Auto Services.exe:** Configures to start LesionTracker, MongoDB and Orthanc services automatically when Windows starts up.
    * **Turn On Auto Services.exe:** Configures not to start LesionTracker, MongoDB and Orthanc services automatically when Windows starts up.  


#### Windows 10 Uninstallation
1. Open the Start Menu.  
2. Click Settings.  
3. Click System on the Settings menu. 
4. Select Apps&features from the left pane.
5. Find the LesionTracker in programs list and click LesionTracker, then click the Uninstall.  
6. Click Uninstall from the LesionTracker Setup dialog.  

When the uninstallation is done, the uninstallation will remove;
* Prerequisites: MongoDB, nodejs and Orthanc Server  
* The project folder, OHIF from C:\Program Files  
* Background Services: LesionTracker Server, MongoDB and Orthanc services  
* Shortcuts: LesionTracker and Orthanc Server shortcuts on the Desktop  


### Manage Studies in Orthanc
Orthanc is an open-source, simple and powerful standalone DICOM server which eases DICOM scripting and data management for clinical routine and medical research. LesionTracker installer installs Orthanc as a service and runs automatically in the background. Orthanc serves a web interface, Orthanc Explorer, and it can be accessed through http://localhost:8042 in your web browser or Orthanc Server shortcut which is created by LesionTracker installer points to http://localhost:8042 in your default browser.

#### Upload a study into Orthanc using Orthanc Explorer   

1. Click **Upload** button at the top-right of Orthanc Explorer and you will be brought to the upload page.
2. Select the DICOM files and drag those files into Orthanc Explorer.
3. Click **Start the Upload** and wait until the upload is complete.
4. Click **Patients** to view the uploaded study.  

#### Delete a study from Orthanc using Orthanc Explorer   

1. Click **Patients** to view the uploaded patients.
2. Select a patient and select a study of the patient.
3. Select **Delete this study** in the Interact menu.   

### LesionTracker   

LesionTracker mainly consists of 3 pages:
1. Login
2. Study List
3. Viewer

### 1. Login   

LesionTracker requires authentication to access the viewer. 
If you are already a registered user, enter Your Email and Password and click **Sign In**  

#### Register An Account   

If you are a new user, click **Need An Account** and fill the all fields and click **Join Now**

<!-- (Add Need an Account page screenshot) -->

Note: There is a Test Drive button on the top-right of Login page. Test Drive is used to skip registration process and allows to use LesionTracker with a test account. This will be removed in the next versions.

#### Forgot Password   

To reset the password, enter Your Email and click **Send Reminder**. An email that includes a link to reset your password will be sent to your email address.
<!-- (Add Forgot Password page screenshot) -->  


### 2. Study List  

You will be redirected to Study List after the login.  
1. Study List allows to sort each column. To sort studies, click the desired column header.  
2. Study List is filterable for each column and you can filter by more than one column by typing in the column field. To filter a column, type the text in the desired column header field and press Enter.   
3. Pagination is provided for the Study List at the bottom of the page. You can change the number of rows per page or the current page.   
<!-- (Add Study List screenshot by bordering sections) -->
