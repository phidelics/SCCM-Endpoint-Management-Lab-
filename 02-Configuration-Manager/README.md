# Lab 02: Microsoft Configuration Manager Installation

## Objective

Install and configure Microsoft Configuration Manager in an Active Directory environment.

The objective is to establish a working primary site capable of discovering domain computers, installing Configuration Manager clients and managing software deployments.

This lab also documents the SQL Server connectivity issue encountered during installation and the steps used to resolve it.

---

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation |
| Domain | ad.bamlab.test |
| Domain Controller | DC01.ad.bamlab.test |
| Domain Controller IP | 192.168.246.10 |
| Configuration Manager Server | SCCM-SERVER.ad.bamlab.test |
| Configuration Manager Server IP | 192.168.246.20 |
| Operating System | Windows Server 2022 Standard Evaluation |
| Server RAM | 12 GB |
| Virtual CPUs | 4 |
| Virtual Disk | 200 GB |
| Configuration Manager Version | 5.00.9141.1000 |
| Site Code | BML |
| Site Name | Bamidele Endpoint Management Lab |
| SQL Server Location | SCCM-SERVER.ad.bamlab.test |
| Network | VMware VMnet8 NAT |
| Subnet | 192.168.246.0/24 |

### Infrastructure Prerequisites

Before beginning this lab, confirm:

- DC01 is operational.
- Active Directory Domain Services is running.
- DNS resolution works.
- SCCM-SERVER is joined to the domain.
- SCCM-SERVER can communicate with DC01.
- The server has sufficient memory and disk space.

### Validation

On SCCM-SERVER:

```powershell
hostname
```

Expected:

```text
SCCM-SERVER
```

Verify domain membership:

```powershell
(Get-CimInstance Win32_ComputerSystem).Domain
```

Expected:

```text
ad.bamlab.test
```

Verify DNS:

```powershell
Resolve-DnsName DC01.ad.bamlab.test
```

Expected IP address:

```text
192.168.246.10
```

---

## 2. Install Configuration Manager Prerequisites

Configuration Manager requires several Windows Server roles, features and supporting components.

### Windows Server Roles and Features

Open Server Manager.

1. Select Manage > Add Roles and Features.
2. Choose Role-based or feature-based installation.
3. Select SCCM-SERVER.
4. Install the required Windows Server features.

The required components depend on the Configuration Manager roles being installed.

For this lab, the server was prepared to host the primary site, management point and distribution point.

### Windows ADK

Install a Windows Assessment and Deployment Kit version supported by the selected Configuration Manager release.

The Windows ADK provides deployment tools used by Configuration Manager.

Where operating system deployment is required, install the matching Windows PE add-on.

### Other Prerequisites

Install or configure the following as required by the selected Configuration Manager release:

- Microsoft .NET Framework components
- Windows Remote Differential Compression
- Windows Management Instrumentation
- IIS components for the selected site system roles
- Microsoft ODBC Driver for SQL Server
- SQL Server and required management tools

Use the Microsoft Configuration Manager prerequisite checker to identify missing or incompatible components.

Do not assume that a prerequisite is satisfied merely because the software is installed.

---

## 3. Install SQL Server

SQL Server provides the database platform for Configuration Manager.

### SQL Server Configuration

| Setting | Value |
|---|---|
| SQL Server Host | SCCM-SERVER |
| Domain | ad.bamlab.test |
| Configuration Manager Site | BML |
| SQL Server Version | Not recorded |
| SQL Instance | Verify from installed configuration |
| SQL Collation | Verify from installed configuration |

The SQL Server installation was completed before Configuration Manager site installation.

### Installation Procedure

1. Mount the SQL Server installation media.
2. Launch SQL Server Installation Center.
3. Select Installation.
4. Choose New SQL Server stand-alone installation.
5. Complete the product and licensing steps.
6. Select Database Engine Services.
7. Configure the SQL Server instance.
8. Configure service accounts.
9. Select the required authentication mode.
10. Add the appropriate SQL Server administrators.
11. Complete installation.

The exact SQL Server release, instance settings and service accounts must be recorded from the installed environment before rebuilding the lab.

