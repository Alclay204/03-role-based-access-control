# Role-Based Access Control Technical Documentation

## Overview

This folder contains the planned technical implementation procedures, configuration guides, security policies, troubleshooting procedures, and validation documentation for my Role-Based Access Control (RBAC) Identity and Access Management (IAM) project.

The documentation will demonstrate enterprise access management using Active Directory, AGDLP, PowerShell, NTFS permissions, and SMB file sharing.

## Documentation Objectives

- Document enterprise RBAC implementation.
- Establish standardized configuration procedures.
- Document Active Directory security group management.
- Implement AGDLP permission management.
- Document NTFS and SMB permission configurations.
- Enforce the principle of least privilege.
- Document separation of duties.
- Support access control troubleshooting.
- Maintain security audit documentation.
- Demonstrate technical documentation skills.

## Planned Documentation Inventory

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | 01-RBAC-Implementation-Guide.md | Complete RBAC implementation procedures | Pending |
| 02 | 02-Lab-Environment-Configuration.md | Virtual lab infrastructure configuration | Pending |
| 03 | 03-Global-Security-Groups.md | Departmental security group configuration | Pending |
| 04 | 04-Domain-Local-Security-Groups.md | Resource-specific security groups | Pending |
| 05 | 05-AGDLP-Implementation.md | Security group nesting procedures | Pending |
| 06 | 06-Departmental-Folder-Configuration.md | Departmental resource creation | Pending |
| 07 | 07-NTFS-Permissions.md | NTFS permission configuration | Pending |
| 08 | 08-SMB-Share-Permissions.md | Shared resource permission configuration | Pending |
| 09 | 09-Least-Privilege-Implementation.md | Least privilege enforcement procedures | Pending |
| 10 | 10-Separation-of-Duties.md | Administrative responsibility separation | Pending |
| 11 | 11-PowerShell-Automation.md | Automated access management procedures | Pending |
| 12 | 12-Effective-Access-Validation.md | Authorized and unauthorized access testing | Pending |
| 13 | 13-Security-Auditing.md | Security event logging and access auditing | Pending |
| 14 | 14-Troubleshooting-Guide.md | Common RBAC troubleshooting procedures | Pending |
| 15 | 15-Change-Management.md | Access control change management | Pending |
| 16 | 16-Security-Findings-and-Remediation.md | Security findings and corrective actions | Pending |
| 17 | 17-Final-Project-Report.md | Final implementation and assessment report | Pending |
| 18 | 18-Lessons-Learned.md | Project challenges and lessons learned | Pending |

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Domain Controller | DC01 |
| Client Workstation | CL01 |
| Domain | corp.example.test |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Pro |
| Network | 192.168.75.0/24 |
| Server IP Address | 192.168.75.10 |
| Client IP Address | 192.168.75.20 |
| DNS Server | 192.168.75.10 |
| File System | NTFS |
| File Sharing | SMB |
| Automation | PowerShell |

## Implementation Prerequisites

- [ ] Complete Project 01 Active Directory Home Lab.
- [ ] Complete required Project 02 employee identity configurations.
- [ ] Verify domain controller functionality.
- [ ] Verify DNS resolution.
- [ ] Verify domain-joined client connectivity.
- [ ] Verify Active Directory PowerShell module availability.
- [ ] Verify administrative access.
- [ ] Create virtual machine snapshots.
- [ ] Review approved resource permission matrix.
- [ ] Review security group naming conventions.

## Phase 1: RBAC Planning

- Identify employee roles and responsibilities.
- Identify departmental resources.
- Define approved access requirements.
- Develop departmental permission matrices.
- Establish security group naming conventions.
- Identify separation of duties requirements.
- Document access approval procedures.

## Phase 2: Active Directory Security Groups

- Review existing departmental security groups.
- Verify global security group scopes.
- Create domain local security groups.
- Assign employees to approved global groups.
- Configure nested security group memberships.
- Implement the AGDLP permission model.
- Validate security group configurations.

## Phase 3: Departmental Resource Configuration

Create the following departmental resources:

| Resource | Planned Folder Path |
|---|---|
| IT | C:\CorporateShares\IT |
| HR | C:\CorporateShares\HR |
| Finance | C:\CorporateShares\Finance |
| Operations | C:\CorporateShares\Operations |
| Sales | C:\CorporateShares\Sales |
| Management | C:\CorporateShares\Management |
| Help Desk | C:\CorporateShares\HelpDesk |
| Shared | C:\CorporateShares\Shared |

File services will be hosted within the isolated lab for educational purposes. Production environments should generally separate file services from domain controllers.

## Phase 4: Permission Configuration

- Configure NTFS permissions.
- Configure SMB share permissions.
- Assign permissions to domain local security groups.
- Review inherited permissions.
- Preserve required system and administrative access.
- Remove unnecessary broad access assignments.
- Restrict Full Control permissions.
- Implement least privilege.
- Validate effective permissions.

## Phase 5: PowerShell Automation

PowerShell automation will support:

