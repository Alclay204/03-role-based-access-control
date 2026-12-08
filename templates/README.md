# Role-Based Access Control Templates

## Overview

This folder contains the planned reusable templates, access control matrices, role definitions, security assessment forms, and administrative documentation for my Role-Based Access Control (RBAC) Identity and Access Management (IAM) project.

These templates will support standardized access management, identity governance, security auditing, and administrative accountability within a simulated enterprise Active Directory environment.

## Template Objectives

- Standardize access management procedures.
- Document employee roles and responsibilities.
- Establish approved resource permissions.
- Support AGDLP security group management.
- Standardize access request and approval procedures.
- Enforce the principle of least privilege.
- Support separation of duties.
- Document security assessment results.
- Track excessive access permissions.
- Document security remediation.
- Improve administrative accountability.
- Support identity governance and compliance activities.

## Planned Template Inventory

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | EmployeeRoleDefinitions.csv | Employee roles and responsibilities | Pending |
| 02 | RBACPermissionMatrix.csv | Approved departmental resource permissions | Pending |
| 03 | GlobalSecurityGroupMapping.csv | Employee role and global group mappings | Pending |
| 04 | DomainLocalGroupMapping.csv | Resource-specific security group mappings | Pending |
| 05 | AGDLPGroupNestingMatrix.csv | Approved nested security group relationships | Pending |
| 06 | AccessRequestForm.md | Employee resource access request | Pending |
| 07 | AccessApprovalForm.md | Manager and IAM approval documentation | Pending |
| 08 | RoleChangeRequestForm.md | Employee role modification request | Pending |
| 09 | AccessRevocationForm.md | Employee access removal request | Pending |
| 10 | SeparationOfDutiesMatrix.csv | Role conflict and responsibility assessment | Pending |
| 11 | LeastPrivilegeChecklist.md | Least privilege configuration review | Pending |
| 12 | NTFSPermissionTemplate.csv | Approved NTFS permission assignments | Pending |
| 13 | SMBPermissionTemplate.csv | Approved SMB share permissions | Pending |
| 14 | AccessValidationChecklist.md | Security access validation procedures | Pending |
| 15 | SecurityFindingTemplate.md | Security finding documentation | Pending |
| 16 | RemediationTrackingTemplate.csv | Security remediation tracking | Pending |
| 17 | ChangeManagementForm.md | Access control configuration changes | Pending |
| 18 | RBACAuditReportTemplate.md | Standardized security audit reporting | Pending |

## Fictional Employee Role Definitions

| Employee ID | Employee Name | Username | Department | Job Role |
|---|---|---|---|---|
| EMP001 | James Carter | jcarter | IT | Systems Administrator |
| EMP002 | Sarah Mitchell | smitchell | HR | HR Specialist |
| EMP003 | Michael Brooks | mbrooks | Finance | Financial Analyst |
| EMP004 | Jessica Morgan | jmorgan | Operations | Operations Specialist |
| EMP005 | David Wilson | dwilson | Sales | Sales Representative |
| EMP006 | Ashley Parker | aparker | Management | Department Manager |
| EMP007 | Robert Davis | rdavis | Help Desk | IT Support Specialist |

All employee identities are fictional and intended for educational purposes.

Administrative privileges are not automatically granted based on job titles.

## Employee Role and Global Group Mapping

| Employee Account | Department | Global Security Group |
|---|---|---|
| jcarter | IT | SG-IT |
| smitchell | HR | SG-HR |
| mbrooks | Finance | SG-Finance |
| jmorgan | Operations | SG-Operations |
| dwilson | Sales | SG-Sales |
| aparker | Management | SG-Management |
| rdavis | Help Desk | SG-HelpDesk |

## Approved RBAC Permission Matrix

| Department | IT | HR | Finance | Operations | Sales | Management | HelpDesk | Shared |
|---|---|---|---|---|---|---|---|---|
| IT | Modify | None | None | None | None | None | None | Read |
| HR | None | Modify | None | None | None | None | None | Read |
| Finance | None | None | Modify | None | None | None | None | Read |
| Operations | None | None | None | Modify | None | None | None | Read |
| Sales | None | None | None | None | Modify | None | None | Read |
| Management | Read | Read | Read | Read | Read | Modify | Read | Modify |
| Help Desk | Read | None | None | None | None | None | Modify | Read |

