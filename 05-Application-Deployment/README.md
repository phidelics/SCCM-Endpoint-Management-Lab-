
# Lab 05: Application Deployment with Microsoft Configuration Manager

## Objective

Deploy a packaged application to a selected Windows 11 device using Microsoft Configuration Manager.

This lab demonstrates targeted software deployment using a device collection and the Available deployment purpose.

The user installs the application through Software Center without requiring local administrator privileges.

The application used is 7-Zip 26.06 (x64).

---

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Configuration Manager Site | BML |
| Site Server | SCCM-SERVER |
| Domain | ad.bamlab.test |
| Management Point | SCCM-SERVER.ad.bamlab.test |
| Distribution Point | SCCM-SERVER.ad.bamlab.test |
| Client Device | WIN11-DELAK |
| Client Operating System | Windows 11 |
| Application | 7-Zip 26.06 (x64) |
| Package ID | BML00003 |
| Deployment Purpose | Available |
| Device Collection | BML-Windows11-Software-Testing |
| Collection ID | BML00014 |

### Prerequisites

Before beginning:

- Configuration Manager site BML must be operational.
- WIN11-DELAK must be discovered in Configuration Manager.
- The Configuration Manager client must be installed.
- The client must be assigned to site BML.
- Software Center must be operational.
- The 7-Zip application must exist in Configuration Manager.
- Application content must be distributed successfully to the Distribution Point.

---

## 2. Verify the Application

On SCCM-SERVER, open the Configuration Manager console.

Navigate to:

Software Library > Application Management > Applications

Locate:

```text
7-Zip 26.06 (x64)
```

### Application Configuration

| Setting | Value |
|---|---|
| Application | 7-Zip 26.06 (x64) |
| Publisher | 7-Zip |
| Version | 26.06 |
| Installer | 7z2606-x64.msi |
| Installer Type | Windows Installer |
| Package ID | BML00003 |

### Installation Command

```cmd
msiexec.exe /i "7z2606-x64.msi" /qn /norestart
```

The application was configured to install under the SYSTEM security context.

The MSI deployment type uses a detection method to determine whether the application is installed.

The exact MSI Product Code should be retrieved from the deployment type rather than guessed.

---

## 3. Verify Content Distribution

Before deploying an application, confirm that its content is available on the Distribution Point.

Navigate to:

Monitoring > Distribution Status > Content Status

Locate:

```text
7-Zip 26.06 (x64)
```

Verify that content distribution reports:

```text
Success
```

### Distribution Details

| Property | Value |
|---|---|
| Application | 7-Zip 26.06 (x64) |
| Package ID | BML00003 |
| Distribution Point | SCCM-SERVER.ad.bamlab.test |
| Status | Success |

The original content distribution failure and SMB permissions resolution are documented in Lab 03.

---

## 4. Create a Device Collection

A device collection allows applications to be deployed to selected computers rather than every managed device.

For this lab, the target collection contains only WIN11-DELAK.

### Collection Details

| Property | Value |
|---|---|
| Collection Name | BML-Windows11-Software-Testing |
| Collection ID | BML00014 |
| Collection Type | Device Collection |
| Limiting Collection | All Systems |
| Membership Type | Direct |
| Target Device | WIN11-DELAK |
| Member Count | 1 |

### GUI Procedure

1. Open Assets and Compliance.
2. Select Device Collections.
3. Right-click Device Collections.
4. Select Create Device Collection.
5. Enter:

```text
BML-Windows11-Software-Testing
```

6. Select All Systems as the limiting collection.
7. Click Next.
8. On Membership Rules, select Add Rule.
9. Select Direct Rule.
10. Choose System Resource.
11. Select Name as the attribute.
12. Enter WIN11-DELAK.
13. Select the matching computer.
14. Complete the wizard.
15. Update collection membership.

### PowerShell Alternative

The collection was successfully created using the Configuration Manager PowerShell module.

On SCCM-SERVER:

