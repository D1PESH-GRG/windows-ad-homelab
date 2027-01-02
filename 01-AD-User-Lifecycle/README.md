# Project 1: Active Directory User Lifecycle & RBAC

**Status:** Verified on VMware Workstation Pro (`DC01` — Windows Server 2025, domain `blackra1n.local`)  
**Tooling:** Active Directory Users and Computers (`dsa.msc`)  
**Focus:** 1st Line IT Support — OU design, AGDLP/RBAC group nesting, and auditable user lifecycle workflows.

## Overview
Implemented a structured Organisational Unit (OU) hierarchy and Role-Based Access Control (RBAC) using the **AGDLP** model (`Account -> Global Group -> Domain Local Group -> Permission`), simulating standard 1st Line IT Support onboarding, cross-department transfer, and offboarding workflows.

Permissions are never assigned directly to individual user accounts. Users are placed in **Global Groups** (`GG_`) representing job roles, which are nested inside **Domain Local Groups** (`DL_`) representing resource permissions (`_RO` = Read-Only, `_RW` = Read/Write, `_Admin` = Restricted Admin).

## What I Built
- **OU Hierarchy (`Corp` root):** Created a dedicated `Corp` root OU (with *Protect container from accidental deletion* enabled) to separate company objects from default AD containers and keep Group Policy targeting predictable:
  ```text
  blackra1n.local
  └── Corp
      ├── Computers
      │   ├── Laptops
      │   └── Workstations
      ├── Disabled_Users
      ├── Groups
      │   ├── Domain_Local_Groups
      │   └── Global_Groups
      └── Users
          ├── Finance
          ├── HR
          ├── IT
          └── Sales
  ```
- **AGDLP Group Nesting:** Separated job roles (**Global Groups** inside `Corp\Groups\Global_Groups`, Scope: `Global`, Type: `Security`) from resource permissions (**Domain Local Groups** inside `Corp\Groups\Domain_Local_Groups`, Scope: `Domain local`, Type: `Security`) so permissions are never assigned directly to individual user accounts.
- **User Lifecycle (Onboarding, Transfer & Offboarding):**
  - **Onboarding:** Provisioned three test accounts using the `first initial + surname` naming format, enabled *User must change password at next logon*, populated `Job Title` and `Department`, and recorded ticket references in `Description`:

    | Name | Username | Initial OU | Global Group | Description / Ticket |
    | :--- | :--- | :--- | :--- | :--- |
    | Sarah Jenkins | `s.jenkins` | `Corp\Users\Finance` | `GG_Finance_Staff` | `Onboarded - Ticket INC-1001` |
    | David Lee | `d.lee` | `Corp\Users\HR` | `GG_HR_Staff` | `Onboarded - Ticket INC-1002` |
    | Mark Hill | `m.hill` | `Corp\Users\Sales` | `GG_Sales_Staff` | `Onboarded - Ticket INC-1003` |

  - **Cross-Department Transfer (`mhill`):** Moved `Mark Hill` from `Corp\Users\Sales` to `Corp\Users\Finance`, removed `GG_Sales_Staff` to prevent privilege creep, added `GG_Finance_Staff`, updated `Department` to `Finance`, and logged `Moved Sales to Finance - REQ-1052` in `Description`.
  - **Offboarding (`dlee`):** Disabled and quarantined `David Lee` using the documented checklist below rather than deleting the account, preserving audit history and file ownership records.

![OU Structure](./screenshots/01-ou-structure.png)  
*Figure 1: Expanded `Corp` OU hierarchy in `dsa.msc` showing `Users` (`IT`, `HR`, `Finance`, `Sales`), `Computers` (`Workstations`, `Laptops`), `Groups` (`Global_Groups`, `Domain_Local_Groups`), and `Disabled_Users`.*

## Access Mapping (AGDLP)
| Department / Scope | Global Group (Role) | Nested Into (Domain Local Group) | Resulting / Intended Access |
| :--- | :--- | :--- | :--- |
| IT | `GG_IT_Staff` | `DL_CompanyData_All_RO` | Read-Only (`CompanyData\General`) |
| HR | `GG_HR_Staff` | `DL_HR_RW`, `DL_CompanyData_All_RO` | Modify (`HR`), Read-Only (`General`) |
| Finance | `GG_Finance_Staff` | `DL_Finance_RW`, `DL_CompanyData_All_RO` | Modify (`Finance`), Read-Only (`General`) |
| Sales | `GG_Sales_Staff` | `DL_CompanyData_All_RO` | Read-Only (`General`) |
| Payroll (Reserved) | Assigned in Project 2 | `DL_Payroll_Admin` | Restricted Modify (`Finance\Payroll`) |

## Offboarding Checklist Used
Executed on `David Lee` (`dlee`):
- [x] Disable AD user account in `dsa.msc`
- [x] Reset password to a random complex string and uncheck *User must change password at next logon*
- [x] Remove all department group memberships (`GG_HR_Staff`) while keeping the default `Domain Users` primary group
- [x] Log ticket reference and date in the account `Description` field (`Offboarded - REQ-2045 - 01/01/2027`)
- [x] Move account from `Corp\Users\HR` to `Corp\Disabled_Users` OU

![Disabled Account](./screenshots/02-disabled-user.png)  
*Figure 2: `Corp\Disabled_Users` selected on the left with `David Lee` (`dlee`) displaying the disabled arrow icon and ticket reference `Offboarded - REQ-2045 - 01/01/2027` in the Description column.*

## Verification
- **`01-ou-structure.png`:** Confirms the full `Corp` OU hierarchy and separation from default AD containers.
- **`02-disabled-user.png`:** Confirms `David Lee` (`dlee`) is disabled, quarantined in `Corp\Disabled_Users`, and tagged with ticket `REQ-2045`.
- Confirmed OU structure and AGDLP group nesting in Active Directory Users and Computers (`dsa.msc`): `DL_` groups contain only `GG_` role groups, never direct user accounts.
- Verified `Mark Hill` (`mhill`) resides in `Corp\Users\Finance` with `GG_Finance_Staff` and no remaining `GG_Sales_Staff` membership.
- Verified offboarded account (`David Lee` / `dlee`) resides in `Corp\Disabled_Users`, displays the disabled arrow icon, shows the ticket description, and holds no department permissions.
