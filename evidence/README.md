# Role-Based Access Control Security Evidence

## Overview

This folder contains the planned security validation results, access control audit reports, permission inventories, security event logs, and remediation evidence for my Role-Based Access Control (RBAC) Identity and Access Management (IAM) project.

The evidence will demonstrate the effectiveness of implemented access controls within a simulated enterprise Active Directory environment.

## Evidence Objectives

- Validate Role-Based Access Control implementation.
- Verify AGDLP security group configurations.
- Demonstrate least privilege enforcement.
- Validate authorized resource access.
- Validate unauthorized access restrictions.
- Identify excessive access permissions.
- Document security control effectiveness.
- Review Windows security events.
- Document remediation activities.
- Maintain administrative accountability.
- Support security auditing.
- Demonstrate cybersecurity assessment skills.

## Planned Evidence Inventory

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | SecurityGroupInventory.csv | Active Directory security group inventory | Pending |
| 02 | GroupMembershipAudit.csv | Employee and nested group membership audit | Pending |
| 03 | AGDLPValidationResults.csv | AGDLP configuration validation | Pending |
| 04 | NTFSPermissionAudit.csv | NTFS permission inventory | Pending |
| 05 | SMBPermissionAudit.csv | SMB share permission inventory | Pending |
| 06 | ResourceAccessMatrix.csv | Approved and observed resource permissions | Pending |
| 07 | AccessValidationResults.csv | Authorized and unauthorized access test results | Pending |
| 08 | ExcessivePermissions.csv | Identified excessive access permissions | Pending |
| 09 | SeparationOfDutiesReview.csv | Conflicting role and responsibility review | Pending |
| 10 | EmployeeRoleChangeAudit.csv | Employee role change validation | Pending |
| 11 | SecurityEventLogs.csv | Sanitized Windows security event records | Pending |
| 12 | RemediationTracking.csv | Security findings and corrective actions | Pending |
| 13 | PowerShellExecutionLog.txt | Automation execution evidence | Pending |
| 14 | RBACSecurityAuditReport.md | Final RBAC security audit report | Pending |
| 15 | FinalSecurityAssessment.md | Final security control effectiveness assessment | Pending |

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

## Security Evidence Collection Workflow

```mermaid
flowchart TD
    A[Review Approved Access Requirements]
    A --> B[Collect Security Group Inventory]
    B --> C[Review AGDLP Group Nesting]
    C --> D[Collect NTFS Permissions]
    D --> E[Collect SMB Permissions]
    E --> F[Compare Approved and Observed Access]
    F --> G[Perform Resource Access Testing]
    G --> H[Review Security Event Logs]
    H --> I{Security Findings Identified}
    I -->|Yes| J[Document Findings]
    J --> K[Implement Approved Remediation]
    K --> L[Retest Security Controls]
    L --> G
    I -->|No| M[Generate Security Audit Report]
    M --> N[Complete Final Assessment]
```

## Security Validation Matrix

| Test ID | Security Validation Test | Expected Result | Status |
|---|---|---|---|
| RBAC-001 | Global security group configuration | Correct groups configured | Pending |
| RBAC-002 | Domain local group configuration | Correct groups configured | Pending |
| RBAC-003 | AGDLP group nesting | Approved nesting validated | Pending |
| RBAC-004 | Departmental folder configuration | Required folders available | Pending |
| RBAC-005 | SMB share configuration | Approved shares configured | Pending |
| RBAC-006 | NTFS permission configuration | Approved permissions assigned | Pending |
| RBAC-007 | Authorized read access | Access granted | Pending |
| RBAC-008 | Authorized modify access | Modification permitted | Pending |
| RBAC-009 | Unauthorized resource access | Access denied | Pending |
| RBAC-010 | Read-only modification attempt | Modification denied | Pending |
| RBAC-011 | Unauthorized cross-department access | Access denied | Pending |
| RBAC-012 | Approved management access | Authorized access validated | Pending |
| RBAC-013 | Permission inheritance | Inherited permissions reviewed | Pending |
| RBAC-014 | Employee role change | Access updated correctly | Pending |
| RBAC-015 | Excessive permission detection | Unapproved access identified | Pending |
| RBAC-016 | Employee access removal | Unnecessary access revoked | Pending |
| RBAC-017 | Security event logging | Configured events recorded | Pending |
| RBAC-018 | Security audit report generation | Sanitized report generated | Pending |

