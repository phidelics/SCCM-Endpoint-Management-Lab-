
# Lab 01: Configuration Manager Infrastructure

## Objective

Build a virtualised Windows Server environment to support Microsoft Configuration Manager, Active Directory integration, software packaging and endpoint management.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation |
| Host CPU | Intel Core i7-8700 |
| Host RAM | 32 GB |
| Domain Controller | DC01 |
| Domain | ad.bamlab.test |
| Configuration Manager Server | SCCM-SERVER |
| Operating System | Windows Server 2022 |
| Network | VMware VMnet8 NAT |
| Subnet | 192.168.246.0/24 |

## Domain Controller

- Hostname: DC01
- IP address: 192.168.246.10
- Services: Active Directory Domain Services and DNS
- RAM allocation: 4 GB

The Domain Controller's RAM allocation was reduced from approximately 14 GB to 4 GB to free resources for the Configuration Manager lab.

The server restarted successfully following the adjustment.

## Configuration Manager Server

- Hostname: SCCM-SERVER
- IP address: 192.168.246.20
- Subnet mask: 255.255.255.0
- Default gateway: 192.168.246.2
- Preferred DNS: 192.168.246.10
- RAM allocation: 12 GB
- Virtual processors: 4
- Virtual disk: 200 GB
- Operating system: Windows Server 2022 Standard Evaluation

## Network Configuration

VMware Workstation VMnet8 provides NAT networking.

The DHCP allocation range is:

192.168.246.128 - 192.168.246.254

Static IP addresses were configured outside this range.

## Validation

The following tests were completed successfully:

1. Ping from SCCM-SERVER to DC01.
2. DNS resolution of ad.bamlab.test.
3. Active Directory domain membership verification.

The Configuration Manager server successfully joined the ad.bamlab.test domain.

## Current Status

Completed:
- Windows Server installation
- VMware Tools installation
- Static IP configuration
- DNS configuration
- Active Directory domain join
- Network connectivity validation

Pending:
- SQL Server installation
- Configuration Manager installation
- Configuration Manager client deployment
- Software Center application deployment

## Lessons Learned

- Virtual machine memory allocation affects host performance.
- Active Directory requires reliable DNS configuration.
- Static IP addresses should be assigned outside DHCP allocation ranges.
- Domain membership should be validated before deploying enterprise management services.
