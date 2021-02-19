# Welcome to the MECM-IT wiki!

## **Get-CMContentLocationRequest.ps1**

Based on the PackageID and Version or ContentID we will create a Content-Location-Request to the Management Point
The Return will give us back DP's which has the Content based on the Boundary-Groups and SuperPeers:

![Get-CMContentLocationRequest-1](file:///C:/Users/hefuchs/OneDrive%20-%20Microsoft/Pictures/GitHub/Get-CMContentLocationRequest.PNG)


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

![Enable-CMDistributionPointMCC-1](file:///C:/Users/hefuchs/OneDrive%20-%20Microsoft/Pictures/GitHub/Enable-DistributionPointMCC-1.PNG)


In the SMSProvider.log you will see that a Instance-Change occured on the SMS_SC_SysResList

select top 1000 * from SCCM_Audit 
where TableName = N'SC_SysResUse_Property'
and By_Component = N'SMS Provider'
order by changetime desc

![Enable-CMDistributionPointMCC-2](file:///C:/Users/hefuchs/OneDrive%20-%20Microsoft/Pictures/GitHub/Enable-DistributionPointMCC-2.PNG)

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

![Invoke-CMDataDiscoveryRecord-1](file:///C:/Temp/Github/Invoke-CMDataDiscoveryRecord.PNG)

Call inside Powershell ISE give us the possiblity to navigate and browse the Object:

![Invoke-CMDataDiscoveryRecord-2](file:///C:/Temp/Github/Invoke-CMDataDiscoveryRecord-2.PNG)