## Additional Security Assessment Tests

| Test ID | Assessment Test | Expected Result | Status |
|---|---|---|---|
| RBAC-019 | Direct user permission review | Unapproved direct assignments identified | Pending |
| RBAC-020 | Full Control permission review | Restricted to approved identities | Pending |
| RBAC-021 | Separation of duties review | Conflicting roles identified | Pending |
| RBAC-022 | Nested group membership review | Unapproved memberships identified | Pending |
| RBAC-023 | Remediation validation | Identified access issue corrected | Pending |
| RBAC-024 | Post-remediation access testing | Approved access remains functional | Pending |
| RBAC-025 | Administrative accountability review | Changes traceable to authorized identities | Pending |

## Planned Employee Access Validation

| Employee Account | Resource | Action | Expected Result |
|---|---|---|---|
| jcarter | IT | Modify | Allowed |
| smitchell | HR | Modify | Allowed |
| mbrooks | Finance | Modify | Allowed |
| jmorgan | Operations | Modify | Allowed |
| dwilson | Sales | Modify | Allowed |
| aparker | Management | Modify | Allowed |
| rdavis | HelpDesk | Modify | Allowed |
| rdavis | IT | Read | Allowed |
| rdavis | IT | Modify | Denied |
| smitchell | Finance | Read | Denied |
| mbrooks | HR | Read | Denied |
| dwilson | IT | Read | Denied |
| jcarter | Shared | Read | Allowed |
| jcarter | Shared | Modify | Denied |
| aparker | Shared | Modify | Allowed |
| aparker | HR | Read | Allowed |
| aparker | HR | Modify | Denied |

All employee accounts are fictional.

Management access requires simulated business justification and approval.

Actual access results will be recorded after testing with non-administrative employee accounts.

## Windows Security Event Evidence

| Event ID | Description |
|---|---|
| 4624 | Successful account logon |
| 4625 | Failed account logon |
| 4656 | Handle to an object requested |
| 4663 | Attempt to access an object |
| 4670 | Permissions on an object changed |
| 4727 | Security-enabled global group created |
| 4728 | Member added to a global security group |
| 4729 | Member removed from a global security group |
| 4730 | Security-enabled global group deleted |
| 4731 | Security-enabled local group created |
| 4732 | Member added to a local security group |
| 4733 | Member removed from a local security group |
| 4734 | Security-enabled local group deleted |
| 4735 | Security-enabled local group changed |
| 4737 | Security-enabled global group changed |
| 5140 | Network share object accessed |
| 5145 | Network share access check performed |

Security event availability depends on the applicable Windows audit policies and resource auditing configurations.

Object access auditing may require appropriate System Access Control Lists (SACLs).

An unauthorized file access attempt does not necessarily generate a failed logon event.

## Planned PowerShell Evidence Collection

### Export Security Group Inventory

```powershell
Get-ADGroup -Filter * |
    Select-Object Name, GroupScope, GroupCategory |
    Export-Csv -Path ".\SecurityGroupInventory.csv" `
        -NoTypeInformation
```

### Review Nested Group Membership

```powershell
Get-ADGroupMember `
    -Identity "DL-HR-Modify" `
    -Recursive
```

### Review NTFS Access Control Entries

```powershell
(Get-Acl -Path "C:\CorporateShares\HR").Access |
    Select-Object IdentityReference,
        FileSystemRights,
        AccessControlType,
        IsInherited
```

### Export SMB Share Permissions

```powershell
Get-SmbShareAccess -Name "HR" |
    Export-Csv -Path ".\SMBPermissionAudit.csv" `
        -NoTypeInformation
```

### Review Security Group Management Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 4728,4729,4732,4733
    StartTime = (Get-Date).AddDays(-7)
} -MaxEvents 100
```

### Review File Share Security Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 5140,5145
    StartTime = (Get-Date).AddDays(-7)
} -MaxEvents 100
```

These commands are illustrative examples. They will be executed on the appropriate authorized lab systems after the required configurations are completed.

Exported records will be reviewed and sanitized before publication.

## Security Finding Classification

| Severity | Description |
|---|---|
| Critical | Unauthorized privileged access with severe security impact |
| High | Unauthorized access to sensitive organizational resources |
| Medium | Excessive permissions or access control weaknesses |
| Low | Minor configuration or documentation deficiencies |
| Informational | Security improvement opportunities or observations |

