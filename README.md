# 🛡️ Project 03: Role-Based Access Control (RBAC)

![Status](https://img.shields.io/badge/Status-Planned-lightgrey)
![Platform](https://img.shields.io/badge/Platform-Windows%20Server-blue)
![Category](https://img.shields.io/badge/Category-IAM-green)
![Automation](https://img.shields.io/badge/Automation-PowerShell-purple)
![Security](https://img.shields.io/badge/Security-Least%20Privilege-red)

## 📌 Project Overview

This project focuses on implementing Role-Based Access Control (RBAC) within a simulated enterprise Active Directory environment.

The project demonstrates how organizations can assign access permissions based on employee job responsibilities, enforce the principle of least privilege, implement separation of duties, and prevent unauthorized access to sensitive organizational resources.

The primary access control architecture will follow the Accounts, Global Groups, Domain Local Groups, and Permissions (AGDLP) model.

## 🎯 Project Objectives

- Implement Role-Based Access Control.
- Configure Active Directory security groups.
- Implement the AGDLP permission model.
- Configure departmental shared folders.
- Configure NTFS file and folder permissions.
- Configure SMB share permissions.
- Enforce the principle of least privilege.
- Implement separation of duties.
- Automate access assignments using PowerShell.
- Identify excessive access permissions.
- Validate authorized and unauthorized access.
- Generate access control audit reports.
- Document security findings and recommendations.

## 🛠️ Technologies and Tools

- VMware Workstation Pro
- Windows Server 2022
- Windows 11 Pro
- Active Directory Domain Services
- Active Directory Users and Computers
- Windows PowerShell 5.1
- Active Directory PowerShell Module
- NTFS Permissions
- SMB File Sharing
- Group Policy Management
- Windows Event Viewer
- Visual Studio Code
- Microsoft Excel
- GitHub

## 🖥️ Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Domain Controller | DC01 |
| Client Workstation | CL01 |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Domain | corp.example.test |
| Network | 192.168.75.0/24 |
| Server IP | 192.168.75.10 |
| Client IP | 192.168.75.20 |

This project will reuse the Active Directory environment developed in Project 01 and the simulated employee identities developed in Project 02.

File services will be hosted within the isolated lab for educational purposes. A production environment should generally separate file services from domain controllers.

## 🏗️ AGDLP Architecture

AGDLP is an Active Directory permission management model that simplifies resource access administration.

- A - Accounts
- G - Global Groups
- DL - Domain Local Groups
- P - Permissions

```mermaid
flowchart TD
    A[Employee Accounts] --> B[Global Security Groups]
    B --> C[Domain Local Security Groups]
    C --> D[Resource Permissions]
    D --> E[NTFS Permissions]
    D --> F[SMB Share Permissions]
    E --> G[Effective Access Validation]
    F --> G
    G --> H[Security Auditing]
```

## 👥 Simulated Corporate Departments

| Department | Global Security Group |
|---|---|
| Information Technology | SG-IT |
| Human Resources | SG-HR |
| Finance | SG-Finance |
| Operations | SG-Operations |
| Sales | SG-Sales |
| Management | SG-Management |
| Help Desk | SG-HelpDesk |

## 📂 Planned Shared Resources

| Resource | Purpose |
|---|---|
| IT | Information Technology documentation |
| HR | Simulated employee records |
| Finance | Simulated financial records |
| Operations | Operational documentation |
| Sales | Sales-related documentation |
| Management | Management documentation |
| HelpDesk | Technical support documentation |
| Shared | General corporate resources |

## 🔐 Proposed Resource Permission Matrix

| Department | IT | HR | Finance | Operations | Sales | Management | HelpDesk | Shared |
|---|---|---|---|---|---|---|---|---|
| IT | Modify | None | None | None | None | None | None | Read |
| HR | None | Modify | None | None | None | None | None | Read |
| Finance | None | None | Modify | None | None | None | None | Read |
| Operations | None | None | None | Modify | None | None | None | Read |
| Sales | None | None | None | None | Modify | None | None | Read |
| Management | Read | Read | Read | Read | Read | Modify | Read | Modify |
| Help Desk | Read | None | None | None | None | None | Modify | Read |

### Permission Definitions

- Read: View files and folder contents.
- Modify: Read, create, edit, and delete files as permitted.
- Full Control: Modify permissions and perform administrative actions.
- None: No access granted through the proposed role assignments.

Management access will require simulated business justification and approval.

Effective access will be validated using both NTFS and SMB share permissions, including inherited permissions and nested group memberships.

## 🗂️ Planned Domain Local Security Groups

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

## 🔄 Access Provisioning Workflow

```mermaid
flowchart TD
    A[Employee Access Request] --> B[Manager Approval]
    B --> C[IAM Administrator Review]
    C --> D[Identify Employee Role]
    D --> E[Assign Global Security Group]
    E --> F[Map Domain Local Security Group]
    F --> G[Apply Resource Permissions]
    G --> H[Validate Effective Access]
    H --> I{Access Correct}
    I -->|Yes| J[Document and Audit]
    I -->|No| K[Review and Remediate]
    K --> H
```

## 🟢 Phase 1: RBAC Architecture

- Review employee job responsibilities.
- Identify organizational resources.
- Define departmental access requirements.
- Create role definitions.
- Design security group architecture.
- Develop resource permission matrices.
- Document separation of duties requirements.

## 🔵 Phase 2: Security Group Configuration

- Create global security groups.
- Create domain local security groups.
- Assign employee accounts to approved global groups.
- Configure nested group memberships.
- Implement the AGDLP permission model.
- Validate security group configurations.

## 🟡 Phase 3: Resource Access Configuration

- Create departmental folders.
- Configure SMB shared resources.
- Configure NTFS permissions.
- Assign permissions to domain local groups.
- Review permission inheritance.
- Enforce least privilege.
- Validate effective resource permissions.

## 🔴 Phase 4: Security Testing and Auditing

- Test authorized resource access.
- Test unauthorized resource access.
- Validate read-only permissions.
- Validate modify permissions.
- Identify excessive access.
- Review nested group memberships.
- Review privileged permissions.
- Generate security audit reports.
- Document findings and remediation recommendations.

## 📂 Repository Structure

| Folder | Purpose |
|---|---|
| architecture | RBAC architecture and AGDLP diagrams |
| documentation | Technical implementation procedures |
| evidence | Security validation and audit reports |
| screenshots | Visual implementation evidence |
| scripts | PowerShell access control automation |
| templates | Permission matrices and role definitions |

## 💻 Planned PowerShell Scripts

| Script | Purpose | Status |
|---|---|---|
| 01-New-RBACGroups.ps1 | Create RBAC security groups | Pending |
| 02-New-DepartmentFolders.ps1 | Create departmental folders | Pending |
| 03-New-SMBShares.ps1 | Configure SMB shared resources | Pending |
| 04-Set-NTFSPermissions.ps1 | Configure NTFS permissions | Pending |
| 05-Set-SharePermissions.ps1 | Configure SMB share permissions | Pending |
| 06-Set-GroupNesting.ps1 | Configure AGDLP group nesting | Pending |
| 07-Assign-EmployeeRoles.ps1 | Assign approved employee roles | Pending |
| 08-Remove-EmployeeAccess.ps1 | Remove unnecessary permissions | Pending |
| 09-Get-GroupMembershipAudit.ps1 | Audit security group memberships | Pending |
| 10-Get-NTFSPermissionAudit.ps1 | Audit NTFS permissions | Pending |
| 11-Validate-RBACAccess.ps1 | Support resource access validation | Pending |
| 12-Find-ExcessivePermissions.ps1 | Identify excessive access assignments | Pending |
| 13-Export-AccessMatrix.ps1 | Export resource permission matrix | Pending |
| 14-Generate-RBACReport.ps1 | Generate final RBAC audit report | Pending |

## 🔒 Security Controls

- Role-Based Access Control
- Principle of least privilege
- Separation of duties
- Group-based permission management
- Access provisioning
- Access deprovisioning
- Resource access enforcement
- Permission inheritance management
- Privileged access restrictions
- Security auditing
- Access validation
- Change management
- Manager-approved access requests

## 📋 Security Testing Plan

| Test | Expected Result | Status |
|---|---|---|
| Global group creation | Correct groups created | Pending |
| Domain local group creation | Correct groups created | Pending |
| Group nesting | AGDLP structure validated | Pending |
| Department folder creation | Required folders created | Pending |
| SMB share configuration | Approved resources available | Pending |
| NTFS permission configuration | Approved permissions assigned | Pending |
| Authorized read access | Read access successful | Pending |
| Authorized modify access | Modify access successful | Pending |
| Unauthorized resource access | Access denied | Pending |
| Read-only modification attempt | Modification denied | Pending |
| Cross-department access | Unauthorized access denied | Pending |
| Management access | Approved access validated | Pending |
| Permission inheritance | Inherited permissions reviewed | Pending |
| Employee role change | Access updated correctly | Pending |
| Excessive permission detection | Excessive access identified | Pending |
| Access removal | Unnecessary permissions removed | Pending |
| Security event logging | Configured security events recorded | Pending |
| Audit report generation | Sanitized report generated | Pending |

## 📸 Planned Deliverables

- [ ] RBAC architecture diagram
- [ ] AGDLP workflow diagram
- [ ] Departmental role definitions
- [ ] Security group architecture
- [ ] Resource permission matrix
- [ ] Departmental shared folders
- [ ] NTFS permission configuration
- [ ] SMB share permission configuration
- [ ] PowerShell automation scripts
- [ ] Technical implementation documentation
- [ ] Screenshot evidence
- [ ] Authorized access testing
- [ ] Unauthorized access testing
- [ ] Security validation results
- [ ] Access control audit report
- [ ] Security findings and recommendations
- [ ] Final project assessment
- [ ] Lessons learned

## 📚 Security Framework Alignment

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

## 🧠 Skills Being Developed

- Identity and Access Management
- Identity Governance and Administration
- Role-Based Access Control
- Active Directory administration
- AGDLP permission management
- Security group administration
- NTFS permissions
- SMB share permissions
- PowerShell scripting
- Access provisioning and deprovisioning
- Principle of least privilege
- Separation of duties
- Security auditing
- Risk assessment
- Security control validation
- Technical troubleshooting
- Technical documentation

## 🔐 Security and Privacy

This project will be conducted within an authorized and isolated virtual lab environment.

All employee identities, organizational resources, and business records will be fictional.

No real employee information, passwords, authentication credentials, product activation keys, private cryptographic keys, or sensitive personal information will be published.

## 📊 Project Status

**Planned - Pending completion of the foundational Active Directory and employee identity lifecycle environments.**

| Milestone | Status |
|---|---|
| Repository setup | In Progress |
| Lab environment | Pending |
| RBAC architecture design | Pending |
| Security group configuration | Pending |
| AGDLP implementation | Pending |
| Shared resource configuration | Pending |
| NTFS permission configuration | Pending |
| PowerShell automation | Pending |
| Security validation | Pending |
| Access control auditing | Pending |
| Final documentation | Pending |

## 👨‍💻 Project Author

**Almetric Clay**

- Retired U.S. Army Sergeant First Class (SFC)
- ECPI University
- BS in Information and Cybersecurity Operations
- GPA: 4.00
- Expected Graduation: August 2027
- Career Focus: IAM, Cybersecurity, and Systems Administration

## 🔗 Related Projects

- [Main IAM Cybersecurity Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)

---

**The right people, with the right access, to the right resources, for the right reasons.**