### Verify SQL Server Services

Open PowerShell:

```powershell
Get-Service |
Where-Object {
    $_.Name -like "MSSQL*" -or
    $_.Name -like "SQLAgent*"
}
```

Confirm that the required SQL Server Database Engine service is running.

### Verify SQL Connectivity

If SQL Server Management Studio is installed:

1. Open SQL Server Management Studio.
2. Connect to the SQL Server instance.
3. Confirm that the database engine is accessible.

Run:

```sql
SELECT @@VERSION AS SQLServerVersion;
```

Check the server collation:

```sql
SELECT SERVERPROPERTY('Collation') AS ServerCollation;
```

Record the results for future rebuilds.

Configuration Manager requires a supported SQL Server version and collation.

---

## 4. Install Microsoft Configuration Manager

### Site Configuration

| Setting | Value |
|---|---|
| Site Type | Primary Site |
| Site Code | BML |
| Site Name | Bamidele Endpoint Management Lab |
| Site Server | SCCM-SERVER.ad.bamlab.test |
| SQL Server | SCCM-SERVER.ad.bamlab.test |
| Installation Directory | C:\Program Files\Microsoft Configuration Manager |

### Installation Procedure

1. Mount the Configuration Manager installation media.
2. Run the Configuration Manager setup program.
3. Select Install.
4. Choose Install a Configuration Manager primary site.
5. Complete the licensing steps.
6. Download or specify the required prerequisite files.
7. Select the appropriate server and client languages.
8. Configure the site code and site name.
9. Configure the SQL Server database connection.
10. Configure the SMS Provider.
11. Configure the required site system roles.
12. Complete the prerequisite checks.
13. Resolve blocking prerequisite errors.
14. Begin installation.

The original installation encountered SQL connectivity problems that prevented the site from initialising correctly.

The troubleshooting process is documented below.

---

## 5. Troubleshooting: Configuration Manager SQL Connectivity

### Problem

During Configuration Manager installation, the site failed to initialise correctly.

Observed symptoms included:

- Configuration Manager console connection failures.
- Missing SMS_EXECUTIVE service.
- Repeated SQL connection errors in Configuration Manager logs.
- Configuration Manager components failing to initialise.

SQL Server was accessible through independent connectivity tests.

However, those tests did not establish that Configuration Manager itself could connect successfully.

### Investigation

The troubleshooting focused on:

1. SQL Server service availability.
2. SQL Server network connectivity.
3. SQL Server authentication.
4. Configuration Manager component logs.
5. SQL Server client drivers.
6. Configuration Manager site initialisation.

### Verify SQL Server Services

```powershell
Get-Service |
Where-Object {
    $_.Name -like "MSSQL*" -or
    $_.Name -like "SQLAgent*"
}
```

### Check Installed ODBC Drivers

Run:

```powershell
Get-OdbcDriver |
Where-Object {
    $_.Name -like "*SQL Server*"
} |
Select-Object Name, Platform
```

This lists installed SQL Server ODBC drivers.

To inspect the installed ODBC Driver 18 package version:

