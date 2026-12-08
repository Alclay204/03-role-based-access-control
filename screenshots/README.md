# Role-Based Access Control Screenshot Evidence

## Overview

This folder contains the planned visual evidence for my Role-Based Access Control (RBAC) Identity and Access Management (IAM) project.

Screenshots will document the implementation, configuration, testing, troubleshooting, and validation of enterprise access controls within a simulated Active Directory environment.

## Screenshot Objectives

- Demonstrate hands-on Active Directory administration.
- Document security group configurations.
- Demonstrate AGDLP implementation.
- Document departmental resource configurations.
- Demonstrate NTFS and SMB permissions.
- Validate authorized resource access.
- Validate unauthorized access restrictions.
- Demonstrate least privilege enforcement.
- Document PowerShell automation.
- Provide security auditing evidence.
- Demonstrate technical troubleshooting skills.

## Planned Screenshot Inventory

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | 01-VMware-Lab-Environment.png | Virtual machine environment | Pending |
| 02 | 02-Active-Directory-Domain.png | Active Directory domain configuration | Pending |
| 03 | 03-Organizational-Units.png | Corporate organizational unit structure | Pending |
| 04 | 04-Employee-Accounts.png | Simulated employee accounts | Pending |
| 05 | 05-Global-Security-Groups.png | Departmental global security groups | Pending |
| 06 | 06-Domain-Local-Groups.png | Resource-specific security groups | Pending |
| 07 | 07-AGDLP-Group-Nesting.png | Nested security group configuration | Pending |
| 08 | 08-Employee-Group-Membership.png | Employee role assignments | Pending |
| 09 | 09-Departmental-Folders.png | Corporate resource folder structure | Pending |
| 10 | 10-SMB-Shared-Folders.png | Configured SMB shares | Pending |
| 11 | 11-NTFS-Permissions.png | Departmental NTFS permissions | Pending |
| 12 | 12-SMB-Share-Permissions.png | Shared resource permissions | Pending |
| 13 | 13-Permission-Inheritance.png | NTFS permission inheritance | Pending |
| 14 | 14-Effective-Access.png | Effective access configuration review | Pending |
| 15 | 15-Authorized-Read-Access.png | Successful read-only access | Pending |
| 16 | 16-Authorized-Modify-Access.png | Successful file modification | Pending |
| 17 | 17-Unauthorized-Access-Denied.png | Unauthorized resource access denied | Pending |
| 18 | 18-Read-Only-Modification-Denied.png | Read-only modification restriction | Pending |
| 19 | 19-Cross-Department-Access-Denied.png | Unauthorized cross-department access | Pending |
| 20 | 20-Management-Access.png | Approved management resource access | Pending |
| 21 | 21-Employee-Role-Change.png | Updated employee role assignments | Pending |
| 22 | 22-PowerShell-Automation.png | PowerShell access control automation | Pending |
| 23 | 23-Excessive-Permissions-Detection.png | Identification of unapproved access | Pending |
| 24 | 24-Permission-Remediation.png | Corrective access control changes | Pending |
| 25 | 25-Security-Event-Logs.png | Windows security auditing evidence | Pending |
| 26 | 26-Access-Control-Audit-Report.png | Final access control audit results | Pending |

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
| Automation | PowerShell |

## Screenshot Capture Phases

### Phase 1: Lab Environment

- [ ] VMware virtual machine configuration
- [ ] Active Directory domain configuration
- [ ] Organizational unit structure
- [ ] Simulated employee accounts

### Phase 2: Security Group Configuration

- [ ] Global security groups
- [ ] Domain local security groups
- [ ] AGDLP security group nesting
- [ ] Employee security group membership

### Phase 3: Resource and Permission Configuration

- [ ] Departmental folder structure
- [ ] SMB shared folders
- [ ] NTFS permissions
- [ ] SMB share permissions
- [ ] Permission inheritance
- [ ] Effective access review

### Phase 4: Access Control Validation

- [ ] Authorized read access
- [ ] Authorized modify access
- [ ] Unauthorized access denied
- [ ] Read-only modification denied
- [ ] Unauthorized cross-department access denied
- [ ] Approved management access
- [ ] Employee role change validation

### Phase 5: Automation and Security Auditing

- [ ] PowerShell automation execution
- [ ] Excessive permission detection
- [ ] Permission remediation
- [ ] Windows security event logs
- [ ] Final access control audit report

## Planned Access Validation Scenarios

| Test Account | Resource | Requested Action | Expected Result |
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

All test accounts are fictional. Management access requires simulated business justification and approval.

All expected results remain pending actual testing.

## AGDLP Screenshot Example

The following workflow will be demonstrated using screenshot evidence.

```mermaid
flowchart TD
    A[Sarah Mitchell - HR Employee]
    A --> B[SG-HR]
    B --> C[DL-HR-Modify]
    C --> D[HR Folder Permissions]
    D --> E[Authorized HR Access]
    D --> F[Validate Access Restrictions]
    F --> G[Security Audit Evidence]
```

## Security Event Logging

The following Windows security events will be reviewed where the applicable audit policies are enabled.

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
| 4731 | Security-enabled local group created |
| 4732 | Member added to a local security group |
| 4733 | Member removed from a local security group |
| 4735 | Security-enabled local group changed |
| 4737 | Security-enabled global group changed |
| 5140 | Network share object accessed |
| 5145 | Network share access check performed |

Object access auditing may require appropriate audit policies and System Access Control List (SACL) configurations.

An unauthorized file access attempt does not necessarily generate a failed logon event. Relevant object access and file share events will be reviewed instead.

## Screenshot Documentation Standards

Each screenshot will include, where applicable:

- Screenshot identification number.
- Descriptive filename.
- Relevant system configuration.
- Configuration or validation objective.
- Expected result.
- Actual result.
- Associated security control.
- Related technical documentation.
- Related validation test identification number.
- Date of implementation.

## Screenshot Quality Requirements

- Capture clear and readable screenshots.
- Use consistent PNG file formatting.
- Display relevant configuration details.
- Include meaningful validation results.
- Avoid unnecessary desktop clutter.
- Remove unrelated personal information.
- Redact sensitive information before uploading.
- Preserve original evidence securely.
- Use consistent screenshot naming conventions.
- Reference screenshots in technical documentation.

## Security Controls Demonstrated

- Role-Based Access Control
- Principle of least privilege
- Separation of duties
- Group-based permission management
- Access provisioning
- Access deprovisioning
- Resource access enforcement
- NTFS permission management
- SMB share permission management
- Permission inheritance management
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
- CIS Control 5: Account Management
- CIS Control 6: Access Control Management
- CIS Control 8: Audit Log Management
- Zero Trust security principles

This project does not represent formal compliance certification.

## Security and Privacy

All screenshots will be captured within an authorized and isolated virtual lab environment.

All employee identities and organizational records are fictional.

The following information will not be published:

- Passwords
- Authentication credentials
- Product activation keys
- Private cryptographic keys
- Real employee information
- Personal contact information
- Confidential organizational information
- Sensitive authentication tokens

## Screenshot Progress

| Category | Planned | Completed |
|---|---|---|
| Lab environment | 4 | 0 |
| Security group configuration | 4 | 0 |
| Resource and permission configuration | 6 | 0 |
| Access control validation | 7 | 0 |
| Automation and security auditing | 5 | 0 |
| Total | 26 | 0 |

## Project Status

Planned - Screenshots will be captured and uploaded during the hands-on RBAC project implementation and security validation process.

## Navigation

- [Return to Project 3](../README.md)
- [RBAC Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Configure the access. Capture the evidence. Validate the security.**
