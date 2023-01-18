
## Manual Actions
EFSA has released a new installer for the TSE reporting tool using openJRE.

**Note**: <ins>Please check the necessary list in the [Requirements page](Requirements), to ensure you can complete the installation procedure successfully.</ins>

### Download the latest installer
1. Find the folder where the TSE tool is currently installed (see [instructions](#find-your-tse-installation-folder) below if you don’t know how) in order to understand which version of the TSE tool to download
   
2. Delete the content of the EFSA folder

3. Download the latest installer zip file, depending on whether you are using the 32-bit or 64-bit version:
  - If you see a folder named `jre` download **[64-bit](/openefsa/tse-reporting-tool/releases/latest/download/EFSA-TSE-data-submission-tool-installer-win-64bit.zip)**
  - If you see a folder named `jre_x86` download **[32-bit](/openefsa/tse-reporting-tool/releases/latest/download/EFSA-TSE-data-submission-tool-installer-win-32bit.zip)**

4. If you downloaded the 32-bit version, your main folder should contain two folders (“config” and “jre_x86”), as well as the TSE.exe file. 
    <p align="center">
      <img src="images/efsa-tse-installer-win-32bit.PNG" alt="Image"/>
    </p>
    
    If you downloaded the 64-bit version, your main folder should contain two folders (“config” and “jre”), as well as the TSE.exe file. 
    <p align="center">
      <img src="images/efsa-tse-installer-win-64bit.PNG" alt="Image"/>
    </p>
  
  4.	Launch the `TSE.exe` to get the latest version of the TSE tool.

### Find your TSE installation folder
If you are unsure about
the exact location of your TSE installation folder,
go to the shortcut you use to launch the tool
(e.g. desktop icon) and:
  - Right-click and select `Properties`
  <p>
    <img src="images/TSE Right-Click-Marked.png" alt="TSE Right-Click"/>
  </p>
  - Under `Shortcut` tab,
  click the button
  `Open File Location`
  <p>
    <img src="images/TSE Properties-Marked.png" alt="TSE Properties"/>
  </p>
  - This will directly open the folder of your TSE installation
