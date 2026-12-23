# Lab 01: Configuration Manager Infrastructure

## Objective

Build a virtualised Windows Server environment to support Microsoft Configuration Manager, Active Directory, software packaging and endpoint management.

The environment provides a domain controller, a dedicated Configuration Manager server and a Windows 11 client for testing software deployments.

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation |
| Host CPU | Intel Core i7-8700 |
| Host RAM | 32 GB |
| Domain Controller | DC01 |
| Configuration Manager Server | SCCM-SERVER |
| Client Computer | WIN11-DELAK |
| Domain | ad.bamlab.test |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 |
| Network | VMware VMnet8 NAT |
| Subnet | 192.168.246.0/24 |
| Configuration Manager Site Code | BML |

### Virtual Machine Resources

| Resource | DC01 | SCCM-SERVER |
|---|---|---|
| RAM | 4 GB | 12 GB |
| Virtual CPUs | Not recorded | 4 |
| Virtual Disk | Not recorded | 200 GB |
| IP Address | 192.168.246.10 | 192.168.246.20 |
| Operating System | Windows Server 2022 | Windows Server 2022 |

The Domain Controller's RAM allocation was reduced from approximately 14 GB to 4 GB to free resources for Configuration Manager.

The server restarted successfully after the adjustment.

---

## 2. Configure VMware Networking

VMware Workstation VMnet8 provides NAT networking for the lab.

### Network Configuration

| Setting | Value |
|---|---|
| Virtual Network | VMnet8 |
| Network Type | NAT |
| Subnet | 192.168.246.0 |
| Subnet Mask | 255.255.255.0 |
| Gateway | 192.168.246.2 |
| DHCP Range | 192.168.246.128 - 192.168.246.254 |

### Configuration Steps

1. Open VMware Workstation.
2. Navigate to Edit > Virtual Network Editor.
3. Select VMnet8.
4. Configure the network as NAT.
5. Set the subnet to 192.168.246.0.
6. Set the subnet mask to 255.255.255.0.
7. Open DHCP Settings.
8. Configure the DHCP range.
9. Apply the changes.

Assign both Windows Server virtual machines to VMnet8.

Static server addresses should remain outside the DHCP allocation range.

### Validation

Run on each server:

**powershell
ipconfig /all**


Confirm the correct IP address, subnet mask, gateway and DNS configuration.

---

## 3. Configure the Domain Controller

### Server Details

| Setting | Value |
|---|---|
| Hostname | DC01 |
| IP Address | 192.168.246.10 |
| Domain | ad.bamlab.test |
| RAM | 4 GB |
| Services | Active Directory Domain Services, DNS |

### Installation Steps

1. Create a Windows Server 2022 virtual machine.
2. Assign the VM to VMware VMnet8.
3. Install Windows Server.
4. Install VMware Tools.
5. Rename the computer to DC01.
6. Configure the static IP address.
7. Restart the server.

### Install Active Directory Domain Services

1. Open Server Manager.
2. Select Manage > Add Roles and Features.
3. Choose Role-based or feature-based installation.
4. Select DC01.
5. Select Active Directory Domain Services.
6. Include the required management tools.
7. Install the role.

### Promote the Domain Controller

1. In Server Manager, select the notification flag.
2. Click Promote this server to a domain controller.
3. Select Add a new forest.
4. Enter:
**ad.bamlab.test**
5. Configure the Directory Services Restore Mode password.
6. Continue through the DNS and additional options.
7. Confirm the NetBIOS domain name.
8. Complete the prerequisite checks.
9. Click Install.
10. Allow the server to restart.

Keep the DSRM password secure. Do not store it in GitHub.

### Verify Active Directory

Open PowerShell:

powershell
Get-ADDomain

Verify the domain name:
**ad.bamlab.test**

Check DNS:

powershell
Resolve-DnsName ad.bamlab.test


Verify the domain controller:

```powershell
Get-ADDomainController
```

Expected domain controller:
DC01

---

## 4. Configure SCCM-SERVER

### Server Configuration

| Setting | Value |
|---|---|
| Hostname | SCCM-SERVER |
| Operating System | Windows Server 2022 Standard Evaluation |
| IP Address | 192.168.246.20 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.246.2 |
| Preferred DNS | 192.168.246.10 |
| RAM | 12 GB |
| Virtual CPUs | 4 |
| Virtual Disk | 200 GB |

