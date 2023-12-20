## Welcome to the Defender for Servers.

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

****Turn on the GUI using the Add Roles and Features Wizard.**	**
1. See [Install roles, role services, and features by using the add Roles and Features Wizard](https://learn.microsoft.com/en-us/windows-server/administration/server-manager/install-or-uninstall-roles-role-services-or-features#install-roles-role-services-and-features-by-using-the-add-roles-and-features-wizard), and use the Add Roles and Features Wizard.
2. When you get to the Features step of the wizard, under Windows Defender Features, select the GUI for Windows Defender option.

****Turn on the GUI using PowerShell.****
1. On your Windows Server, open Windows PowerShell as an administrator.
2. Run the following PowerShell cmdlet: `Install-WindowsFeature -Name Windows-Defender-GUI`

## Deploy Microsoft Defender Antivirus on a Windows Server by executing the following steps:
Utilize the Add Roles and Features Wizard for installing Microsoft Defender Antivirus by following these steps:
1. Consult the "Install or Uninstall Roles, Role Services, or Features" guide, and employ the Add Roles and Features Wizard.(https://learn.microsoft.com/en-us/windows-server/administration/server-manager/install-or-uninstall-roles-role-services-or-features#install-roles-role-services-and-features-by-using-the-add-roles-and-features-wizard)
2. During the Features stage of the wizard, opt for the Microsoft Defender Antivirus feature. Additionally, select the Graphical User Interface (GUI) for Windows Defender.

Use PowerShell to install Microsoft Defender Antivirus.
1. On your Windows Server, open Windows PowerShell as an administrator.
2. Run the following PowerShell cmdlet: `Install-WindowsFeature -Name Windows-Defender`

After installing or reinstalling Microsoft Defender Antivirus, the next crucial step is to confirm its operational status. Utilize the PowerShell cmdlets outlined in the following table for verification:

* Verify that Microsoft Defender Antivirus is running	`Get-Service -Name windefend`
* Verify that firewall protection is turned on	`Get-Service -Name mpssvc`
As an alternative to PowerShell, you can use Command Prompt to verify that Microsoft Defender Antivirus is running. To do that, run the following command from a command prompt: `sc query Windefend`

The `sc query` command provides details about the Microsoft Defender Antivirus service. If Microsoft Defender Antivirus is operational, the `STATE `value in the output will indicate `RUNNING`.

To view all the services that aren't running, run the following PowerShell cmdlet: `sc query state= all`

## Update antimalware Security intelligence.
_Starting from ****platform version 4.18.2208.0** and onwards**, changes have been introduced regarding the "Turn off Windows Defender" **group policy** setting for servers onboarded to Microsoft Defender for Endpoint. Rather than completely disabling Windows Defender Antivirus on Windows Server 2012 R2 and later, the setting will now place it into passive mode. Notably, the tamper protection feature allows a transition to active mode but restricts the switch back to passive mode.``_

_If the "Turn off Windows Defender" setting is already in effect prior to onboarding to Microsoft Defender for Endpoint, there will be no alteration, and Defender Antivirus will remain deactivated._

_To specifically shift Defender Antivirus into passive mode, even if it was disabled before onboarding, you can apply the **ForceDefenderPassiveMode configuration** with a value of `1`. Conversely, to activate it, adjust this value to `0`._

_It's essential to acknowledge the adjusted behavior of `ForceDefenderPassiveMode `when tamper protection is enabled. Once Microsoft Defender Antivirus is set to active mode, tamper protection will prevent it from reverting to passive mode, even if `ForceDefenderPassiveMode `is configured with a value of `1`._


**More to come on this documentation.**
