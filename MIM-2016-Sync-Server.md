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

  ![Deploy Pix 1](https://github.com/paulwu/MIM-Lab/blob/master/MIM%202016%20Sync%20Server/MIM%202016%20Sync%20Server/Wiki/img/1.VS%20Deploy1.jpg?raw=true)

* In the "Deploy to Resource Group" screen, enter the appropriate subscription, create a new resource group and click [Deploy]
  ![Deploy Pix 1](https://github.com/paulwu/MIM-Lab/blob/master/MIM%202016%20Sync%20Server/MIM%202016%20Sync%20Server/Wiki/img/3.VS%20Deploy3.jpg?raw=true)

* Fill out the parameters and click [Save]. By default, the **Edit parameters** dialog box will show a list of suggested values. You can change the default values but you may need to modify the PowerShell scripts to reflect your alternate names. For pip_dns_prefix and storageAccount_name, replace the "[date]" with today's date so the result looks like for example: "mim20161212". The workstation_ip address should be the public facing IP address for your workstation computer so we can build an inbound security rule to allow RDP into the VMs. To see your public IP address, Bing "What's my IP".

  ![Deploy Pix 1](https://github.com/paulwu/MIM-Lab/blob/master/MIM%202016%20Sync%20Server/MIM%202016%20Sync%20Server/Wiki/img/4.VS%20Deploy4.jpg?raw=true)

* Enter the Admin password when prompted. This will be the password used to access the VM.
  ![Deploy Pix 1](https://github.com/paulwu/MIM-Lab/blob/master/MIM%202016%20Sync%20Server/MIM%202016%20Sync%20Server/Wiki/img/5.VS%20Deploy5.jpg?raw=true)

* Verify the deployment by logging into Azure Portal > Resource Groups > MIM2016SyncServer. Example the entry for PIP-DC-CORP and PIP-MIM-CORE to obtain the DNS name label. You'll need them to RDP into the servers.

## Configuring DC-CORE
* DC-CORE will be the domain controller. RDP into the VM using the credential you've created in the deployment steps.
* Copy of the PowerShell scripts from the Scripts\DC-CORP folder to the VM on C:\Scripts



## Configuring MIM-CORE
