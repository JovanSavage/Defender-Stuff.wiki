Welcome to the Defender for Servers

Microsoft Defender Antivirus is compatible with the following editions/versions of Windows Server:

* Windows Server 2022
* Windows Server 2019
* Windows Server, version 1803 or later
* Windows Server 2016
* Windows Server 2012 R2 (Note: Requires Microsoft Defender for Endpoint)

## Configuring Microsoft Defender Antivirus on Windows Server involves the following steps:

* Enable the interface.
* Install Microsoft Defender Antivirus.
* Verify the active status of Microsoft Defender Antivirus.
* Keep antimalware security intelligence up to date.
* Submit samples as necessary.
* Configure automatic exclusions as needed.
* Activate Windows Server passive mode if required.

## Enable the user interface on Windows Server.
Microsoft Defender Antivirus is typically installed and operational by default on Windows Server. While the graphical user interface (GUI) may not be automatically installed, it's important to note that the GUI is not mandatory for managing Microsoft Defender Antivirus. Users have the flexibility to utilize PowerShell, Group Policy, or alternative methods for administration. Despite this, some organizations opt for the convenience of the GUI in managing Microsoft Defender Antivirus. To install the GUI, refer to one of the procedures outlined.

# Turn on the GUI using the Add Roles and Features Wizard	
1. See [Install roles, role services, and features by using the add Roles and Features Wizard](https://learn.microsoft.com/en-us/windows-server/administration/server-manager/install-or-uninstall-roles-role-services-or-features#install-roles-role-services-and-features-by-using-the-add-roles-and-features-wizard), and use the Add Roles and Features Wizard.
2. When you get to the Features step of the wizard, under Windows Defender Features, select the GUI for Windows Defender option.

