# Project 2: Shared Folder Permissions (NTFS, Share & ABE)

## Objective
Configure a secure department file share using the principle of least privilege, combine **Share** and **NTFS** permissions correctly, enable **Access-Based Enumeration (ABE)**, and deploy mapped drives automatically via Group Policy.

## Permissions Matrix
When Share and NTFS permissions are combined, the **most restrictive permission wins**. Share permissions are set broadly for `Authenticated Users`, while NTFS handles granular access via Domain Local Groups.

| Folder Path | Share Permission | NTFS Permission (Explicit) | Resulting Access |
| :--- | :--- | :--- | :--- |
| `\\DC01\CompanyData` | Auth Users: Change/Read | `DL_CompanyData_All_RO` (R&E) | List/Read root only |
| `...\General` | Auth Users: Change/Read | `DL_CompanyData_All_RO` (R&E) | All staff Read-Only |
| `...\HR` | Auth Users: Change/Read | `DL_HR_RW` (Modify) | HR Read/Write only |
| `...\Finance` | Auth Users: Change/Read | `DL_Finance_RW` (Modify) | Finance Read/Write only |
| `...\Finance\Payroll` | Auth Users: Change/Read | `DL_Payroll_Admin` (Modify) | Payroll Admin only (inheritance disabled) |

## Implementation Highlights
* **Access-Based Enumeration (ABE):** Enabled in Server Manager under *File and Storage Services → Shares* so users only see folders they have permission to open.
* **Drive Mapping via GPO:** Created `GPO_Map_CompanyData` linked to `Corp\Users` to map `Z:` (`Company Data`) automatically to `\\DC01\CompanyData`.

## Client Verification (`CLIENT01`)
Signed in as a standard HR user and ran `gpupdate /force`:
* Drive `Z:` mapped automatically.
* Only `General` and `HR` folders are visible (confirming ABE is active).
* Attempting to access `\\DC01\CompanyData\Finance\Payroll` directly returns **Access Denied**.

![ABE View on Windows 11](./screenshots/01-hr-drive-view.png)
![Access Denied Test](./screenshots/02-access-denied.png)

## Troubleshooting Scenario
* **Symptom:** A user added to `GG_Finance_Staff` still received *Access Denied* when opening `Z:\Finance`.
* **Investigation:** Ran `whoami /groups` on `CLIENT01` and verified the new group was missing from the user's current token.
* **Root Cause:** Active Directory group membership updates are written to the Kerberos ticket only at logon.
* **Resolution:** User signed out and signed back in to refresh the token; verified `GG_Finance_Staff` appeared in `whoami /groups` and confirmed access.