Severity ratings will consider likelihood, impact, and the simulated business environment.

## Planned Security Finding Categories

- Excessive security group membership.
- Unauthorized direct user permissions.
- Unapproved Full Control permissions.
- Incorrect AGDLP group nesting.
- Excessive inherited permissions.
- Unauthorized cross-department access.
- Incorrect SMB share permissions.
- Incorrect NTFS permissions.
- Separation of duties conflicts.
- Unnecessary administrative privileges.
- Missing security audit configurations.
- Incomplete access removal following role changes.

These are planned assessment categories, not confirmed vulnerabilities.

## Security Findings Register

| Finding ID | Description | Severity | Remediation | Status |
|---|---|---|---|---|
| RBAC-F001 | Reserved for assessment findings | TBD | TBD | Pending |
| RBAC-F002 | Reserved for assessment findings | TBD | TBD | Pending |
| RBAC-F003 | Reserved for assessment findings | TBD | TBD | Pending |
| RBAC-F004 | Reserved for assessment findings | TBD | TBD | Pending |
| RBAC-F005 | Reserved for assessment findings | TBD | TBD | Pending |

Actual findings will be documented only after security testing.

## Remediation Workflow

```mermaid
flowchart TD
    A[Identify Security Finding]
    A --> B[Assess Security Impact]
    B --> C[Assign Severity]
    C --> D[Document Remediation Plan]
    D --> E[Obtain Simulated Approval]
    E --> F[Back Up Existing Configuration]
    F --> G[Implement Corrective Action]
    G --> H[Perform Security Retesting]
    H --> I{Finding Resolved}
    I -->|Yes| J[Document Closure]
    I -->|No| K[Review and Revise Remediation]
    K --> D
    J --> L[Update Security Audit Report]
```

## Evidence Documentation Standards

Each evidence record will include, where applicable:

- Evidence identification number.
- Associated validation test.
- Date and time of collection.
- System or resource tested.
- Employee test account.
- Expected result.
- Actual result.
- Pass or fail status.
- Associated security control.
- Screenshot reference.
- Related security finding.
- Remediation requirements.
- Retesting results.
- Administrative accountability.

## Security Audit Report Requirements

The final RBAC security audit report will include:

- Executive summary.
- Assessment objectives.
- Assessment scope.
- Lab environment.
- Security control requirements.
- Assessment methodology.
- Security group inventory.
- AGDLP validation results.
- NTFS permission assessment.
- SMB permission assessment.
- Effective access validation.
- Excessive permission findings.
- Separation of duties assessment.
- Security event analysis.
- Remediation recommendations.
- Post-remediation validation.
- Final security assessment.
- Lessons learned.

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
- Security event logging
- Security auditing
- Risk assessment
- Change management
- Security remediation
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
- NIST SP 800-53 AU-9: Protection of Audit Information
- NIST SP 800-53 CA-2: Control Assessments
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
- Active Directory security auditing
- AGDLP permission validation
- NTFS permission auditing
- SMB permission auditing
- PowerShell reporting
- Security event analysis
- Excessive permission detection
- Risk assessment
- Security control assessment
- Security remediation
- Change management
- Evidence collection
- Technical reporting

## Security and Privacy

All security evidence will be collected within an authorized and isolated virtual lab environment.

All employee identities, business records, and organizational resources will be fictional.

The following information will not be published:

- Passwords
- Authentication credentials
- Authentication tokens
- Private cryptographic keys
- Product activation keys
- Real employee information
- Sensitive personal information
- Confidential organizational records

Original evidence will be retained securely. Public GitHub copies will be reviewed and sanitized.

## Evidence Collection Progress

| Category | Planned | Completed |
|---|---|---|
| Security group and AGDLP evidence | 3 | 0 |
| Resource permission evidence | 3 | 0 |
| Access validation and findings | 4 | 0 |
| Security logging and remediation | 3 | 0 |
| Final security assessment reports | 2 | 0 |
| Total | 15 | 0 |

## Project Status

Planned - Security evidence will be collected, validated, sanitized, and uploaded during the hands-on RBAC implementation and assessment.

## Navigation

- [Return to Project 3](../README.md)
- [RBAC Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Screenshot Evidence](../screenshots/README.md)
- [PowerShell Automation Scripts](../scripts/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Trust the policy. Verify the permissions. Document the evidence.**
