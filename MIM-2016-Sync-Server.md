## Solution Description
This solution builds the minimum setup for a functional MIM 2016 solution with the Synchronization Server module.
The solution consists of the following:

* 1 Virtual Network - this is the VN that the two VMs will reside on
* 2 Virtual Machines - one VM hosts AD DS, the other VM hosts the MIM Sync services
* 1 Storage Account - used to store the VHDs for the VM
* 2 Network Interface Card - each VM gets a NIC
* 1 Network Security Group - the NSG controls access to the VN. At deploy time, we ask for your workstation's IP address so we can create an inbound security rule to allow you RDP access to the NICs on the VN.
* 2 Public IP Address - one for each of the NIC so you can access them from the Internet

***

## Deploying the solution:
* You can open the solution from GitHub or download a zip file containing the solution and then open it from Visual Studio.
* If you plan to modify or contribute to the project, you'll need to use Visual Studio and GibHub Extension for Visual Studio. You can download the extension here: https://visualstudio.github.com/
* Once you have the solution opened in Visual Studio, right-mouse-click on "MIM 2016 Sync Server" project in the Solution Explorer > Deploy > New Deployment

  ![Deploy Pix 1](https://github.com/paulwu/MIM-Lab/blob/master/MIM%202016%20Sync%20Server/MIM%202016%20Sync%20Server/Wiki/img/1.VS%20Deploy1.jpg)

* In the "Deploy to Resource Group" screen, enter the appropriate subscription, create a new resource group and click [Deploy]
  ![Deploy Pix 2](https://github.com/paulwu/MIM-Lab/blob/master/MIM%202016%20Sync%20Server/MIM%202016%20Sync%20Server/Wiki/img/3.VS%20Deploy3.jpg)

* Fill out the parameters and click [Save]. By default, the **Edit parameters** dialog box will show a list of suggested values. You can change the default values but you may need to modify the PowerShell scripts to reflect your alternate names. For pip_dns_prefix and storageAccount_name, replace the "[date]" with today's date so the result looks like for example: "mim20161212". The workstation_ip address should be the public facing IP address for your workstation computer so we can build an inbound security rule to allow RDP into the VMs. To see your public IP address, Bing "What's my IP".

  ![Deploy Pix 3](https://github.com/paulwu/MIM-Lab/blob/master/MIM%202016%20Sync%20Server/MIM%202016%20Sync%20Server/Wiki/img/4.VS%20Deploy4.jpg)

* Enter the Admin password when prompted. This will be the password used to access the VM.
  ![Deploy Pix 4](https://github.com/paulwu/MIM-Lab/blob/master/MIM%202016%20Sync%20Server/MIM%202016%20Sync%20Server/Wiki/img/5.VS%20Deploy5.jpg)
* The deployment can take up to 10 minutes. Once the deployment is completed, you'll see the following message in the Visual Studio output window:

  ![Deploy Pix 5](https://github.com/paulwu/MIM-Lab/blob/master/MIM%202016%20Sync%20Server/MIM%202016%20Sync%20Server/Wiki/img/6.VS%20Deploy6.jpg)

* Verify the deployment by logging into Azure Portal > Resource Groups > MIM2016SyncServer. Examine the entries for PIP-DC-CORP and PIP-MIM-CORE to obtain their DNS name labels. You'll need them to RDP into the servers.

## Configuring DC-CORE
* DC-CORP will host AD DS, AD CS, DNS, and later on AD FS. RDP into the VM using the credential you've created in the deployment steps.
* Copy of the PowerShell scripts from the **MIM-Lab/MIM 2016 Sync Server/MIM 2016 Sync Server/Scripts/DC-CORP/** folder to the VM on C:\Scripts
* Execute "DC-CORP - 1 - Install-WindowsFeature.ps1" from a PowerShell console. This will install the required Windows Features and SET static IP address for the server. You may lose RDP connection while this is run. Reconnect to VM if necessary.
* Execute "DC-CORP - 2 - Install-ADDSForest.ps1" from a PowerShell console. This performs DCPROMO on the VM. At the end of the operation, the computer will reboot and you'll need to reconnect the RDP session.
* Execute "DC-CORP - 3 - Finish-WindowsFeature.ps1" from a PowerShell console. This script installs the admin tools for DNS, AD CS, and AD FS. At the end of the operation, the computer will reboot and you'll need to reconnect the RDP session.

* Execute "DC-CORP - 4 - DNS and Accounts Prerequisite Tasks.ps1" from a PowerShell console. This script creates the necessary service accounts, groups, ACL, SPN, and DNS entries.

* Execute "DC-CORP - 5 - Install AdcsCertificationAuthority.ps1" from a PowerShell console. This optional step configures AD CS.

* Execute "DC-CORP - 6 - DC-CORP - 6 - Configure GPO.ps1" from a PowerShell console. This optional step configures GPO to trust MIM Portal.




## Configuring MIM-CORE
* MIM-CORE will host the MIM Sync service and SQL. RDP into the VM using the credential you've created in the deployment steps.
* Before you start, you'll need SQL 2014 and MIM 2016 installation image. You may be able to use a more recent version of SQL server but this installation script has only been tested on SQL 2014.
* Copy of the PowerShell scripts from the **MIM-Lab/MIM 2016 Sync Server/MIM 2016 Sync Server/Scripts/MIM-CORE/** folder to the VM on C:\Scripts
* Execute "MIM-CORE - 1 - Join Domain.ps1" from a PowerShell console. This script from join the VM to the CORP domain. The VM will need to be restarted.
* Execute "MIM-CORE - 2 - Install-WindowsFeature.ps1" from a PowerShell console. This step installs .Net used by SQL and SMTP-Server for relaying email messages. This step can take up to 10 minutes.
* Execute "MIM-CORE - 3 - Install SQL.ps1" from a PowerShell console. You'll need to have the SQL 2014 Installation disk mounted on drive E:\ prior to executing the script. This script installs the SQL server.