This matrix represents the proposed lab access policy.

Management access requires simulated business justification and approval.

None indicates that access is not granted through the proposed role assignments. It does not represent an explicit deny permission.

## AGDLP Group Nesting Template

| Global Security Group | Domain Local Security Group |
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

## Resource Permission Template

| Resource | Local Folder Path | Network Share |
|---|---|---|
| IT | C:\CorporateShares\IT | \\DC01\IT |
| HR | C:\CorporateShares\HR | \\DC01\HR |
| Finance | C:\CorporateShares\Finance | \\DC01\Finance |
| Operations | C:\CorporateShares\Operations | \\DC01\Operations |
| Sales | C:\CorporateShares\Sales | \\DC01\Sales |
| Management | C:\CorporateShares\Management | \\DC01\Management |
| Help Desk | C:\CorporateShares\HelpDesk | \\DC01\HelpDesk |
| Shared | C:\CorporateShares\Shared | \\DC01\Shared |

## Permission Level Mapping

| Access Level | NTFS Permission | SMB Share Permission |
|---|---|---|
| Read | Read and Execute | Read |
| Modify | Modify | Change |
| Full Control | Full Control | Full Control |
| None | No approved access assignment | No approved access assignment |

Full Control will be restricted to authorized administrative identities and required system accounts.

Effective network access must account for both NTFS and SMB permissions, nested group memberships, and applicable inherited permissions.

## Access Request Form Template

| Field | Required Information |
|---|---|
| Request ID | AR-YYYY-001 |
| Request Date | TBD |
| Employee ID | TBD |
| Employee Name | TBD |
| Department | TBD |
| Job Role | TBD |
| Requested Resource | TBD |
| Requested Permission | Read or Modify |
| Business Justification | TBD |
| Access Start Date | TBD |
| Access Expiration Date | TBD or Not Applicable |
| Department Manager | TBD |
| Resource Owner | TBD |
| IAM Administrator | TBD |
| Approval Status | Pending |
| Implementation Date | TBD |
| Validation Result | Pending |

## Access Approval Workflow

```mermaid
flowchart TD
    A[Employee Submits Access Request]
    A --> B[Department Manager Review]
    B --> C{Business Justification Approved}
    C -->|No| D[Reject and Document Request]
    C -->|Yes| E[Resource Owner Review]
    E --> F[IAM Security Review]
    F --> G{Access Policy Requirements Met}
    G -->|No| H[Reject or Revise Request]
    G -->|Yes| I[Assign Approved Security Group]
    I --> J[Validate Effective Access]
    J --> K[Document Implementation]
    K --> L[Schedule Access Review]
```

## Separation of Duties Matrix

| Activity | HR | Manager | Resource Owner | IAM Admin | System Admin | Security Analyst | Auditor |
|---|---|---|---|---|---|---|---|
| Initiate employee request | Yes | Yes | No | No | No | No | No |
| Approve business access | No | Yes | Yes | No | No | No | No |
| Assign security groups | No | No | No | Yes | No | No | No |
| Configure resource permissions | No | No | No | No | Yes | No | No |
| Review security permissions | No | No | Yes | No | No | Yes | Yes |
| Review security events | No | No | No | No | No | Yes | Yes |
| Implement approved remediation | No | No | No | Yes | Yes | No | No |
| Independently validate controls | No | No | No | No | No | Yes | Yes |

All organizational roles and approval processes are simulated.

## Least Privilege Assessment Checklist

- [ ] Employee roles are documented.
- [ ] Resource access requirements are approved.
- [ ] Global security group memberships are appropriate.
- [ ] Domain local security groups are configured correctly.
- [ ] AGDLP group nesting is validated.
- [ ] Direct user permission assignments are reviewed.
- [ ] Unnecessary administrative privileges are removed.
- [ ] Full Control permissions are restricted.
- [ ] NTFS permissions follow approved requirements.
- [ ] SMB share permissions follow approved requirements.
- [ ] Permission inheritance is reviewed.
- [ ] Cross-department access is restricted.
- [ ] Separation of duties conflicts are reviewed.
- [ ] Temporary access expiration dates are documented.
- [ ] Employee role changes are validated.
- [ ] Unnecessary access is revoked.
- [ ] Security event logging is configured.
- [ ] Effective access testing is completed.
- [ ] Security findings are documented.
- [ ] Remediation activities are validated.

