
# Lab 03: Software Packaging with Microsoft Configuration Manager

## Objective

Package a Windows application using Microsoft Configuration Manager, configure its installation and detection methods, and distribute the application content to a Distribution Point.

This lab uses 7-Zip as a practical example of MSI application packaging.

The completed application will be deployed to a Windows 11 client through Software Center in the subsequent deployment lab.

---

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Configuration Manager Site | BML |
| Site Server | SCCM-SERVER |
| Domain | ad.bamlab.test |
| Distribution Point | SCCM-SERVER.ad.bamlab.test |
| Application | 7-Zip |
| Application Version | 26.06 |
| Architecture | x64 |
| Installer Type | MSI |
| Installer File | 7z2606-x64.msi |
| Application Name | 7-Zip 26.06 (x64) |
| Package ID | BML00003 |
| Target Client | WIN11-DELAK |

### Prerequisites

Before beginning:

- Configuration Manager must be operational.
- The site server must have a working Distribution Point.
- The 7-Zip MSI installer must be available.
- A source directory must exist on SCCM-SERVER.
- The site server must have permission to read the application source.

---

## 2. Prepare the Application Source

Application installation files should be stored in a consistent directory structure.

For this lab, the source directory was:

```text
C:\SCCM-Sources\Applications\7-Zip
```

### Create the Directory

On SCCM-SERVER, open PowerShell as Administrator:

