
# Lab 04: Software Center and Client Management

## Objective

Install the Microsoft Configuration Manager client on a domain-joined Windows 11 computer, configure site assignment and verify Software Center functionality.

The objective is to prepare a managed endpoint capable of receiving applications from Configuration Manager and allowing users to install available software without requiring local administrator privileges.

---

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Configuration Manager Site | BML |
| Site Server | SCCM-SERVER |
| Management Point | SCCM-SERVER.ad.bamlab.test |
| Domain | ad.bamlab.test |
| Client Computer | WIN11-DELAK |
| Client Operating System | Windows 11 |
| Client IP Address | 192.168.246.131 |
| Configuration Manager Client Version | 5.00.9141.1011 |
| Connection Type | Intranet |
| Network | VMware VMnet8 NAT |

### Prerequisites

Before installing the Configuration Manager client:

- The primary site must be operational.
- The Windows 11 computer must be joined to Active Directory.
- Active Directory System Discovery must be configured.
- The device must be discoverable in Configuration Manager.
- A boundary group must support site assignment.
- The site server must be able to communicate with the Windows 11 computer.
- The account used for client push must have appropriate administrative permissions.

---

## 2. Configure Active Directory System Discovery

Active Directory System Discovery identifies domain computers and creates their resource records in Configuration Manager.

### Configuration Steps

On SCCM-SERVER:

1. Open the Configuration Manager console.
2. Navigate to Administration.
3. Expand Hierarchy Configuration.
4. Select Discovery Methods.
5. Open Active Directory System Discovery.
6. Enable discovery.
7. Add the Active Directory container:

```text
LDAP://CN=Computers,DC=ad,DC=bamlab,DC=test
```

8. Enable recursive discovery if required.
9. Apply the configuration.
10. Run full discovery.

### Verify Discovery

Open the discovery log:

```text
C:\Program Files\Microsoft Configuration Manager\Logs\adsysdis.log
```

PowerShell:

```powershell
Get-Content `
"C:\Program Files\Microsoft Configuration Manager\Logs\adsysdis.log" `
-Tail 40
```

The lab log confirmed that Configuration Manager discovered:

```text
WIN11-DELAK
```

A Discovery Data Record was successfully created.

### Verify in Console

Navigate to:

Assets and Compliance > Devices

Confirm that WIN11-DELAK appears.

Note that device discovery does not mean the Configuration Manager client is installed.

---

## 3. Configure Site Boundaries

Configuration Manager uses boundaries to identify network locations and boundary groups for site assignment and site system selection.

### Lab Network

```text
192.168.246.0/24
```

### Create IP Range Boundary

Navigate to:

Administration > Hierarchy Configuration > Boundaries

Create an IP address range boundary.

| Setting | Value |
|---|---|
| Boundary Type | IP Address Range |
| Starting IP | 192.168.246.1 |
| Ending IP | 192.168.246.254 |
| Description | BAMLAB VMware Network |

### Create Boundary Group

Navigate to:

Administration > Hierarchy Configuration > Boundary Groups

Create:

```text
BAMLAB-Lab-BoundaryGroup
```

Configure:

1. Add the lab IP range boundary.
2. Open the References tab.
3. Enable site assignment.
4. Select site BML.
5. Add SCCM-SERVER as the site system server.
6. Save the configuration.

### Verification

Confirm that WIN11-DELAK falls within the configured IP range.

The boundary group should reference site BML and the appropriate site system server.

---

## 4. Configure Client Push Installation

Client push allows Configuration Manager to initiate client installation remotely.

### Configuration Steps

On SCCM-SERVER:

1. Open the Configuration Manager console.
2. Navigate to Administration > Site Configuration > Sites.
3. Select site BML.
4. Select Client Installation Settings.
5. Open Client Push Installation.

### General Settings

Configure:

- Enable automatic site-wide client push installation.
- Select Workstations.
- Leave Servers unchecked.

### Installation Account

Under Accounts, configure an account with administrative access to the target computer.

The isolated lab used:

```text
BAMLAB\Administrator
```

For production environments, use a dedicated account with restricted permissions.

Do not store passwords in GitHub.

---

## 5. Verify Client Push Connectivity

