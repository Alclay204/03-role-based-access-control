# Role-Based Access Control PowerShell Automation

## Overview

This folder contains the planned PowerShell automation scripts for my Role-Based Access Control (RBAC) Identity and Access Management (IAM) project.

These scripts will automate Active Directory security group management, AGDLP implementation, departmental resource configuration, NTFS permissions, SMB share permissions, access validation, and security auditing.

## Automation Objectives

- Automate Active Directory security group creation.
- Implement AGDLP security group nesting.
- Automate departmental resource creation.
- Configure NTFS permissions.
- Configure SMB share permissions.
- Automate employee role assignments.
- Enforce the principle of least privilege.
- Remove unnecessary access permissions.
- Identify excessive permissions.
- Generate security audit reports.
- Reduce administrative errors.
- Improve operational efficiency.
- Demonstrate PowerShell automation skills.

## Planned PowerShell Script Inventory

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | 01-New-RBACGroups.ps1 | Create RBAC security groups | Pending |
| 02 | 02-New-DepartmentFolders.ps1 | Create departmental folders | Pending |
| 03 | 03-New-SMBShares.ps1 | Configure SMB shared resources | Pending |
| 04 | 04-Set-NTFSPermissions.ps1 | Configure NTFS permissions | Pending |
| 05 | 05-Set-SharePermissions.ps1 | Configure SMB share permissions | Pending |
| 06 | 06-Set-GroupNesting.ps1 | Configure AGDLP group nesting | Pending |
| 07 | 07-Assign-EmployeeRoles.ps1 | Assign approved employee roles | Pending |
| 08 | 08-Remove-EmployeeAccess.ps1 | Remove unnecessary permissions | Pending |
| 09 | 09-Get-GroupMembershipAudit.ps1 | Audit security group memberships | Pending |
| 10 | 10-Get-NTFSPermissionAudit.ps1 | Audit NTFS permissions | Pending |
| 11 | 11-Validate-RBACAccess.ps1 | Support resource access validation | Pending |
| 12 | 12-Find-ExcessivePermissions.ps1 | Identify excessive access assignments | Pending |
| 13 | 13-Export-AccessMatrix.ps1 | Export resource permission matrix | Pending |
| 14 | 14-Generate-RBACReport.ps1 | Generate final RBAC audit report | Pending |

## Automation Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Domain Controller | DC01 |
| Client Workstation | CL01 |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Pro |
| Domain | corp.example.test |
| Network | 192.168.75.0/24 |
| Server IP Address | 192.168.75.10 |
| Client IP Address | 192.168.75.20 |
| PowerShell Version | Windows PowerShell 5.1 |
| Directory Services | Active Directory Domain Services |
| File System | NTFS |
| File Sharing | SMB |

## Required PowerShell Modules

| Module | Purpose |
|---|---|
| ActiveDirectory | Active Directory user and group administration |
| SmbShare | SMB shared resource administration |
| Microsoft.PowerShell.Security | NTFS access control management |
| Microsoft.PowerShell.Management | File system and resource management |
| Microsoft.PowerShell.Utility | Reporting and data processing |
| Microsoft.PowerShell.Diagnostics | Windows event log analysis |

## Planned Automation Workflow

```mermaid
flowchart TD
    A[Review Approved Access Requirements]
    A --> B[Create Global Security Groups]
    B --> C[Create Domain Local Groups]
    C --> D[Configure AGDLP Group Nesting]
    D --> E[Create Departmental Resources]
    E --> F[Configure NTFS Permissions]
    F --> G[Configure SMB Shares and Permissions]
    G --> H[Assign Approved Employee Roles]
    H --> I[Validate Effective Access]
    I --> J[Audit Security Permissions]
    J --> K[Identify Excessive Access]
    K --> L[Review and Remediate Findings]
    L --> M[Generate Final Audit Report]
```

## Global Security Groups

| Department | Global Security Group |
|---|---|
| Information Technology | SG-IT |
| Human Resources | SG-HR |
| Finance | SG-Finance |
| Operations | SG-Operations |
| Sales | SG-Sales |
| Management | SG-Management |
| Help Desk | SG-HelpDesk |

## Domain Local Security Groups