```powershell
New-Item `
-Path "C:\SCCM-Sources\Applications\7-Zip" `
-ItemType Directory `
-Force
```

Copy the 7-Zip MSI installer into the directory.

Expected file:

```text
C:\SCCM-Sources\Applications\7-Zip\7z2606-x64.msi
```

### Verify the Installer

```powershell
Test-Path "C:\SCCM-Sources\Applications\7-Zip\7z2606-x64.msi"
```

Expected:

```text
True
```

---

## 3. Configure the Source Share

Configuration Manager must be able to access the application source files.

The source directory was shared using:

```text
\\SCCM-SERVER\SCCM-Sources
```

### Create the SMB Share

On SCCM-SERVER:

1. Open File Explorer.
2. Navigate to `C:\SCCM-Sources`.
3. Right-click the folder.
4. Select Properties.
5. Open Sharing > Advanced Sharing.
6. Select Share this folder.
7. Set the share name to:

```text
SCCM-Sources
```

8. Configure the required share permissions.
9. Save the configuration.

### Source Share Permissions

The lab ultimately included these permissions:

| Account | Share Permission |
|---|---|
| BAMLAB\Administrator | Full Control |
| BAMLAB\SCCM-SERVER$ | Read |
| BAMLAB\Domain Computers | Read |
| NT AUTHORITY\SYSTEM | Read |

The successful resolution involved explicitly granting SYSTEM Read permission at the share level.

For a production environment, permissions should be restricted to the accounts and computer identities that require access.

### NTFS Permissions

The source directory must also have appropriate NTFS permissions.

Verify:

```powershell
icacls "C:\SCCM-Sources"
```

The site server computer account should have the necessary read permissions.

The local SYSTEM account must also be able to read the source files.

### Verify Share Permissions

```powershell
Get-SmbShareAccess -Name "SCCM-Sources"
```

### Verify the Source Path

```powershell
Test-Path "\\SCCM-SERVER\SCCM-Sources\Applications\7-Zip\7z2606-x64.msi"
```

Expected:

```text
True
```

This test should be performed using the security context that Configuration Manager uses to access the source.

---

## 4. Create the 7-Zip Application

Open the Configuration Manager console.

Navigate to:

Software Library > Application Management > Applications

### Create Application

1. Right-click Applications.
2. Select Create Application.
3. Select Automatically detect information about this application from installation files.
4. Select Windows Installer (*.msi file).
5. Enter the MSI source path:

```text
\\SCCM-SERVER\SCCM-Sources\Applications\7-Zip\7z2606-x64.msi
```

6. Click Next.
7. Allow Configuration Manager to read the MSI metadata.
8. Review the imported application information.

### Application Properties

| Property | Value |
|---|---|
| Name | 7-Zip 26.06 (x64) |
| Publisher | 7-Zip |
| Software Version | 26.06 |
| Installation Type | Windows Installer |
| Architecture | x64 |

Complete the Create Application Wizard.

Verify that the application appears under Applications.

---

## 5. Configure the Deployment Type

Open the application properties.

Navigate to:

Deployment Types

Select the Windows Installer deployment type.

### Installation Command

```cmd
msiexec.exe /i "7z2606-x64.msi" /qn /norestart
```

### Command Explanation

| Parameter | Purpose |
|---|---|
| msiexec.exe | Windows Installer executable |
| /i | Installs the MSI package |
| /qn | Installs without displaying a user interface |
| /norestart | Prevents Windows Installer from automatically restarting the device |

The `/q` switch also supports quiet installation. `/qn` explicitly specifies no user interface.

### Installation Behaviour

Configure:

```text
Install for system
```

This allows Configuration Manager to install the application using the local SYSTEM context.

Users do not need local administrator privileges to initiate the installation through Software Center.

### Detection Method

For MSI applications, Configuration Manager can automatically configure detection using the MSI Product Code.

Verify that the detection method identifies the installed 7-Zip application.

The exact MSI Product Code should be recorded from the imported deployment type.

Do not substitute a guessed Product Code.

### Verify Detection

After installation, Configuration Manager should detect that 7-Zip is installed.

A successful detection result allows Software Center to report:

```text
Installed
```

---

## 6. Distribute Application Content

Once the application is created, distribute its installation files to the Distribution Point.

### Distribution Procedure

1. Open Software Library.
2. Expand Application Management.
3. Select Applications.
4. Right-click 7-Zip 26.06 (x64).
5. Select Distribute Content.
6. Click Next.
7. Confirm the application content.
8. On Content Destination, select Add.
9. Choose Distribution Point.
10. Select:

```text
SCCM-SERVER.ad.bamlab.test
```

11. Complete the wizard.

### Monitor Distribution

Navigate to:

Monitoring > Distribution Status > Content Status

Select:

```text
7-Zip 26.06 (x64)
```

Check the distribution status.

Expected:

```text
Success
```

---

## 7. Troubleshooting: Content Distribution Failure

### Problem

The first attempt to distribute 7-Zip failed.

Configuration Manager reported:

```text
The source directory
\\SCCM-SERVER\SCCM-Sources\Applications\7-Zip\
for package BML00003 does not exist.
```

However, the source directory and MSI file were present.

### Investigation

The following checks were performed.

#### Verify the Local Source

```powershell
Test-Path "C:\SCCM-Sources\Applications\7-Zip\7z2606-x64.msi"
```

Result:

```text
True
```

#### Verify the Network Source

The source path was accessible when tested using the interactive domain administrator account.

However, this did not prove that Configuration Manager could access it under the SYSTEM security context.

### Test as SYSTEM

A SYSTEM PowerShell session was opened using PsExec.

Example:

```powershell
.\PsExec.exe -s -i powershell.exe
```

Verify the account:

```powershell
whoami
```

Expected:

```text
nt authority\system
```

Test the MSI:

```powershell
Test-Path "\\SCCM-SERVER\SCCM-Sources\Applications\7-Zip\7z2606-x64.msi"
```

Initial result:

```text
Access is denied
False
```

This confirmed that the problem involved access through the SMB share.

---

## 8. Investigate SMB Permissions

### Share Permissions

```powershell
Get-SmbShareAccess -Name "SCCM-Sources"
```

The output confirmed that the SCCM-SERVER computer account had Read permission.

### NTFS Permissions

```powershell
icacls "C:\SCCM-Sources\Applications\7-Zip\7z2606-x64.msi"
```

The MSI permissions included:

```text
BAMLAB\SCCM-SERVER$: Read & Execute
NT AUTHORITY\SYSTEM: Full Control
```

### Local Access Test

Under SYSTEM:

```powershell
Test-Path "C:\SCCM-Sources\Applications\7-Zip\7z2606-x64.msi"
```

Result:

```text
True
```

### SMB Access Test

Under SYSTEM:

```powershell
Test-Path "\\localhost\SCCM-Sources\Applications\7-Zip\7z2606-x64.msi"
```

Result:

```text
Access is denied
False
```

This demonstrated that local file access worked while SMB access failed.

---

## 9. Investigate Windows SMB Events

Open Event Viewer.

Navigate to:

Applications and Services Logs >
Microsoft >
Windows >
SMBServer >
Security

### Event Details

| Property | Value |
|---|---|
| Event ID | 1006 |
| Account | BAMLAB\SCCM-SERVER$ |
| Share | SCCM-Sources |
| Status | 0xC0000022 |
| Error | Access Denied |

The event confirmed that the SMB server denied access to the source share.

Authentication succeeded, but access was denied during authorisation.

The existing computer-account permissions appeared correct, so the investigation focused on the effective share permissions used during the access attempt.

---

## 10. Resolution: Grant SYSTEM Read Access

The successful change was to explicitly grant the local SYSTEM account Read access at the SMB share level.

On SCCM-SERVER, open PowerShell as Administrator.

Run:

```powershell
Grant-SmbShareAccess `
-Name "SCCM-Sources" `
-AccountName "NT AUTHORITY\SYSTEM" `
-AccessRight Read `
-Force
```

### Verify Permissions

```powershell
Get-SmbShareAccess -Name "SCCM-Sources"
```

Confirm:

```text
NT AUTHORITY\SYSTEM Allow Read
```

### Verify Source Access

In the SYSTEM PowerShell session:

```powershell
Test-Path "\\SCCM-SERVER\SCCM-Sources\Applications\7-Zip\7z2606-x64.msi"
```

Expected:

```text
True
```

### Result

After the permission change, the application content was successfully distributed.

The observed result supports a share-level authorisation problem.

The investigation did not establish why the existing computer-account Read permission was insufficient.

---

## 11. Verify Content Distribution

Return to:

Monitoring > Distribution Status > Content Status

Select:

```text
7-Zip 26.06 (x64)
```

### Final Distribution Result

| Property | Result |
|---|---|
| Application | 7-Zip 26.06 (x64) |
| Package ID | BML00003 |
| Distribution Point | SCCM-SERVER |
| Content Distribution | Success |

The application content was successfully transferred to the Distribution Point.

---

## 12. Validate the Application Installation

After packaging and distribution, 7-Zip was deployed to the Windows 11 test device through Software Center.

### Client

```text
WIN11-DELAK
```

### Verification

On Windows 11:

```powershell
Test-Path "C:\Program Files\7-Zip\7z.exe"
```

Expected:

```text
True
```

The user-initiated installation completed successfully through Software Center.

The full deployment procedure is documented separately in the application deployment lab.

---

## 13. Lessons Learned

1. Application packaging requires both a valid installer and a reliable source location.

2. Successful access using an administrator account does not prove that the Configuration Manager site server can access the same source.

3. SMB share permissions and NTFS permissions are evaluated separately.

4. Testing under the SYSTEM security context can reveal access problems that are not visible during interactive administrator testing.

5. Windows SMBServer security events can provide useful evidence when troubleshooting access-denied errors.

6. Configuration Manager content distribution should be verified before deploying an application.

7. A successful deployment requires a valid installation command and an appropriate detection method.

---

## Outcome

Successfully packaged 7-Zip 26.06 (x64) as a Windows Installer application in Microsoft Configuration Manager.

The application was configured for silent installation, distributed to the SCCM-SERVER Distribution Point and subsequently installed on WIN11-DELAK through Software Center.

The SMB permissions failure was investigated and resolved using a targeted share permission change.

**Lab Status: Completed**