Before initiating installation, confirm that SCCM-SERVER can communicate with WIN11-DELAK.

### DNS Resolution

On SCCM-SERVER:

```powershell
Resolve-DnsName WIN11-DELAK.ad.bamlab.test
```

Expected IP:

```text
192.168.246.131
```

The client uses DHCP, so its address may change.

### SMB Connectivity

```powershell
Test-NetConnection WIN11-DELAK.ad.bamlab.test -Port 445
```

Expected:

```text
TcpTestSucceeded : True
```

### Administrative Share

```powershell
Test-Path "\\WIN11-DELAK\ADMIN$"
```

Expected:

```text
True
```

The command must be executed using an account authorised to access the administrative share.

### Remote WMI

```powershell
Get-WmiObject `
-Class Win32_OperatingSystem `
-ComputerName WIN11-DELAK
```

A successful response confirms remote WMI access using the current credentials.

---

## 6. Install the Configuration Manager Client

### Installation Procedure

On SCCM-SERVER:

1. Open the Configuration Manager console.
2. Navigate to Assets and Compliance > Devices.
3. Locate WIN11-DELAK.
4. Right-click the device.
5. Select Install Client.
6. Select the appropriate site.
7. Complete the installation wizard.

The installation request is processed by Configuration Manager.

A successful wizard does not necessarily mean the client has finished installing.

### Monitor Server-Side Installation

On SCCM-SERVER:

```powershell
Get-Content `
"C:\Program Files\Microsoft Configuration Manager\Logs\ccm.log" `
-Tail 40
```

This log records client push activity.

### Monitor Client-Side Installation

On WIN11-DELAK:

```powershell
Get-Content `
"C:\Windows\ccmsetup\Logs\ccmsetup.log" `
-Tail 30
```

The log is created after the client installation process starts.

---

## 7. Troubleshooting: Client Push Error 53

### Problem

The initial client push failed.

The server-side log reported:

```text
NetUseAdd failed: 53
```

Configuration Manager could not access:

```text
\\WIN11-DELAK\ADMIN$
```

### Investigation

DNS resolution succeeded, but TCP port 445 was unreachable.

On Windows 11, the Server service was running:

```powershell
Get-Service LanmanServer
```

The ADMIN$ share existed:

```powershell
Get-SmbShare -Name ADMIN$
```

The File and Printer Sharing (SMB-In) firewall rule was disabled for the Domain network profile.

### Resolution

First, verify the active network profile:

```powershell
Get-NetConnectionProfile
```

For a DomainAuthenticated network, enable the appropriate Domain-profile SMB rule:

```powershell
Get-NetFirewallRule `
-DisplayName "File and Printer Sharing (SMB-In)" |
Where-Object {
    $_.Profile -eq "Domain"
} |
Enable-NetFirewallRule
```

### Verification

From SCCM-SERVER:

```powershell
Test-NetConnection WIN11-DELAK.ad.bamlab.test -Port 445
```

Result:

```text
TcpTestSucceeded : True
```

Administrative share access:

```powershell
Test-Path "\\WIN11-DELAK\ADMIN$"
```

Result:

```text
True
```

---

## 8. Troubleshooting: WMI and RPC Connectivity

### Problem

After SMB connectivity was restored, the client push log reported:

```text
0x800706ba
```

RPC server unavailable.

It also reported:

```text
0x80070005
```

Access denied.

The errors occurred while accessing:

```text
root\cimv2
```

### Investigation

Client push requires remote WMI and RPC communication.

The SMB connection was successful, but remote WMI access initially failed.

### Resolution

On WIN11-DELAK, enable the appropriate Windows Management Instrumentation firewall rules for the active Domain profile.

```powershell
Get-NetFirewallRule `
-DisplayGroup "Windows Management Instrumentation (WMI)" |
Where-Object {
    $_.Profile -eq "Domain"
} |
Enable-NetFirewallRule
```

Do not disable Windows Firewall or enable NTLM fallback merely to bypass the problem.

### Verification

From SCCM-SERVER:

```powershell
Get-WmiObject `
-Class Win32_OperatingSystem `
-ComputerName WIN11-DELAK
```

The command successfully returned operating system information.

This confirmed that remote WMI access was functioning.