| Security Group | Permission |
|---|---|
| DL-IT-Read | Read IT resources |
| DL-IT-Modify | Modify IT resources |
| DL-HR-Read | Read HR resources |
| DL-HR-Modify | Modify HR resources |
| DL-Finance-Read | Read Finance resources |
| DL-Finance-Modify | Modify Finance resources |
| DL-Operations-Read | Read Operations resources |
| DL-Operations-Modify | Modify Operations resources |
| DL-Sales-Read | Read Sales resources |
| DL-Sales-Modify | Modify Sales resources |
| DL-Management-Modify | Modify Management resources |
| DL-HelpDesk-Read | Read Help Desk resources |
| DL-HelpDesk-Modify | Modify Help Desk resources |
| DL-Shared-Read | Read shared resources |
| DL-Shared-Modify | Modify shared resources |

## Planned PowerShell Command Examples

### Import Active Directory Module

```powershell
Import-Module ActiveDirectory
```

### Review Active Directory Security Groups

```powershell
Get-ADGroup -Filter * |
    Select-Object Name, GroupScope, GroupCategory
```

### Create a Global Security Group

```powershell
New-ADGroup `
    -Name "SG-HR" `
    -GroupScope Global `
    -GroupCategory Security
```

### Create a Domain Local Security Group

```powershell
New-ADGroup `
    -Name "DL-HR-Modify" `
    -GroupScope DomainLocal `
    -GroupCategory Security
```

### Configure AGDLP Group Nesting

```powershell
Add-ADGroupMember `
    -Identity "DL-HR-Modify" `
    -Members "SG-HR"
```

### Review Nested Group Membership

```powershell
Get-ADGroupMember `
    -Identity "DL-HR-Modify" `
    -Recursive
```

### Create a Departmental Folder

```powershell
New-Item `
    -Path "C:\CorporateShares\HR" `
    -ItemType Directory `
    -Force
```

### Review NTFS Permissions

```powershell
Get-Acl -Path "C:\CorporateShares\HR" |
    Format-List
```

### Review SMB Shares

```powershell
Get-SmbShare
```

### Review SMB Share Permissions

```powershell
Get-SmbShareAccess -Name "HR"
```

### Review Current User Security Groups

```powershell
whoami /groups
```

### Export Security Group Inventory

```powershell
Get-ADGroup -Filter * |
    Select-Object Name, GroupScope, GroupCategory |
    Export-Csv `
        -Path ".\SecurityGroupInventory.csv" `
        -NoTypeInformation
