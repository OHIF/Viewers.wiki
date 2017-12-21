## Installation
### Windows Installer
On Windows, the easiest way to install LesionTracker is using the provided Windows Installer. You can download the latest version of LesionTracker installer from [OHIF](ohif.org)

1. After you have obtained the latest version of LesionTracker installer, double-click the installer to install the application.
2. When you start the installer, setup wizard will pop up.

<kbd>![Installer Initial](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Installer_Initial.png)  </kbd>

3. Click **Install** to start the installation.
4. LesionTracker will install prerequisites if they do not exist before installing the application.  

<kbd>![Prerequisites](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Installer_Prerequisites.png)   </kbd>

5. Click the **Next** if you accept the installation.  

<kbd>![After Prerequisites](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Installer_After_Prerequisites.png)   </kbd>

6. Read the license agreement, and if you agree, click **I accept the terms in the License Agreement** and then click the **Next**.   

<kbd>![License Aggrement](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Installer_License_Aggrement.png)</kbd>   

7. Select a location to install LesionTracker and click the **Next** to continue.   

<kbd>![Select Location](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Installer_Select_Location.png)</kbd>   

8. Click the **Install** to start the installation and the installation will be started.   

<kbd>![Launch Installation](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Installer_Launch_Installation.png)</kbd>   

9. Click **Finish** to complete the installation.  

<kbd>![Finish](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Installer_Finish.png)</kbd>   

10. When the installation is done,
* You will see the final dialog which gives the URLs in order to connect to LesionTracker Viewer and Orthanc Server. 

    * It will launch computer's default browser and display LesionTracker Viewer if you click 'http://localhost:3000'
    * It will launch computer's default browser and enables to upload studies to Orthanc Server if you click 'http://localhost:8042'   

<kbd>![Final](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Installer_Final.png)</kbd>   
    
* Also, LesionTracker installer will create two shortcuts named LesionTracker and Orthanc Server on the Desktop.   

    * It will launch computer's default browser and display LesionTracker image viewer if you click LesionTracker application on the Desktop.
    * It will launch computer's default browser and enables to upload studies to Orthanc Server if you click Orthanc Server application.   

<kbd>![Desktop Shortcuts](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Installer_Desktop_Shortcuts.png)</kbd>   

11. Click the **Done** and **Close** to close the installation window.   

<kbd>![Installation Successful](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Installer_Successful.png)</kbd>   

12. After the installation is completed,
* You can find the project folder in C:\Program Files\OHIF\LesionTracker if you use the default installation location.
* You will find 4 program executables which eases managing the services in the project folder:   

    * **Start Services.exe:** Starts LesionTracker, MongoDB and Orthanc services manually.
    * **Stop Services.exe:** Stops LesionTracker, MongoDB and Orthanc services manually.
    * **Turn Off Auto Services.exe:** Configures not to start LesionTracker, MongoDB and Orthanc services automatically when Windows starts up.
    * **Turn On Auto Services.exe:** Configures to start LesionTracker, MongoDB and Orthanc services automatically when Windows starts up.  

<kbd>![Services](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Installer_Services.png)</kbd>   




#### Windows 10 Uninstallation   

1. Open the Start Menu.  
2. Click **Settings**.  
3. Click **Apps** on the Settings menu. 
4. Select **Apps & features** from the left panel.  
5. Find the LesionTracker in programs list and click LesionTracker, then click the **Uninstall**.  

<kbd>![Uninstall](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Installer_Uninstall.png)</kbd>   

6. Click **Uninstall** from the LesionTracker Setup dialog.  

<kbd>![Launch Uninstall](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Installer_Launch_Uninstall.png)</kbd>   

When the uninstallation is done, the uninstallation will remove;  

* Prerequisites: MongoDB, nodejs and Orthanc Server  
* The project folder, OHIF, from C:\Program Files  
* Background Services: LesionTracker Server, MongoDB and Orthanc services  
* Shortcuts: LesionTracker and Orthanc Server shortcuts on the Desktop  



### Manage Studies in Orthanc  
Orthanc is an open-source, simple and powerful standalone DICOM server which eases DICOM scripting and data management for clinical routine and medical research. LesionTracker installer installs Orthanc as a service and runs automatically in the background. Orthanc serves a web interface, Orthanc Explorer, and it can be accessed through http://localhost:8042 in your web browser or Orthanc Server shortcut which is created by LesionTracker installer points to http://localhost:8042 in your default browser.