---

## 9. Troubleshooting: Missing Site Assignment

### Problem

The client installation wizard reported:

```text
Some of the selected resources are not assigned to any site.
```

It also indicated that one resource was outside the configured site boundaries.

### Resolution

Created an IP range boundary covering the lab network and associated it with a boundary group.

The boundary group was configured for site BML assignment.

After completing the boundary configuration, the client installation proceeded.

---

## 10. Verify Client Installation

### Installation Result

The Windows 11 client installation completed successfully.

The client log reported:

```text
CcmSetup is exiting with return code 0
```

### Verify Client Service

On WIN11-DELAK:

```powershell
Get-Service CcmExec
```

Result:

```text
Running
```

Display name:

```text
SMS Agent Host
```

### Open Configuration Manager Properties

Press Windows + R.

Run:

```text
control smscfgrc
```

The following properties were verified:

| Property | Value |
|---|---|
| Assigned Management Point | SCCM-SERVER.ad.bamlab.test |
| Site Code | SMS:BML |
| Client Version | 5.00.9141.1011 |
| Connection Type | Currently intranet |
| Client Certificate | Self-signed |

This confirmed that the Configuration Manager client was installed and assigned to site BML.

---

## 11. Open Software Center

On WIN11-DELAK:

1. Open the Windows Start menu.
2. Search for Software Center.
3. Launch the application.
4. Select Applications.

Software Center displays applications deployed to the device or user.

### Application Availability

Applications deployed with the purpose:

```text
Available
```

can be installed by the user when required.

Applications deployed with the purpose:

```text
Required
```

are installed according to their deployment settings and schedule.

### Test Application

The first application used in this lab was:

```text
7-Zip 26.06 (x64)
```

The application appeared in Software Center after being deployed to the Windows 11 test collection.

The installation was initiated manually and completed successfully.

---

## 12. Client Policy Retrieval

If a newly deployed application does not appear immediately, the client may need to retrieve updated policy.

### Procedure

On WIN11-DELAK:

1. Open Control Panel.
2. Open Configuration Manager.
3. Select Actions.
4. Select Machine Policy Retrieval & Evaluation Cycle.
5. Click Run Now.

Alternatively, open Configuration Manager Properties using:

```text
control smscfgrc
```

Return to Software Center and check the Applications section.

### Useful Client Logs

| Log | Purpose |
|---|---|
| ccmsetup.log | Client installation |
| LocationServices.log | Management Point and content location |
| ClientLocation.log | Client site assignment |
| PolicyAgent.log | Policy retrieval |
| AppDiscovery.log | Application detection |
| AppEnforce.log | Application installation |
| CAS.log | Content access |
| ContentTransferManager.log | Content download management |

Client logs are normally located under:

```text
C:\Windows\CCM\Logs
```

The client installation log is located under:

```text
C:\Windows\ccmsetup\Logs
```

---

## 13. Validation

| Test | Result |
|---|---|
| Active Directory discovery | Successful |
| Windows 11 discovered in SCCM | Successful |
| SMB connectivity | Successful |
| Remote WMI connectivity | Successful |
| Boundary group assignment | Configured |
| Client installation | Successful |
| ccmsetup return code | 0 |
| SMS Agent Host service | Running |
| Site assignment | BML |
| Software Center application availability | Successful |
| 7-Zip installation | Successful |

---

## 14. Lessons Learned

1. Active Directory discovery does not automatically install the Configuration Manager client.

2. A successful client installation wizard does not guarantee that the client has installed.

3. Client push requires access to administrative shares and remote WMI/RPC.

4. Windows Firewall can prevent client installation even when DNS resolution succeeds.

5. Boundary groups are important for site assignment and content location.

6. Configuration Manager client logs provide the evidence required to verify installation.

7. Software Center depends on a functioning Configuration Manager client and the appropriate application deployment policy.

---

## Outcome

Successfully installed and configured the Microsoft Configuration Manager client on WIN11-DELAK.

The client was assigned to site BML and communicated with SCCM-SERVER.

Software Center became available and successfully displayed the deployed 7-Zip application.

The user initiated installation through Software Center, and the application installed successfully.

**Lab Status: Completed**