- Security group creation.
- Departmental folder creation.
- SMB share configuration.
- NTFS permission configuration.
- Security group nesting.
- Employee role assignments.
- Access removal.
- Security group membership auditing.
- Excessive permission identification.
- Permission reporting.
- Security validation.

## Phase 6: Access Control Validation

| Test ID | Validation Test | Expected Result |
|---|---|---|
| RBAC-001 | Verify global security groups | Correct groups configured |
| RBAC-002 | Verify domain local security groups | Correct groups configured |
| RBAC-003 | Verify AGDLP group nesting | Approved nesting validated |
| RBAC-004 | Verify departmental folders | Required folders available |
| RBAC-005 | Verify SMB shares | Approved shares configured |
| RBAC-006 | Verify NTFS permissions | Approved permissions configured |
| RBAC-007 | Authorized read access | Read access granted |
| RBAC-008 | Authorized modify access | Modify access granted |
| RBAC-009 | Unauthorized access | Access denied |
| RBAC-010 | Read-only modification attempt | Modification denied |
| RBAC-011 | Cross-department access | Unapproved access denied |
| RBAC-012 | Management access | Approved access validated |
| RBAC-013 | Permission inheritance | Inheritance reviewed |
| RBAC-014 | Employee role change | Access updated correctly |
| RBAC-015 | Excessive permission detection | Unapproved access identified |
| RBAC-016 | Access removal | Unnecessary access revoked |
| RBAC-017 | Security event logging | Configured events recorded |
| RBAC-018 | Audit report generation | Sanitized report generated |

All validation tests are pending implementation.

## Planned Administrative Commands

The following commands will support configuration reviews and troubleshooting.

### Verify Active Directory Security Groups

```powershell
Get-ADGroup -Filter * |
    Select-Object Name, GroupScope, GroupCategory
```

### Review Global Security Group Membership

```powershell
Get-ADGroupMember -Identity "SG-HR"
```

### Review Nested Group Membership

```powershell
Get-ADGroupMember -Identity "DL-HR-Modify" -Recursive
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

### Verify Domain Connectivity

```powershell
Test-ComputerSecureChannel -Verbose
```

### Verify DNS Resolution

```powershell
Resolve-DnsName corp.example.test
```

These commands are planned examples. They will be executed on the appropriate lab systems after the required resources have been configured.

## Troubleshooting Procedures

| Issue | Troubleshooting Approach |
|---|---|
| Employee cannot access resource | Review group membership and effective permissions |
| Employee has excessive access | Review nested groups and inherited permissions |
| Read-only employee can modify files | Review NTFS and SMB permissions |
| Security group changes not reflected | Refresh the user logon session and review group membership |
| Shared folder unavailable | Verify SMB share configuration and connectivity |
| Domain authentication failure | Verify DNS and domain controller connectivity |
| PowerShell command failure | Review modules, syntax, privileges, and error messages |
| Incorrect inherited permissions | Review parent folder access control lists |
| Missing security events | Review audit policies and resource auditing settings |
| Unexpected access denial | Review effective access and applicable deny entries |

## Change Management

All access control changes will document:

- Change request identification number.
- Requested configuration change.
- Business justification.
- Security impact.
- Required approvals.
- Existing configuration.
- Implementation procedures.
- Rollback procedures.
- Validation results.
- Completion date.
- Administrative accountability.

## Security Controls

- Role-Based Access Control
- Principle of least privilege
- Separation of duties
- Group-based permission management
- Access provisioning
- Access deprovisioning
- Resource access enforcement
- Permission inheritance management
- Administrative privilege restrictions
- Security auditing
- Change management
- Effective access validation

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
- Active Directory administration
- AGDLP permission management
- Windows Server administration
- Windows PowerShell
- NTFS access control lists
- SMB file sharing
- Security group administration
- Access control troubleshooting
- Security auditing
- Risk assessment
- Change management
- Technical documentation
- Security control validation

## Documentation Standards

Each technical document will include, where applicable:

- Document title
- Purpose and scope
- Prerequisites
- Configuration requirements
- Step-by-step implementation procedures
- PowerShell commands
- Screenshot references
- Expected results
- Actual results
- Security considerations
- Troubleshooting procedures
- Validation results
- References

## Security and Privacy

All employee identities, business records, and organizational resources will be fictional.

Passwords, authentication credentials, product activation keys, private cryptographic keys, and sensitive personal information will not be published.

## Documentation Progress

| Category | Planned | Completed |
|---|---|---|
| Planning and environment documentation | 2 | 0 |
| Security group and AGDLP documentation | 3 | 0 |
| Resource and permission documentation | 3 | 0 |
| Security control documentation | 2 | 0 |
| Automation and validation documentation | 2 | 0 |
| Auditing and troubleshooting documentation | 2 | 0 |
| Change management and remediation documentation | 2 | 0 |
| Final reporting and lessons learned | 2 | 0 |
| Total | 18 | 0 |

## Project Status

Planned - Individual technical documents will be created, tested, and uploaded during the RBAC project implementation.

## Navigation

- [Return to Project 3](../README.md)
- [RBAC Architecture](../architecture/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Document the configuration. Validate the access. Demonstrate the security.**