#### Upload a study into Orthanc using Orthanc Explorer   

1. Click **Upload** button at the top-right of Orthanc Explorer and you will be brought to the upload page.   

<kbd>![Upload](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Orthanc_Upload.png)</kbd>   

2. Select the DICOM files and drag those files into Orthanc Explorer.   

<kbd>![Drag and Drop Studies](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Orthanc_Drag_and_Drop.png)</kbd>   

3. Click **Start the upload** and wait until the upload is complete.   

<kbd>![Start the Upload](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Orthanc_Start_Upload.png)</kbd>   

4. Click **Patients** to view the uploaded study.  

<kbd>![Upload Result](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Orthanc_Upload_Result.png)</kbd>  



#### Delete a study from Orthanc using Orthanc Explorer   

1. Select a patient from Patients list.   

<kbd>![Select Patient](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Orthanc_Delete_Select_Patient.png)</kbd>   

2. Select a study of the patient.   

<kbd>![Select Study](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Orthanc_Delete_Select_Study.png)</kbd>   

3. Select **Delete this study** in the Interact menu.   

<kbd>![Delete Study](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Orthanc_Delete_Study.png)</kbd>   




## LesionTracker   

LesionTracker mainly consists of 3 pages:   
1. Login  
2. Study List  
3. Viewer  

### 1. Login   

LesionTracker requires authentication to access the viewer. 
If you are already a registered user, enter Your Email and Password and click **Sign In**  

<kbd>![Login](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Login.png)</kbd>   

#### Register An Account   

If you are a new user, click **Need An Account** and fill the all fields and click **Join Now**

<kbd>![Need Account](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Need_Account.png)</kbd>   

Note: There is a Test Drive button on the top-right of Login page. Test Drive is used to skip registration process and allows to use LesionTracker with a test account. This will be removed in the next versions.

#### Forgot Password   

To reset the password, enter Your Email and click **Send Reminder**. An email that includes a link to reset your password will be sent to your email address.   

<kbd>![Forgot Password](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Forgot_Password.png)</kbd>   



### 2. Study List  

You will be redirected to Study List after the login.  
1. Study List allows to sort each column. To sort studies, click the desired column header.  
2. Study List is filterable for each column and you can filter by more than one column by typing in the column field. To filter a column, type the text in the desired column header field and press Enter.   
3. Pagination is provided for the Study List at the bottom of the page. You can change the number of rows per page or the current page.   

<kbd>![Study List](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_StudyList.png)</kbd>   



#### Study Context Menu   

When you right-click on the study row, Study Context Menu will pop up. Study Context Menu includes operations in the study level.

#### 1. View a Study   

There are a couple of ways to view a study:    

* Simply double-click on the study row.   
* Select **View** option on the Study Context Menu, then you will be redirected to Viewer page.

<kbd>![View Study](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_View_Study.png)</kbd>   

#### 2. Timepoint Association   

1. To link a study with a timepoint, right-click on the study row and select **Associate** option on the Study Context Menu. You will see Study Association dialog.
2. To link multiple studies at the same time, hold Shift key and select studies you would like to associate, then right-click and select Associate on the Study Context Menu

<kbd>![Select Associate](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Select_Associate.png)</kbd>   

#### 2.1. Study Association Dialog   

Study Association dialog allows you to select and unselect Timepoint Type for the selected study or studies. Also, it will include all studies within 14 days of your selected studies, in case you forgot to select a study. After you identify timepoints for the selected study or studies, click **Save** to save the association.

<kbd>![Association Dialog](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Association_Dialog.png)</kbd>   

#### 3. Remove Timepoint Association   

To unlink a timepoint association with a study, right-click on the study row and select **Remove Association** option on the Study Context Menu. Remove Association will be disabled if the study is already dissociated.  

<kbd>![Remove Associate](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Remove_Associate.png)</kbd>   

#### 4. View Series Details   

To view details of related series, right-click on the study row and select **View Series Details** option on the Study Context Menu, then Series Details dialog will pop up. Series Details dialog gives a summary of the selected study.  

<kbd>![View Series Details](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_View_Series_Details.png)</kbd>   

#### 5. Anonymize (Under Development)

#### 6. Send (Under Development)

#### 7. Export (Under Development)

#### 8. Delete (Under Development)   




### 3. Viewer   

After you double-click the study, you will be redirected to Viewer page.

<kbd>![Viewer](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Viewer.png)</kbd>   

#### 3.1. Image Viewer   