## Access Validation Template

| Field | Required Information |
|---|---|
| Test ID | RBAC-XXX |
| Test Date | TBD |
| Test Account | TBD |
| Department | TBD |
| Resource | TBD |
| Requested Action | TBD |
| Expected Result | Allowed or Denied |
| Actual Result | TBD |
| Test Status | Pending |
| Screenshot Reference | TBD |
| Security Event Reference | TBD |
| Related Security Control | TBD |
| Remediation Required | TBD |
| Retest Result | Pending |

## Security Finding Template

| Field | Required Information |
|---|---|
| Finding ID | RBAC-FXXX |
| Finding Title | TBD |
| Discovery Date | TBD |
| Affected Resource | TBD |
| Affected Identity | TBD |
| Finding Description | TBD |
| Security Impact | TBD |
| Likelihood | TBD |
| Severity | TBD |
| Supporting Evidence | TBD |
| Root Cause | TBD |
| Recommended Remediation | TBD |
| Assigned Owner | TBD |
| Target Completion Date | TBD |
| Remediation Status | Pending |
| Retest Result | Pending |

## Change Management Template

| Field | Required Information |
|---|---|
| Change ID | CHG-YYYY-001 |
| Request Date | TBD |
| Requested By | TBD |
| Change Description | TBD |
| Business Justification | TBD |
| Affected Resources | TBD |
| Security Impact | TBD |
| Risk Assessment | TBD |
| Required Approvals | TBD |
| Existing Configuration | TBD |
| Implementation Plan | TBD |
| Rollback Plan | TBD |
| Validation Procedures | TBD |
| Implementation Date | TBD |
| Actual Results | TBD |
| Change Status | Pending |

## Planned Security Audit Report Structure

1. Executive Summary
2. Assessment Objectives
3. Assessment Scope
4. Lab Environment
5. RBAC Security Requirements
6. Assessment Methodology
7. Employee Role Assessment
8. Security Group Inventory
9. AGDLP Group Nesting Assessment
10. NTFS Permission Assessment
11. SMB Permission Assessment
12. Least Privilege Assessment
13. Separation of Duties Assessment
14. Effective Access Validation
15. Security Event Analysis
16. Security Findings
17. Remediation Recommendations
18. Post-Remediation Validation
19. Final Security Assessment
20. Lessons Learned

## Security Controls

- Role-Based Access Control
- Identity Governance and Administration
- Principle of least privilege
- Separation of duties
- Group-based permission management
- Access request management
- Access approval management
- Access provisioning
- Access deprovisioning
- Resource access enforcement
- Security auditing
- Risk assessment
- Change management
- Security remediation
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
- Access policy development
- Employee role management
- Security group administration
- AGDLP permission management
- Access request management
- Access approval workflows
- Least privilege assessment
- Separation of duties
- Security auditing
- Risk assessment
- Change management
- Security remediation
- Technical documentation
- Governance, Risk, and Compliance

## Security and Privacy

All templates will use fictional employee identities, simulated business records, and authorized lab resources.

Passwords, authentication credentials, private cryptographic keys, authentication tokens, and sensitive personal information will not be published.

## Template Development Progress

| Category | Planned | Completed |
|---|---|---|
| Employee roles and security group mappings | 5 | 0 |
| Access request and approval management | 4 | 0 |
| Security policy and permission templates | 4 | 0 |
| Security validation and remediation | 3 | 0 |
| Change management and audit reporting | 2 | 0 |
| Total | 18 | 0 |

## Project Status

Planned - Individual reusable template files will be developed and uploaded during the hands-on RBAC implementation.

## Navigation

- [Return to Project 3](../README.md)
- [RBAC Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Screenshot Evidence](../screenshots/README.md)
- [PowerShell Automation Scripts](../scripts/README.md)
- [Security Evidence](../evidence/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Standardize the process. Govern the identities. Protect the resources.**
