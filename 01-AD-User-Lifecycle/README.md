# Project 1: Active Directory User Lifecycle & RBAC

## Objective
Design a clean Organisational Unit (OU) structure, implement Role-Based Access Control (RBAC) using the **AGDLP** model, and document standard onboarding, transfer, and offboarding procedures used on a corporate service desk.

## OU Structure
Created under `lab.local`:
* `Corp`
  * `Users` (`IT`, `HR`, `Finance`, `Sales`)
  * `Computers` (`Workstations`, `Laptops`)
  * `Groups` (`Global_Groups`, `Domain_Local_Groups`)
  * `Disabled_Users`

![AD OU Structure](./screenshots/01-ou-structure.png)

## Group Design (AGDLP Model)
Permissions are never assigned directly to individual user accounts. Users are placed in **Global Groups** (representing job roles), which are nested inside **Domain Local Groups** (representing resource permissions).

| Role (Global Group) | Nested Into (Domain Local Group) | Assigned Access |
| :--- | :--- | :--- |
| `GG_IT_Staff` | `DL_CompanyData_All_RO` | Read-Only (`General`) |
| `GG_HR_Staff` | `DL_HR_RW`, `DL_CompanyData_All_RO` | Modify (`HR`), Read-Only (`General`) |
| `GG_Finance_Staff` | `DL_Finance_RW`, `DL_CompanyData_All_RO` | Modify (`Finance`), Read-Only (`General`) |
| `GG_Sales_Staff` | `DL_CompanyData_All_RO` | Read-Only (`General`) |

## Lifecycle Procedures Executed
* **Onboarding:** Provisioned test accounts (`sjenkins`, `dlee`, `mhill`) with standard attributes (Job Title, Department, Ticket ID in Description), temporary passwords, and *User must change password at next logon* enabled.
* **Department Transfer (`mhill`):** Moved account from `Sales` OU to `Finance` OU, removed `GG_Sales_Staff`, added `GG_Finance_Staff`, and updated ticket reference (`REQ-1052`).
* **Offboarding (`dlee`):** Completed using the checklist below.

### Offboarding Checklist
- [x] Disable AD account
- [x] Reset password to a random complex string
- [x] Remove all group memberships except `Domain Users`
- [x] Add ticket number and date to Description (`REQ-2045`)
- [x] Move account to `Corp\Disabled_Users` OU

![Disabled User Verification](./screenshots/02-disabled-user.png)
