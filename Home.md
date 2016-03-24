
# View documents in ASP.NET using GroupDocs.Viewer

### Introduction
Doc Viewer is a simple web based application developed in ASP.Net using MVC architecture. This is a proof of concept (POC) application which shows how to create a document viewer and convert docuemtn to HTML, in ASP.NET using GroupDocs.Viewer 3.0.0 API. By using this API documents can be converted into two types one is HTML and other is Image. This article describes all steps to configure and execute this application along with its code details.

### Problem
Initial level understanding of GroupDocs.Viewer 3.0.0 API was required.

### Proposed Solution
Create a simple application as proof of concept (POC) by using basic feature of GroupDocs.Viewer.

### Tools – Libraries - Framework
Following are used in this POC
* Visual studio 2015
* .Net framework 4.6
* GroupDocs.Viewer.dll
* MVC architecture 
* C# as language
* jQuery

### Application Configuration
Following are the steps for application configuration.
* Download code form Github and unzip it and find folder named “AssignmentDocViewer”.This folder contains complete source code along with solution file.
* Double click the solution file named ‘AssignmentDocViewer.sln’ under folder “AssignmentDocViewer” or launch visual studio 2015 and open solution in it by clicking on File -> Open -> Project/Solution. Then navigate to the solution file and open it.
* In solution explorer window expand project named “AssignmentDocViewer”. Then go to references and check whether reference of “GroupDocs.Viewer” is missing or not. 
* If solution contains reference of above stated DLL then skip next step.
* If reference is missing for GroupDocs.Viewer DLL then add DLL reference with following steps
  * Download “GroupDocs.Viewer.dll” from http://groupdocs.com/Community/files/8/.net-libraries/groupdocs_viewer_for_.net/entry11018.aspx
  * Right click on references and click “Add Reference”. 
  * Then click on Browse in left panel of “Reference Manager – AssignmentDocViewer” window.
  * Then click on Browse button and choose “GroupDocs.Viewer.dll” file from Reference folder (will be available in unzipped directory).
  * Check attached image named “How to add reference.PNG” with source code for more clarification.
* Open Web.config file and navigate to <appSettings> section. 
  * Replace the value of key “directoryPath” with path of directory according to your PC (this is the path of that directory which contains document).
  * Replace the value of key “docName” with file name according to your PC (this is the file name along with its extension which you want to view). 
  * Check attached image named “Config Setting example.PNG” for more clarification.
* Save all your changes and run the solution to see its output.

### License
License is required for fully functional version of GroupDocs.Viewer as trial version has some limitation. I faced following limitation while working with trial version. 
Maximum two pages of selected document can be viewed.
Trial version will show maximum fifteen documents (or one document fifteen times) within one hour. Once it reached to its maximum limit user have to wait next complete hour (as idle time) for further view.

### Implementation/Code
By using GroupDocs.Viewer API users are able to convert document in both HTML and image. User can also apply transformations on outputs like page reordering, page rotation and watermark implementation.
But in this POC we have only converted word document to HTML.

Following are the main files, which have code implementation for document’s conversion to HTML.

“Index.cshtml” is the file present under “Home” folder in “Views” folder which contains the html and jQuery code required for document view and page navigation.

“HomeController.cs” is the controller file present under “Controllers” folder. It contains following two actions which are responsible to view document.

1. Index 
  * Index action loads the first page of the document in document viewer. 
  * It also set labels for current page and total page count.
2. GetDocContent
  * GetDocContent action called asynchronously and load next/previous page of the document.

“DocUtilty.cs” is the main file having logic/code to read document from given path (in configuration file) and generates its HTML and then pass it to view so file can be rendered in document viewer pane.
This file is located under “App_Start” folder.
