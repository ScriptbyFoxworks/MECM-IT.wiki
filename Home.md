# Welcome to the MECM-IT wiki!

## **Get-CMContentLocationRequest.ps1**

Based on the PackageID and Version or ContentID we will create a Content-Location-Request to the Management Point
The Return will give us back DP's which has the Content based on the Boundary-Groups and SuperPeers:

![Get-CMContentLocationRequest](https://user-images.githubusercontent.com/79326367/108549932-2399d880-72ee-11eb-86c3-97092e85c0dd.PNG)


## **Enable-DistributionPointMCC.ps1**

The Microsoft Connected Cache (MCC) is implemented by the SiteControlFile. At the Moment there is no direct Provider to configure this by a WMI-Method or PowerShell-CmdLet.

Through SQL you can look at the Properties of the System-Resource:

select Props from vSMS_SC_SysResUse_SDK where RoleName = N'SMS Distribution Point' and ServerName = N'DP01.FOXWORKS.INTERNAL'

Properties:

  <Property Name="Flags" Value1="" Value2="" Value3="4" />
  <Property Name="LEDBATEnabled" Value1="" Value2="" Value3="1" />
  <Property Name="DoincEnabled" Value1="" Value2="" Value3="1" />
  <Property Name="DistributeOnDemand" Value1="" Value2="" Value3="0" />
  <Property Name="LocalDriveDOINC" Value1="Automatic" Value2="" Value3="0" />
  <Property Name="DiskSpaceDOINC" Value1="GB" Value2="" Value3="90" />
  <Property Name="RetainDOINCCache" Value1="" Value2="" Value3="0" />
  <Property Name="AgreeDOINCLicense" Value1="" Value2="" Value3="1" />
  <Property Name="MaintenanceMode" Value2="Jul  6 2020  8:51AM" Value3="0" />

The Flags - Property is activating (Value 4) or deactivating (Value 0) the MCC-Installation

![Enable-DistributionPointMCC-1](https://user-images.githubusercontent.com/79326367/108549891-154bbc80-72ee-11eb-8bb5-a6f55f930f7d.PNG)


In the SMSProvider.log you will see that a Instance-Change occured on the SMS_SC_SysResList

select top 1000 * from SCCM_Audit 
where TableName = N'SC_SysResUse_Property'
and By_Component = N'SMS Provider'
order by changetime desc

![Enable-DistributionPointMCC-2](https://user-images.githubusercontent.com/79326367/108549912-1aa90700-72ee-11eb-9987-8e13d30b4efc.PNG)

## **Invoke-CMDataDiscoveryRecord**

The Script itself is straight forward. It uses a couple of functions:

Load-CMMessagingDLL:
Starting with MECM 2006 each Client Installation already has the Messaging.dll

Get-CMMessagingParams:
Here we gather a couple of Information which are necessary to create a successful Messaging-Request.
The Return Type is a Hashtable.

Invoke-CMDataDiscoveryMessage:
Here we call the CM-Messaging.dll fill up the Properties from the Function Get-CMMessagingParams.
After calling the Discovery-Method on the Object we get the Information - this will be returned. We also send the Message to the MP

![Invoke-CMDataDiscoveryRecord](https://user-images.githubusercontent.com/79326367/108549805-f9e0b180-72ed-11eb-8871-b92ae5780db7.PNG)

Call inside Powershell ISE give us the possiblity to navigate and browse the Object:

![Invoke-CMDataDiscoveryRecord-2](https://user-images.githubusercontent.com/79326367/108549838-0402b000-72ee-11eb-86c9-c2f6deb5b33e.PNG)

## **Get-CMPackageFlags.ps1**

This is a little Help-Function to get the PackageFlags - the return is a Hashtable:

![Get-CMPackageFlags-1](https://user-images.githubusercontent.com/79326367/108600551-0cafc080-7398-11eb-9188-8cb2381a3d78.PNG)

## **Get-CMProgramFlags.ps1**

Help-Function to get the ProgramFlags back:

![Get-CMProgramFlags-1](https://user-images.githubusercontent.com/79326367/108600782-5947cb80-7399-11eb-93f9-142685eb58b4.PNG)

## **Get-CMDPLocalityFlags.ps1**

Help-function to get DPLocalityFlags back:

![Get-CMDPLocalityFlags-1](https://user-images.githubusercontent.com/79326367/108621866-9792c880-7435-11eb-96c6-24d502dea707.PNG)

## **Get-CMAppDeploymentOfferFlags.ps1**

Get Deployment-OfferFlags for an Application.
The Input must be the OfferFlags from SMS_DeploymentSummary WMI-Classes
BIT-Comparision is used to gather this Information - The Information is retuned as Array
'PREDEPLOY' = 1
'ONDEMAND' = 2
'ENABLEPROCESSTERMINATION' = 4
'ALLOWUSERSTOREPAIRAPP' = 8
'RELATIVESCHEDULE' = 16
'HIGHIMPACTDEPLOYMENT' = 32 

![Get-CMAppDeploymentOfferFlags](https://user-images.githubusercontent.com/79326367/108622220-8cd93300-7437-11eb-8363-a7206c5f89b5.PNG)

## **Set-CMAppDeploymentOfferFlags**

This Function will set ApplicationDeployment OfferFlags based on the Switches .
The Input must be the AssignmentUniqueID from SMS_DeploymentSummary WMI-Classes.
Only if the BIT-Comparision find a mismatch the Input the Flag will be set. Already existing Flags will not be touched.

![Set-CMAppDeploymentOfferFlags-1](https://user-images.githubusercontent.com/79326367/108622552-d9257280-7439-11eb-9cde-61ca0be6e81a.PNG)

![Set-CMAppDeploymentOfferFlags-2](https://user-images.githubusercontent.com/79326367/108622555-ddea2680-7439-11eb-9e46-bf48a2d19b46.PNG)

## **Set-FileACLPerm.ps1**

This little Function is using the system.security.accesscontrol.filesecurity Object to Set or Reapply NTFS-Permission to a File. The FilePath will be validated in the Paramblock. The UserObjectname-Parameter must be in the Format DOMAIN\USERNAME or BuiltIn NT AUTHORITY\SYSTEM.

![Set-FileACLPerm-1](https://user-images.githubusercontent.com/79326367/109276630-8ae7e900-7816-11eb-94fa-893484ed49f1.PNG)

## **Translate-SID**

Simple Help Function to get the ObjectName of a SID

![Translate-SID-1](https://user-images.githubusercontent.com/79326367/109277521-bddeac80-7817-11eb-80f7-4b73ff196297.PNG)

## **Set-DeploymentTypeRebootBehavior.ps1**
   
This Function will change for one specific or all Deployments of an Application the PostInstallRebootBehavior
To execute the Function the ConfigMgr-CmdLet-Binary must be loaded & PSDrive set already. The Behavior is based on a Validationset: ("BasedOnExitCode","ForceLogOff","ForceReboot","NoAction","ProgramReboot")

![Set-DeploymentTypeRebootBehavior-1](https://user-images.githubusercontent.com/79326367/109289364-6431ae80-7826-11eb-8d1b-13735a28fcda.PNG)
![Set-DeploymentTypeRebootBehavior-2](https://user-images.githubusercontent.com/79326367/109289376-672c9f00-7826-11eb-8952-5dcb92d27961.PNG)


## **Set-DeploymentTypeLogonRequirement.ps1**

Another example how you can modify the Serialized Object.  This Function will change for one specific or all DeploymentTypess of an Application the RequiresLogon-Property (True/False/Null). ValidationSet: "Only when a User is Logged On","Only when no user is Logged On","Whether or not User is Logged On"

![Set-DeploymentTypeLogonRequirement-1](https://user-images.githubusercontent.com/79326367/109290252-aa3b4200-7827-11eb-99fc-b4c5afee3601.PNG)
![Set-DeploymentTypeLogonRequirement-2](https://user-images.githubusercontent.com/79326367/109290266-adcec900-7827-11eb-8fb2-b78652561e9c.PNG)

## **Set-CMApplicationRepairCmd.ps1**

This Function will get the Serialized CMApplication-Object and add/modify the Property RepairCommandline
Set-CMApplicationRepairCmd -CMApplicationName 'CMTrace' -RepairCmdLine "cmd.exe /c Test by PS" -Verbose

![Set-CMApplicationRepairCmd-1](https://user-images.githubusercontent.com/79326367/109304917-4459b500-783d-11eb-9b17-d1aef3dcd141.PNG)
![Set-CMApplicationRepairCmd-2](https://user-images.githubusercontent.com/79326367/109304932-491e6900-783d-11eb-8b36-f4716f6a0b21.PNG)

## **Clear-CMApplicationRepairCmd.ps1**

This Function will get the Serialized CMApplication-Object and clear the Property RepairCommandline for each DeploymentType.
Clear-CMApplicationRepairCmd -CMApplicationName 'CMTrace' -Verbose

![Clear-CMApplicationRepairCmd-1](https://user-images.githubusercontent.com/79326367/109305416-f6917c80-783d-11eb-9d67-96f56397545e.PNG)

## **Get-CMScriptResult.ps1**

This Function will get the Result of RunScript-Operation. 
   $ScriptResults = Get-CMScriptResult -OperationID 16836564 -Verbose -DebugMode
   $ScriptResults | Out-GridView

![Get-CMScriptResult-1](https://user-images.githubusercontent.com/79326367/109322523-b25ca700-7852-11eb-9eb2-62c9f2f8ccf2.PNG)
![Get-CMScriptResult-2](https://user-images.githubusercontent.com/79326367/109322538-b5579780-7852-11eb-8310-feb2f9ed3da1.PNG)

## **Start-CMSoftwareUpdates**

This Function will trigger the ClientSDK to install Updates (including FeatureUpdates) which are assigned/deployed to this System. Can be used with RunScript-Feature. There is no dependency on the Deployment-Configuration (Hidden). You can watch the initiation and progress in the UpdatesDeployment.log and WUAHandler.log of the MECM-Client. 

 Start-CMSoftwareUpdates -Verbose 

![Start-CMSoftwareUpdates-1](https://user-images.githubusercontent.com/79326367/109323663-00be7580-7854-11eb-9173-af76dfb19d40.PNG)

## **Set-CMApplicationBehavior.ps1**

This Function will help you to set or to clear the Process Check List (Install Behavior) for all DeploymentTypes of an Application.
Installed ConfigMgr-Console, ConfigMgr-Drive must be loaded

   Set-ApplicationInstallBehavior -ApplicationName CMTrace -Executable Dummy3.exe -ExeInfo 'Dummy App3' -Verbose
   Set-ApplicationInstallBehavior -ApplicationName CMTrace -Clear -Verbose

![Set-CMApplicationBehavior-1](https://user-images.githubusercontent.com/79326367/109325645-762b4580-7856-11eb-899d-2a94a08d08e1.PNG)
![Set-CMApplicationBehavior-2](https://user-images.githubusercontent.com/79326367/109325650-79263600-7856-11eb-9348-239d4cee42cb.PNG)

## **Get-CollectionMemberships.ps1**

This Function will grab the Collection-Memberships of a CMDevice. The Result is stored in a HashTable and will be returned in a GridView.
Get-Collectionmemberships -SiteCode 'FOX' -SiteServer 'CM01.FOXWORKS.INTERNAL' -Hostname 'WS01' -Verbose

![Get-CollectionMemberships-1](https://user-images.githubusercontent.com/79326367/109326811-eb4b4a80-7857-11eb-8bbe-0dff6d88fdf2.PNG)
![Get-CollectionMemberships-2](https://user-images.githubusercontent.com/79326367/109326819-edada480-7857-11eb-87ff-f9b3535325a3.PNG)