```

These commands are illustrative examples, not complete production-ready scripts. Existing objects, organizational unit paths, administrative privileges, and approved permissions must be verified before execution.

## Planned Script Validation Tests

| Test ID | Validation Test | Expected Result | Status |
|---|---|---|---|
| PS-001 | PowerShell syntax validation | No syntax errors | Pending |
| PS-002 | Required module validation | Required modules available | Pending |
| PS-003 | Global security group creation | Approved groups created | Pending |
| PS-004 | Domain local group creation | Approved groups created | Pending |
| PS-005 | Duplicate group handling | Duplicate creation prevented | Pending |
| PS-006 | Departmental folder creation | Required folders created | Pending |
| PS-007 | SMB share creation | Approved shares configured | Pending |
| PS-008 | NTFS permission configuration | Approved permissions assigned | Pending |
| PS-009 | SMB permission configuration | Approved permissions assigned | Pending |
| PS-010 | AGDLP group nesting | Correct group relationships established | Pending |
| PS-011 | Employee role assignment | Approved membership assigned | Pending |
| PS-012 | Employee access removal | Unnecessary membership removed | Pending |
| PS-013 | Invalid input handling | Invalid requests rejected | Pending |
| PS-014 | Error handling | Errors recorded appropriately | Pending |
| PS-015 | Authorized access validation | Approved access successful | Pending |
| PS-016 | Unauthorized access validation | Unauthorized access denied | Pending |
| PS-017 | Excessive permission detection | Unapproved permissions identified | Pending |
| PS-018 | CSV report generation | Accurate sanitized reports generated | Pending |
| PS-019 | Repeat execution validation | Unnecessary duplicate changes prevented | Pending |
| PS-020 | Rollback procedure validation | Approved previous configuration restored | Pending |

## PowerShell Development Standards

Each script will include, where applicable:

- Script name and description.
- Author information.
- Version information.
- Required PowerShell modules.
- Prerequisites.
- Parameter definitions.
- Input validation.
- Error handling.
- Logging and reporting.
- Meaningful output messages.
- Administrative privilege validation.
- Security considerations.
- Usage examples.
- Rollback considerations.
- Comment-based help.

## Secure Automation Practices

- Never hardcode passwords.
- Never publish authentication credentials.
- Use approved administrative identities.
- Validate input before execution.
- Verify existing objects before creation.
- Implement structured error handling.
- Use least privilege whenever possible.
- Preserve required system permissions.
- Back up existing configurations before modification.
- Use WhatIf and Confirm where supported.
- Review proposed changes before execution.
- Record administrative actions.
- Validate script execution results.
- Test scripts within an isolated virtual environment.

## Access Control Validation Requirements

Automated permission inventories will be compared against the approved resource permission matrix.

Actual resource access will also be tested using fictional, non-administrative employee accounts on the Windows 11 client.

Group membership and permission inventories alone do not establish effective access.

Both NTFS and SMB permissions, inherited permissions, nested group memberships, and current user security tokens must be considered.

## Planned Automation Reports

| Report | Purpose |
|---|---|
| SecurityGroupInventory.csv | Inventory of configured security groups |
| GroupMembershipAudit.csv | Employee and nested group membership |
| NTFSPermissionAudit.csv | NTFS access control inventory |
| SMBPermissionAudit.csv | SMB share permission inventory |
| ResourceAccessMatrix.csv | Approved and observed resource permissions |
| ExcessivePermissions.csv | Identified unapproved access assignments |
| AccessValidationResults.csv | Authorized and unauthorized access test results |
| RBACSecurityAuditReport.md | Final security audit summary |

## Security Controls

- Role-Based Access Control
- Principle of least privilege
- Separation of duties
- Group-based permission management
- Access provisioning
- Access deprovisioning
- Resource access enforcement
- Secure automation
- Security auditing
- Change management
- Effective access validation
- Administrative accountability

## Security Framework Alignment

This educational project explores security practices associated with:

- NIST Cybersecurity Framework 2.0
- NIST SP 800-53 AC-2: Account Management
- NIST SP 800-53 AC-3: Access Enforcement
- NIST SP 800-53 AC-5: Separation of Duties
- NIST SP 800-53 AC-6: Least Privilege
- NIST SP 800-53 AU-2: Event Logging
- NIST SP 800-53 AU-6: Audit Record Review, Analysis, and Reporting
- NIST SP 800-53 CM-3: Configuration Change Control
- CIS Control 5: Account Management
- CIS Control 6: Access Control Management
- CIS Control 8: Audit Log Management
- Zero Trust security principles

This project does not represent formal compliance certification.

## Skills Being Developed

- Identity and Access Management
- Identity Governance and Administration
- Role-Based Access Control
- PowerShell scripting
- Active Directory automation
- AGDLP permission management
- Security group administration
- NTFS permission automation
- SMB share administration
- Access control auditing
- CSV data processing
- Error handling
- Secure automation
- Security troubleshooting
- Change management
- Security reporting
- Technical documentation

## Security and Privacy

All scripts will be developed and tested within an authorized and isolated virtual lab environment.

All employee identities and organizational resources will be fictional.

Passwords, authentication credentials, private cryptographic keys, authentication tokens, and sensitive personal information will not be published.

## Script Development Progress

| Category | Planned | Completed |
|---|---|---|
| Security group and AGDLP automation | 2 | 0 |
| Resource and permission configuration | 4 | 0 |
| Employee access management | 2 | 0 |
| Security auditing and validation | 4 | 0 |
| Reporting and documentation | 2 | 0 |
| Total | 14 | 0 |

## Project Status

Planned - Individual PowerShell scripts will be developed, tested, validated, and uploaded during the hands-on RBAC implementation.

## Navigation

- [Return to Project 3](../README.md)
- [RBAC Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Screenshot Evidence](../screenshots/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Automate the configuration. Enforce least privilege. Validate every permission.**