Image Viewer provides to view and edit images. The basic patient and study data is displayed on the Image Viewer.   

<kbd>![Image Viewer](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Image_Viewer.png)</kbd>   

#### 3.2. Image Manipulation Tools  

Image Manipulation Tools are available in the toolbar at the top of the workspace.

* **Switch Studies and Series**  

    There are a couple of ways to switch studies and series:

    * **Quick Switch Tool**   
    
        Quick Switch Tool in the top-middle of the workspace allows you to switch studies and series for the active image viewer easily. Selected series will be colored by the theme colors.   

      <kbd>![Quick Switch Tool](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Quick_Switch_Tool.png)</kbd>   
        
    * **Studies Panel** 
 
        Studies Panel at the left side of the workspace allows you to change studies and series. Click **Studies** button to toggle Studies Panel. You can view images in two ways:   
        
        1. Double-click the desired series thumbnail.   
        2. Drag and drop the desired series thumbnail on the image viewer.   

        <kbd>![Studies Panel](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Studies_Panel.png)</kbd>   

* **Zoom**  

    There are a couple of ways to zoom the image:
   
    1. Select **Zoom Tool** and down on the image with the left mouse button.
    2. Down on the image the right mouse button without selecting Zoom Tool.  
    
    <kbd>![Zoom](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Studies_Panel.png)</kbd>   
        
* **Levels**  

    There are a couple of ways to change the window/level of the image:   

    1. Select **Levels Tool** and drag on the image with the left mouse button. Dragging up decreases the level and dragging left decreases the window width.   

    <kbd>![Window W/L](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_WL.png)</kbd>   

    2. Alternatively, you can use default Window/Level Presets which are defined in User Preferences dialog or create your window level values.  
    
    <kbd>![Window W/L Presets](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_WL_Presets.png)</kbd>   
    
* **Pan Tool**  

    There are a couple of ways to pan the image:
    1. Select **Pan Tool** and move the image around the screen with the left mouse button.  
    2. Move the image around the screen with the middle mouse button without selecting Pan Tool.
    
    <kbd>![Pan Tool](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Pan.png)</kbd>   

* **Scroll Tool**  

    There are a number of ways to scroll images:
    1. Scroll up and down the mouse wheel.
    2. Drag the scroll bar at the right side of the image viewer.  
    3. Use Up and Down buttons on the keyboard.   

    <kbd>![Scroll Tool](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Scroll.png)</kbd>   

#### 3.3. Response Criteria  

LesionTracker supports Conformance Checks for RECIST 1.1 and click **Trial** to view Response Criteria details.  
 
_Note:_ Trial button is available if the study is associated with a timepoint.     

<kbd>![Response Criteria](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Response_Criteria.png)</kbd>   

#### 3.4. Measurements   

To view measurements and manipulate the lesions, click **Measurements** button at the top-right of the workspace. The Measurements table will be displayed at the right side of the workspace. To hide the Measurements the table, click Measurements button.   

_Note:_ Measurements button is available if the study is associated with a timepoint.     

<kbd>![Measurements](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Measurements.png)</kbd>   

#### 3.4.1. Target Tool      

1. To create a target, select **Target Tool** and click on the image.  
2. Hold, drag and release the mouse button to create the target.   

<kbd>![Target Tool](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Target.png)</kbd>   

3. To label the target, click **Add Label** button.   

<kbd>![Target Label](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Target_Label.png)</kbd>   

4. To resize the measurement, hover the mouse over the end points of the target then click and drag.   
5. To rename the lesion, click the lesion number in the Measurements table then click **Rename**   

<kbd>![Rename Target](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Target_Rename.png)</kbd>   

6. To delete the lesion, click the lesion number in the Measurements table then click **Delete**. It will delete the lesion from the Measurements table and the image.

<kbd>![Delete Target](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Target_Delete.png)</kbd>   
    
#### 3.4.2. CR Target Tool   

1. To make a lesion completely resolved, click Target Tool and select **CR Target** from Target Tool pop up.   

   <kbd>![CR Target Tool](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Target_CR.png)</kbd>   

#### 3.4.3. UN Target Tool   

1. To mark a lesion as unknown, click Target Tool and select ** UN Target** from Target Tool pop up. 
  
   <kbd>![UN Target Tool](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Target_UN.png)</kbd>   
    
#### 3.4.4. Non-Target Tool   

1. To create a non-target, select **Non-Target Tool** and click on the image.   
2. Hold, drag and release the mouse button to create a non-target.   

