# Project 1: Active Directory User Lifecycle & RBAC

**Status:** Verified on VMware Workstation Pro (`DC01` - Windows Server 2025)

## Overview
Implemented a structured Organisational Unit (OU) hierarchy and Role-Based Access Control (RBAC) using the **AGDLP** model, simulating standard 1st Line IT Support onboarding, department transfers, and offboarding workflows.

## What I Built
* **OU Hierarchy:** Created a root `Corp` OU containing `Users` (`IT`, `HR`, `Finance`, `Sales`), `Computers` (`Workstations`, `Laptops`), `Groups` (`Global_Groups`, `Domain_Local_Groups`), and `Disabled_Users`.
* **AGDLP Group Nesting:** Separated job roles (Global Groups) from resource permissions (Domain Local Groups) so permissions are never assigned directly to individual user accounts.
* **User Lifecycle:** Provisioned test accounts with standard attributes and ticket references, executed a cross-department move, and followed a documented offboarding checklist.

## Access Mapping (AGDLP)
| Department | Global Group (Role) | Nested Into (Domain Local Group) | Resulting Access |
| :--- | :--- | :--- | :--- |
| IT | `GG_IT_Staff` | `DL_CompanyData_All_RO` | Read-Only (`General`) |
| HR | `GG_HR_Staff` | `DL_HR_RW`, `DL_CompanyData_All_RO` | Modify (`HR`), Read-Only (`General`) |
| Finance | `GG_Finance_Staff` | `DL_Finance_RW`, `DL_CompanyData_All_RO` | Modify (`Finance`), Read-Only (`General`) |
| Sales | `GG_Sales_Staff` | `DL_CompanyData_All_RO` | Read-Only (`General`) |

## Offboarding Checklist Used
- [x] Disable AD user account
- [x] Reset password to a random complex string
- [x] Remove all group memberships except `Domain Users`
- [x] Log ticket reference and date in the account Description field
- [x] Move account to `Corp\Disabled_Users` OU

## Verification
* Confirmed OU structure and group nesting in Active Directory Users and Computers (`dsa.msc`).
* Verified offboarded account shows disabled state and holds no department permissions.

<!-- Uncomment once screenshots are uploaded to ./screenshots/
![OU Structure](./screenshots/01-ou-structure.png)
![Disabled Account](./screenshots/02-disabled-user.png)
-->
