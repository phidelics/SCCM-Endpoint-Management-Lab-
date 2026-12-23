# Lab 03: Software Packaging - 7-Zip

## Objective

Validate silent installation and uninstallation of an MSI application in preparation for deployment through Microsoft Configuration Manager.

## Lab Environment

- Application: 7-Zip
- Version: 26.06
- Architecture: x64
- Installer type: MSI
- Test operating system: Windows 11
- Domain: ad.bamlab.test
- Test user: Standard domain user

## Installation Command

```cmd
msiexec /i "C:\Temp\7z2606-x64.msi" /qn /norestart /L*v "C:\Temp\7zip-install.log"
```

*# Uninstallation Command

```cmd
m*iexec /x "C:\Temp\7z2606-x64.msi" *qn /*orestart /L*v "C:\Temp\7zip-uninstall.log"
```

## Validation

### Silent Installation

The MSI was installed successfully using an elevated Command Prompt.

The application was subsequently confirmed to be installed.

Result: PASS

### Silent Uninstallation

The MSI was uninstalled using Windows Installer's silent uninstall command.

The application was subsequently confirmed to be removed.

Result: PASS

## Lessons Learned

- MSI packages support standardised installation and removal commands.
- The /qn switch suppresses the user interface.
- The /norestart switch prevents automatic restarts.
- Windows Installer logging supports troubleshooting.
- Standard users typically require elevation for manual system-wide installation.
- Configuration Manager can deploy applications under the LocalSystem context without requiring users to enter administrator credentials.

## Next Steps

- Create a Configuration Manager application.
- Configure MSI detection rules.
- Distribute content to a Distribution Point.
- Deploy the application to a device collection.
- Validate installation through Software Center.

## Current Status

MSI packaging validation completed.

Configuration Manager deployment pending site-server recovery.