### Installation Steps

1. Create a new virtual machine in VMware Workstation.
2. Install Windows Server 2022.
3. Install VMware Tools.
4. Rename the computer to SCCM-SERVER.
5. Assign the virtual machine to VMnet8.
6. Configure the static network settings.
7. Restart the server.

### Configure Static IP Address

Open:

Control Panel > Network and Sharing Center > Change adapter settings

1. Right-click the Ethernet adapter.
2. Select Properties.
3. Open Internet Protocol Version 4 (TCP/IPv4).
4. Select Use the following IP address.

Enter:

IP Address:       192.168.246.20
Subnet Mask:      255.255.255.0
Default Gateway:  192.168.246.2
Preferred DNS:    192.168.246.10

Click OK to save.

### Verify Network Configuration
**powershell
ipconfig /all**


Confirm that the configured addresses are correct.

---

## 5. Join SCCM-SERVER to Active Directory

Before joining the domain, verify that SCCM-SERVER can resolve the domain controller.

powershell
Resolve-DnsName DC01.ad.bamlab.test


Expected IP:

192.168.246.10


### Domain Join Procedure

1. Open Server Manager.
2. Select Local Server.
3. Click the computer's workgroup or domain setting.
4. Select Change.
5. Choose Domain.
6. Enter:


ad.bamlab.test


7. Provide authorised domain credentials.
8. Confirm the domain welcome message.
9. Restart SCCM-SERVER.

### Verify Domain Membership

Run:

powershell
(Get-CimInstance Win32_ComputerSystem).Domain


Expected:


ad.bamlab.test


Verify the domain controller is reachable:

powershell
Test-Connection 192.168.246.10 -Count 4


---

## 6. Windows 11 Client Configuration

Windows 11 is used as the managed endpoint for Configuration Manager software deployment testing.

### Network Configuration

| Setting | Value |
|---|---|
| Computer Name | WIN11-DELAK |
| Domain | ad.bamlab.test |
| IPv4 Address | 192.168.246.131 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.246.2 |
| DNS Server | 192.168.246.10 |
| IP Assignment | DHCP |
| Network | VMnet8 |

The recorded IP address was assigned by DHCP and may change.

### Verify Client Networking

On Windows 11:

powershell
ipconfig /all


Verify domain membership:

powershell
(Get-CimInstance Win32_ComputerSystem).Domain


Test connectivity to the domain controller:

powershell
Test-NetConnection DC01.ad.bamlab.test -Port 53


Test connectivity to SCCM-SERVER:

powershell
Test-NetConnection SCCM-SERVER.ad.bamlab.test -Port 445

These tests validate DNS service connectivity and SMB connectivity respectively.

### Virtual Machine Storage

The Windows 11 virtual machine was relocated to:

D:\SCCM-Lab\VMs\Windows11

The relocation was completed using VMware Workstation.

The VM was subsequently booted and tested successfully.

The original C: copy should only be removed after confirming that the VM configuration and virtual disks are running from D:.

---

## 7. Infrastructure Validation

The following checks were completed during the lab.

| Test | Result |
|---|---|
| DC01 installation | Successful |
| Active Directory configuration | Successful |
| DNS configuration | Successful |
| SCCM-SERVER domain join | Successful |
| SCCM-SERVER to DC01 connectivity | Successful |
| Windows 11 domain membership | Successful |
| Windows 11 DNS resolution | Successful |
| SCCM-SERVER to Windows 11 SMB connectivity | Successful |
| Remote WMI connectivity | Successful |

### Useful Validation Commands

Check computer identity:

powershell
hostname


Check network configuration:

powershell
ipconfig /all


Check DNS resolution:

powershell
Resolve-DnsName ad.bamlab.test


Check domain membership:

powershell
(Get-CimInstance Win32_ComputerSystem).Domain


Check SMB connectivity:

powershell
Test-NetConnection WIN11-DELAK.ad.bamlab.test -Port 445


Check remote WMI from SCCM-SERVER:

powershell
Get-WmiObject -Class Win32_OperatingSystem -ComputerName WIN11-DELAK


Remote WMI was successfully tested using authorised domain administrator credentials.

---

## 8. Troubleshooting Notes

### Issue 1: Host Memory Pressure

**Problem**

The lab host has 32 GB RAM, which must be shared between the host operating system and multiple virtual machines.

**Action**

Reduced DC01 memory 