<kbd>![Non-Target Tool](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_NonTarget_Tool.png)</kbd>   

3. Select Lesion Location and Lesion Location Response then click **Confirm**.   

<kbd>![Non-Target Select Location](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_NonTarget_Select_Location.png)</kbd>   

4. To resize the measurement, hover the mouse over the end points of the non-target then click and drag.   
5. To rename the lesion, click the lesion number in the Measurements table then click **Rename**
6. To delete the lesion, click the lesion number in the Measurements table then click **Delete**. It will delete the lesion from the Measurements table and the image.
    
#### 3.4.5. View Lesion   

To view the lesion on the image, click the measurement record in the Measurements table then the image which includes the lesion will be displayed by activating the selected lesion.   

<kbd>![View Lesion](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_View_Lesion.png)</kbd>   

#### 3.4.6. Conformance Checks

Any lesion that will conflict with Response Criteria for RECIST 1.1 will be flagged in the Measurements table. To view criteria noncomformities, click the icon at the left of the lesion record in the Measurements table.   

<kbd>![Conformance Check](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Conformance_Check.png)</kbd>   

#### 3.4.7. Reports

1. To generate reports of measurements, click **Generate Report** button at the bottom of the Measurements table. 

<kbd>![Generate PDF](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Generate_Report.png)</kbd>   

2. A PDF file which includes target and non-target measurements with annotated image snapshots will be created.  

<kbd>![Report PDF](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Report_PDF.png)</kbd>   
    
#### 3.4.8. Save   

There a couple of ways to save changes:
1. Click **Save** button at the top-right of the workspace.   

   <kbd>![Save](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Save1.png)</kbd>   

2. Click **Study list** to save changes and go back to Study List.  

   <kbd>![Save](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Save2.png)</kbd>   

#### 3.5. Timepoint Comparison   

LesionTracker allows to compare Baseline and Follow-up timepoints and manipulate the measurements on the timepoint images. To launch the compare mode:   

1. Associate a study with Follow-up timepoint then double-click Follow-up study. Follow-up and Baseline studies will be displayed in 1x2 layout and Baseline study will show the image which includes the first target measurement as default. 
2. Measurements in the Follow-up must be created in the same order as they were on Baseline.   

   <kbd>![Compare Mode](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_CompareMode.png)</kbd>   
   
&nbsp; &nbsp; **3.5.1. Comparison**   

&nbsp; &nbsp; **Comparison** tab in the Measurements table allows you to display lesions in the timepoint compared.      
   
<kbd>![Comparison](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Comparison.png)</kbd>   

&nbsp; &nbsp; **3.5.2. Key Timepoints**   

&nbsp; &nbsp; **Key Timepoints** tab in the Measurements table allows you to display the lesions by the timepoints at the same time.   

<kbd>![Key Timepoints](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Key_Timepoints.png)</kbd>   
   
&nbsp; &nbsp; **3.5.3. Image Review**   
    
&nbsp; &nbsp; To compare the lesions in Baseline and Follow-up, click the lesion record in the Measurements table. The recorded lesions will be displayed on the Baseline and Follow-up images
   
&nbsp; &nbsp; **3.5.4. Stack Scroll Tool**  
    
&nbsp; &nbsp; To scroll between two series synchronously, click More button and select **Stack Scroll Tool**.   

<kbd>![Stack Scroll](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_StackScroll_Multiple.png)</kbd>   

&nbsp; &nbsp; **3.5.5. Assessment Progress** 
   
&nbsp; &nbsp; Assessment Progress icon displays the progress of target and non-target lesions which are assessed out of total lesions. Number in the middle of the icon shows the number of lesions which are not assessed.  

<kbd>![Assessment Progress](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Assessment_Progress.png)</kbd>   

   #### 3.6. HUD Panel   

   To have a quick view of the Measurements table, click **HUD** button at the top-right of the workspace. You can easily move and resize the HUD Panel on the workspace.   

<kbd>![HUD Panel](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_HUD_Panel.png)</kbd>     
     
   Note: HUD button is available if the study is associated with a timepoint.     



#### 3.7. Additional Tools

#### 3.7.1. Temp Tool   

To check the size of a lesion without adding to the Measurements table, select **Temp Tool**.  
     
<kbd>![Temp Tool](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Temp_Tool.png)</kbd>      

#### 3.7.2. Stack Scroll Tool   

To scroll images;

1. Click More button and select **Stack Scroll Tool**.   
2. Drag down and up on the image viewer with the left mouse button.  