```powershell
Get-ItemProperty `
"HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*" |
Where-Object {
    $_.DisplayName -like "*ODBC Driver 18 for SQL Server*"
} |
Select-Object DisplayName, DisplayVersion
```

Depending on the installation, the driver may be registered elsewhere in the Windows uninstall registry.

### Driver Versions Investigated

| Driver Version | Observed Result |
|---|---|
| ODBC Driver 18.7.1.1 | Configuration Manager SQL connectivity problems |
| ODBC Driver 18.4.1.1 | Site services and console subsequently became operational |

### Resolution

The installed Microsoft ODBC Driver 18 version was changed from 18.7.1.1 to 18.4.1.1.

Following the change, Configuration Manager services became operational and the console successfully connected to the primary site.

This was the observed resolution in this lab.

The evidence supports an ODBC driver compatibility issue in this particular installation. It does not establish that ODBC Driver 18.7.1.1 is incompatible with every Configuration Manager environment.

### Verification

Check Configuration Manager services:

```powershell
Get-Service |
Where-Object {
    $_.Name -like "SMS*"
} |
Select-Object Name, Status
```

Confirm that the SMS_EXECUTIVE service exists and is running:

```powershell
Get-Service SMS_EXECUTIVE
```

Expected:

```text
Running
```

Open the Configuration Manager console and confirm that it connects to site BML.

---

## 6. Verify Configuration Manager Site Installation

After resolving the SQL connectivity problem, the Configuration Manager console became operational.

### Site Information

The following details were verified in the console:

| Property | Value |
|---|---|
| Site Code | BML |
| Site Name | Bamidele Endpoint Management Lab |
| Site Type | Primary Site |
| Parent Site | None |
| Version | 5.00.9141.1000 |
| Build | 9141 |
| Site Server | SCCM-SERVER.ad.bamlab.test |
| SQL Server | SCCM-SERVER.ad.bamlab.test |
| SMS Provider | SCCM-SERVER.ad.bamlab.test |

### Verification Procedure

1. Open the Configuration Manager console.
2. Navigate to Administration.
3. Expand Site Configuration.
4. Select Sites.
5. Select the BML primary site.
6. Open Properties.
7. Verify the site configuration.

### Check Core Services

```powershell
Get-Service SMS_EXECUTIVE
```

```powershell
Get-Service SMS_SITE_COMPONENT_MANAGER
```

Confirm that the services are present and running.

### Check Configuration Manager Logs

The primary site logs are located under:

```text
C:\Program Files\Microsoft Configuration Manager\Logs
```

Useful logs include:

| Log | Purpose |
|---|---|
| ConfigMgrSetup.log | Configuration Manager setup |
| sitecomp.log | Site component installation and maintenance |
| smsexec.log | SMS Executive service activity |
| hman.log | Hierarchy Manager activity |
| distmgr.log | Distribution Manager activity |
| mpcontrol.log | Management Point health |

Example:

```powershell
Get-Content `
"C:\Program Files\Microsoft Configuration Manager\Logs\sitecomp.log" `
-Tail 50
```

The log should be reviewed for current errors rather than relying only on service status.

---

## 7. Configure Active Directory System Discovery

Active Directory System Discovery allows Configuration Manager to discover computers from Active Directory.

### Configuration Steps

1. Open the Configuration Manager console.
2. Navigate to Administration > Hierarchy Configuration > Discovery Methods.
3. Open Active Directory System Discovery.
4. Enable discovery.
5. Add the Active Directory container containing the target computers.

For this lab:

```text
LDAP://CN=Computers,DC=ad,DC=bamlab,DC=test
```

6. Enable recursive discovery where required.
7. Apply the configuration.
8. Run full discovery.

### Verify Discovery

Open:

```text
C:\Program Files\Microsoft Configuration Manager\Logs\adsysdis.log
```

Example:

```powershell
Get-Content `
"C:\Program Files\Microsoft Configuration Manager\Logs\adsysdis.log" `
-Tail 40
```

The lab log confirmed:

```text
Discovered object:
WIN11-DELAK
```

A Discovery Data Record was successfully created.

### Verify in Console

Navigate to:

Assets and Compliance > Devices

Confirm that:

```text
WIN11-DELAK
```

appears.

---

## 8. Configure Boundaries and Boundary Groups

Configuration Manager uses boundaries and boundary groups for site assignment and site system location.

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
| Type | IP Address Range |
| Starting Address | 192.168.246.1 |
| Ending Address | 192.168.246.254 |
| Description | BAMLAB VMware Network |

### Create Boundary Group

Navigate to:

Administration > Hierarchy Configuration > Boundary Groups

Create:

```text
BAMLAB-Lab-BoundaryGroup
```

Add the lab IP range boundary.

Under References:

1. Enable site assignment.
2. Select site BML.
3. Add SCCM-SERVER as the site system server.
4. Save the configuration.

### Problem Encountered

The Windows 11 client installation wizard initially reported:

```text
Some of the selected resources are not assigned to any site.
```

The wizard also indicated that one resource was outside the site's boundaries.

### Resolution

Configured the lab IP range boundary and associated it with a boundary group assigned to site BML.

The client installation process was subsequently completed.