```powershell
Import-Module "$($env:SMS_ADMIN_UI_PATH)\..\ConfigurationManager.psd1"
```

Switch to the site drive:

```powershell
Set-Location BML:
```

Create the collection:

```powershell
New-CMDeviceCollection `
-Name "BML-Windows11-Software-Testing" `
-LimitingCollectionName "All Systems"
```

Add the Windows 11 computer:

```powershell
Add-CMDeviceCollectionDirectMembershipRule `
-CollectionName "BML-Windows11-Software-Testing" `
-ResourceId (Get-CMDevice -Name "WIN11-DELAK").ResourceID
```

Update collection membership:

```powershell
Invoke-CMCollectionUpdate `
-Name "BML-Windows11-Software-Testing"
```

### Verify Collection

```powershell
Get-CMDeviceCollection `
-Name "BML-Windows11-Software-Testing" |
Select-Object Name, CollectionID, MemberCount
```

### Verified Result

```text
Name                            CollectionID MemberCount
----                            ------------ -----------
BML-Windows11-Software-Testing  BML00014     1
```

This confirmed that the collection was created successfully.

### Important

Do not recreate the collection if it already exists.

For a rebuild, check for an existing collection before running the creation command.

---

## 5. Deploy 7-Zip to the Device Collection

### Deployment Procedure

On SCCM-SERVER:

1. Open Software Library.
2. Expand Application Management.
3. Select Applications.
4. Right-click 7-Zip 26.06 (x64).
5. Select Deploy.

### General

Select the collection:

```text
BML-Windows11-Software-Testing
```

Do not select All Systems or All Users.

### Content

Confirm that the application content is distributed to:

```text
SCCM-SERVER.ad.bamlab.test
```

### Deployment Settings

Configure:

| Setting | Value |
|---|---|
| Action | Install |
| Purpose | Available |

The Available deployment purpose allows the user to initiate installation when needed.

It does not automatically force the application onto the device.

### Scheduling

Configure the deployment to become available as soon as possible.

### User Experience

Configure the deployment so that the application is visible in Software Center.

Review the remaining deployment settings.

Complete the Deploy Software Wizard.

---

## 6. Verify Application Availability

On WIN11-DELAK:

1. Open the Windows Start menu.
2. Search for Software Center.
3. Open Software Center.
4. Select Applications.
5. Locate:

```text
7-Zip 26.06 (x64)
```

### Expected Result

The application appears with an Install option.

This confirms that the deployment is available to the targeted device.

### If the Application Does Not Appear

Open Configuration Manager Properties:

```text
control smscfgrc
```

Select:

Actions > Machine Policy Retrieval & Evaluation Cycle

Click Run Now.

Return to Software Center and refresh the application list.

If the application remains unavailable, review the deployment target, client policy and application deployment logs.

---

## 7. Install 7-Zip Through Software Center

### Installation Procedure

On WIN11-DELAK:

1. Open Software Center.
2. Select Applications.
3. Select 7-Zip 26.06 (x64).
4. Click Install.
5. Allow the application to download and install.
6. Check the installation status.

### Installation Process

Configuration Manager performs the following operations:

1. The client receives the application deployment policy.
2. The client evaluates the application requirements and detection method.
3. The client locates the appropriate Distribution Point.
4. Application content is downloaded if required.
5. The installation command runs.
6. Configuration Manager evaluates the detection method.
7. Software Center updates the application status.

### Verified Result

The 7-Zip application appeared in Software Center.

The installation was initiated manually and completed successfully.

**Deployment Result: Successful**

---

## 8. Verify the Installation

### Software Center

Open Software Center and select 7-Zip.

Expected status:

```text
Installed
```

### Windows File System

On WIN11-DELAK:

```powershell
Test-Path "C:\Program Files\7-Zip\7z.exe"
```

Expected:

```text
True
```

### Application Verification

Open 7-Zip from the Windows Start menu.

Confirm that the application launches successfully.

### Configuration Manager Logs