<kbd>![Stack Scroll](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_StackScroll_Single.png)</kbd>   

#### 3.7.3. Reset Tool   

To reset the geometric orientation, position and magnification of the image in the active image viewer, click More button and select **Reset Tool**.  

<kbd>![Reset](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Reset.png)</kbd>   

#### 3.7.4. Rotate Right Tool   

To rotate the image in the active image viewer 90 degree clockwise, click More button and select **Rotate Right Tool**.     

<kbd>![Rotate Right](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Rotate_Right.png)</kbd>      

#### 3.7.5. Flip H Tool   

To flip the image in the active image viewer horizontally, click More button and select **Flip H Tool**.  

<kbd>![FlipH](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_FlipH.png)</kbd>      
 
#### 3.7.6. Flip V Tool   

To flip the image in the active image viewer vertically, click More button and select **Flip V Tool**.  

<kbd>![FlipV](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_FlipV.png)</kbd>      

#### 3.7.7. Invert Tool   

To flip the image in the active image viewer, click More button and select **Invert Tool**.  

<kbd>![Invert](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Invert.png)</kbd>      

#### 3.7.8. Magnify Tool   

Magnify Tool allows to zoom in a part of the image without changing zoom level of the whole image.  

1. Click More button and select **Magnify Tool**.   
2. Click and drag around the image with the left mouse button.  

<kbd>![Magnify](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Magnify.png)</kbd>      

#### 3.7.9. Ellipse Tool   

Ellipse Tool allows you to draw elliptical annotation with mean and standard deviation values.

1. Click More button and select **Ellipse Tool** then click on the image.   
2. Hold, move and release the mouse button to create the annotation.    

<kbd>![Ellipse](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Ellipse.png)</kbd>       

#### 3.7.10. Download   

To save the screenshot of the current active viewport by setting image sizes:

1. Click More button and click **Download Tool**.  
2. Set image name and sizes and click Download. 

<kbd>![Download](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Download.png)</kbd>       

#### 3.7.11. CINE Tool  

CINE Tool allows to stack through images in the active viewport.  

1. Click More button and click **CINE Tool**. The CINE dialog will pop up.  
2. Click the desired media options from the CINE dialog.  
3. To close CINE dialog, click **CINE Tool**.  

<kbd>![CINE](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_CINE.png)</kbd>       

### Configuration   

To open Configuration menu, click Configuration menu icon at the top-right of the workspace.   

<kbd>![Configuration Menu](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Configuration_Menu.png)</kbd>       

#### 1. Audit Trails   

1. To view Audit Trails, select **View Audit Log** on the Configuration menu. 
2. To filter audit logs for a column or multiple columns, type or select in the related column or columns.
     
<kbd>![Audit Trails](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Audit_Trails.png)</kbd>        

#### 2. Themes   

1. To modify the colors in the viewer, select **Themes** from Configuration menu.  
2. Select a theme then click **Apply theme** to change the theme.
     
<kbd>![Themes](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Themes.png)</kbd>        

#### 3. Server Information   

LesionTracker supports configuration of multiple servers and allows to switch between them. To configure the servers, click **Server Information** on the Configuration Menu.   
    
<kbd>![Server Information](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Server_Info.png)</kbd>        

#### 4. Preferences   

To view User Preferences dialog, select **Preferences** on the Configuration menu. User Preferences dialog includes a couple of tabs:   

   &nbsp; &nbsp; **1. Keyboard Shortcuts**  
    
   &nbsp; &nbsp; There are a number of default shortcuts for the defined tools. To change the shortcut for the tool, type the desired key into the tool field.   

<kbd>![Keyboard Shortcuts](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Keyboard_Shortcuts.png)</kbd>   

   &nbsp; &nbsp; **2. Window W/L**   
   
   &nbsp; &nbsp; There are a number of default Window Width/Level settings in the Window W/L tab. To create a new setting, enter the desired column field.   
     
<kbd>![Window W/L](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_WL_Presets.png)</kbd>   

#### 5. Change Password   

To change password: 

1. Click Configuration menu icon at the top-right of the workspace then select **Change Password**    
2. Enter your password and click **Change Password**

<kbd>![Change Password](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Change_Password.png)</kbd>   

#### 6. Logout   

To logout, click **Logout** on the Configuration menu.   

<kbd>![Logout](https://github.com/OHIF/Viewers/blob/master/img/LesionTracker/LT_Logout.png)</kbd>   


