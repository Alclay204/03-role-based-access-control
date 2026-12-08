# Role-Based Access Control Architecture

## Overview

This folder contains the architectural design, security group structure, resource permission models, and access control workflows for my Role-Based Access Control (RBAC) Identity and Access Management (IAM) project.

The architecture follows the Accounts, Global Groups, Domain Local Groups, and Permissions (AGDLP) model within a simulated enterprise Active Directory environment.

## Architecture Objectives

- Implement centralized access management.
- Assign permissions based on employee roles.
- Implement AGDLP security group nesting.
- Enforce the principle of least privilege.
- Implement separation of duties.
- Protect departmental resources.
- Prevent unauthorized resource access.
- Simplify access administration.
- Support security auditing and validation.

## Lab Infrastructure

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Domain Controller | DC01 |
| Client Workstation | CL01 |
| Domain | corp.example.test |
| Subnet | 192.168.75.0/24 |
| Server IP | 192.168.75.10 |
| Client IP | 192.168.75.20 |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| File System | NTFS |
| File Sharing Protocol | SMB |
| Automation | PowerShell |

## Enterprise RBAC Architecture

```mermaid
flowchart TD
    A[Employee Identities] --> B[Active Directory]
    B --> C[Global Security Groups]
    C --> D[Domain Local Security Groups]
    D --> E[Resource Permissions]
    E --> F[NTFS Permissions]
    E --> G[SMB Share Permissions]
    F --> H[Departmental Resources]
    G --> H
    H --> I[Effective Access Validation]
    I --> J[Security Auditing]
    J --> K[Access Control Reporting]
```

## AGDLP Permission Model

| Component | Description |
|---|---|
| Accounts | Individual Active Directory employee identities |
| Global Groups | Employee roles and departmental memberships |
| Domain Local Groups | Resource-specific permission groups |
| Permissions | NTFS and SMB access permissions |

## AGDLP Implementation Example

```mermaid
flowchart TD
    A[Sarah Mitchell - HR Employee]
    A --> B[SG-HR]
    B --> C[DL-HR-Modify]
    C --> D[HR Folder Modify Permission]
    D --> E[Authorized HR Resource Access]
```

The employee receives access through approved security group membership rather than directly assigned individual permissions.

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

| Group Name | Assigned Permission |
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

## Planned Group Nesting

| Global Group | Domain Local Group |
|---|---|
| SG-IT | DL-IT-Modify |
| SG-HR | DL-HR-Modify |
| SG-Finance | DL-Finance-Modify |
| SG-Operations | DL-Operations-Modify |
| SG-Sales | DL-Sales-Modify |
| SG-Management | DL-Management-Modify |
| SG-HelpDesk | DL-HelpDesk-Modify |
| SG-HelpDesk | DL-IT-Read |
| SG-Management | DL-IT-Read |
| SG-Management | DL-HR-Read |
| SG-Management | DL-Finance-Read |
| SG-Management | DL-Operations-Read |
| SG-Management | DL-Sales-Read |
| SG-Management | DL-HelpDesk-Read |
| SG-Management | DL-Shared-Modify |
| SG-IT | DL-Shared-Read |
| SG-HR | DL-Shared-Read |
| SG-Finance | DL-Shared-Read |
| SG-Operations | DL-Shared-Read |
| SG-Sales | DL-Shared-Read |
| SG-HelpDesk | DL-Shared-Read |

Management access will require simulated business justification and approval before implementation.

## Planned Resource Folder Structure

```text
C:\CorporateShares\
    IT\
    HR\
    Finance\
    Operations\
    Sales\
    Management\
    HelpDesk\
    Shared\
```

File services will be hosted within the isolated lab for educational purposes. Production environments should generally separate file services from domain controllers.

## Proposed Resource Permission Matrix

| Department | IT | HR | Finance | Operations | Sales | Management | HelpDesk | Shared |
|---|---|---|---|---|---|---|---|---|
| IT | Modify | None | None | None | None | None | None | Read |
| HR | None | Modify | None | None | None | None | None | Read |
| Finance | None | None | Modify | None | None | None | None | Read |
| Operations | None | None | None | Modify | None | None | None | Read |
| Sales | None | None | None | None | Modify | None | None | Read |
| Management | Read | Read | Read | Read | Read | Modify | Read | Modify |
| Help Desk | Read | None | None | None | None | None | Modify | Read |

