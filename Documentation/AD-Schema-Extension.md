# Active Directory Schema Extension

## Environment

- Server: DC01
- Utility: extadsch.exe
- Configuration Manager build: 9141

## Implementation

Executed the Configuration Manager schema extension utility on DC01.

## Result

Successfully extended the Active Directory schema.

## Security Configuration

Delegated Full Control on the System Management container to the SCCM-SERVER computer account, including descendant objects.

## Validation

The utility reported successful execution.

Log location: C:\ExtADSch.log