Client application logs are located under:

```text
C:\Windows\CCM\Logs
```

Useful logs include:

| Log | Purpose |
|---|---|
| AppDiscovery.log | Application detection |
| AppEnforce.log | Installation command execution |
| AppIntentEval.log | Application deployment evaluation |
| CAS.log | Content access |
| ContentTransferManager.log | Content transfer |
| DataTransferService.log | Content download |
| PolicyAgent.log | Policy retrieval |

Example:

```powershell
Get-Content "C:\Windows\CCM\Logs\AppEnforce.log" -Tail 40
```

Use these logs to investigate installation failures or unexpected application status.

---

## 9. Troubleshooting: Missing Device Collection

### Problem

During the initial deployment attempt, the required device collection was not visible in the deployment wizard.

The expected collection was:

```text
BML-Windows11-Software-Testing
```

### Investigation

The Configuration Manager PowerShell module was used to list device collections.

```powershell
Get-CMDeviceCollection |
Select-Object Name, CollectionID, MemberCount |
Format-Table -AutoSize
```

The output contained only the built-in device collections.

The custom collection was not present in the site database.

### Resolution

Created the collection using PowerShell:

```powershell
New-CMDeviceCollection `
-Name "BML-Windows11-Software-Testing" `
-LimitingCollectionName "All Systems"
```

Added WIN11-DELAK using a direct membership rule.

Updated collection membership.

### Verification

The collection was successfully created with:

```text
Collection ID: BML00014
Member Count: 1
```

The collection subsequently became available for application deployment.

---

## 10. Troubleshooting: Application Not Visible

If an application does not appear in Software Center, check the following.

### Verify Collection Membership

```powershell
Get-CMDeviceCollection `
-Name "BML-Windows11-Software-Testing" |
Select-Object Name, CollectionID, MemberCount
```

### Verify Client Site Assignment

On Windows 11:

```text
control smscfgrc
```

Confirm:

```text
Site Code: SMS:BML
```

### Verify Client Service

```powershell
Get-Service CcmExec
```

Expected:

```text
Running
```

### Verify Deployment

In the Configuration Manager console:

1. Open Monitoring.
2. Select Deployments.
3. Locate the 7-Zip deployment.
4. Confirm that the correct collection was targeted.
5. Review deployment status.

### Verify Policy Retrieval

On WIN11-DELAK, run Machine Policy Retrieval & Evaluation Cycle.

Review:

```text
C:\Windows\CCM\Logs\PolicyAgent.log
```

### Verify Content Availability

Confirm that the application content is successfully distributed.

An application may receive deployment policy but still fail to install if its content cannot be retrieved.

---

## 11. Validation Summary

| Test | Result |
|---|---|
| Application created | Successful |
| Application content distributed | Successful |
| Device collection created | Successful |
| Collection membership | 1 device |
| Target device | WIN11-DELAK |
| Deployment purpose | Available |
| Application visible in Software Center | Successful |
| User-initiated installation | Successful |
| 7-Zip installation | Successful |

---

## 12. Lessons Learned

1. Device collections provide controlled application targeting.

2. Application deployments should be tested against a limited collection before wider deployment.

3. Available deployments support self-service installation through Software Center.

4. Application content must be distributed before clients can download and install it.

5. Collection membership must be verified before creating deployments.

6. Configuration Manager PowerShell provides an alternative when GUI configuration is unsuccessful.

7. Successful deployment requires both policy delivery and application installation.

8. Client-side logs provide evidence for troubleshooting application installation problems.

---

## Outcome

Successfully deployed 7-Zip 26.06 (x64) to a Windows 11 client using Microsoft Configuration Manager.

A dedicated device collection was created to restrict the deployment to WIN11-DELAK.

The application was deployed with the Available purpose, appeared in Software Center and was successfully installed by the user.

This completed the first end-to-end application deployment exercise in the SCCM Endpoint Management Lab.

**Lab Status: Completed**