None indicates that access is not granted through the proposed role assignments. Effective access must be validated against all applicable permissions.

## Permission Levels

| Permission | Description |
|---|---|
| Read | View files and folder contents |
| Modify | Read, create, edit, and delete files as permitted |
| Full Control | Modify permissions and perform administrative actions |
| None | No access granted through the assigned role |

Full Control will be restricted to authorized administrative identities and required system accounts.

## Access Request Workflow

```mermaid
flowchart TD
    A[Employee Access Request] --> B[Manager Review]
    B --> C{Approved}
    C -->|No| D[Reject and Document Request]
    C -->|Yes| E[IAM Administrator Review]
    E --> F[Identify Approved Employee Role]
    F --> G[Assign Global Security Group]
    G --> H[Validate Domain Local Group Nesting]
    H --> I[Validate Resource Permissions]
    I --> J{Access Correct}
    J -->|Yes| K[Document and Audit]
    J -->|No| L[Remediate Permissions]
    L --> I
```

## Resource Access Validation Workflow

```mermaid
flowchart TD
    A[Employee Authentication] --> B[Request Shared Resource]
    B --> C[Evaluate Security Group Membership]
    C --> D[Evaluate SMB Share Permissions]
    D --> E[Evaluate NTFS Permissions]
    E --> F{Effective Access Authorized}
    F -->|Yes| G[Grant Permitted Access]
    F -->|No| H[Deny Requested Access]
    G --> I[Audit According to Policy]
    H --> I
```

## Separation of Duties

| Role | Responsibility |
|---|---|
| Human Resources | Initiate employee identity requests |
| Department Manager | Approve business access requirements |
| IAM Administrator | Implement approved access assignments |
| System Administrator | Configure and maintain shared resources |
| Security Analyst | Review permissions and security events |
| Auditor | Independently review access control evidence |
| Employee | Access authorized organizational resources |

All roles are simulated for educational purposes.

## Security Design Principles

- Principle of least privilege
- Role-based access control
- Separation of duties
- Group-based permission management
- Manager-approved access provisioning
- Secure access deprovisioning
- Restricted administrative privileges
- Permission inheritance management
- Effective access validation
- Security event logging
- Change management
- Zero Trust principles

## Security Architecture Validation

| Validation Test | Expected Result | Status |
|---|---|---|
| Global group configuration | Correct employee roles configured | Pending |
| Domain local group configuration | Correct resource groups configured | Pending |
| Group nesting | AGDLP structure validated | Pending |
| Authorized read access | Read access successful | Pending |
| Authorized modify access | Modify access successful | Pending |
| Unauthorized resource access | Access denied | Pending |
| Read-only modification attempt | Modification denied | Pending |
| Cross-department access | Unauthorized access denied | Pending |
| Permission inheritance | Inherited permissions reviewed | Pending |
| Excessive permission review | Unapproved access identified | Pending |
| Separation of duties | Conflicting responsibilities reviewed | Pending |
| Security auditing | Configured events recorded | Pending |

## Planned Architecture Deliverables

- [ ] Enterprise RBAC architecture diagram
- [ ] AGDLP permission model diagram
- [ ] Global security group design
- [ ] Domain local security group design
- [ ] Security group nesting matrix
- [ ] Departmental resource folder structure
- [ ] Resource permission matrix
- [ ] Access request workflow
- [ ] Resource access validation workflow
- [ ] Separation of duties matrix
- [ ] Security control architecture
- [ ] Architecture validation results

## Security Framework Alignment

This educational project explores security practices associated with:

- NIST Cybersecurity Framework 2.0
- NIST SP 800-53 AC-2: Account Management
- NIST SP 800-53 AC-3: Access Enforcement
- NIST SP 800-53 AC-5: Separation of Duties
- NIST SP 800-53 AC-6: Least Privilege
- CIS Control 5: Account Management
- CIS Control 6: Access Control Management
- CIS Control 8: Audit Log Management
- Zero Trust security principles

This project does not represent formal compliance certification.

## Security and Privacy

All employee identities, departmental resources, and business records will be fictional.

Passwords, authentication credentials, private cryptographic keys, and sensitive personal information will not be published.

## Project Status

Planned - Architecture design documented. Implementation and validation are pending completion of Projects 01 and 02.

## Navigation

- [Return to Project 3](../README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Access by role. Security by design. Accountability through validation.**
