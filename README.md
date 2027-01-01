# windows-ad-homelab
Windows Server 2025 &amp; Active Directory homelab covering user lifecycle, RBAC, NTFS/Share permissions, GPO drive mapping, and PowerShell automation.

# Windows Server 2025 & Active Directory Homelab

A practical IT Support homelab built to simulate day-to-day 1st Line / Service Desk administration tasks, least-privilege access control, Group Policy deployment, and PowerShell automation.

## Lab Environment
| Component | OS / Role | Allocation | Network Role |
| :--- | :--- | :--- | :--- |
| **DC01** | Windows Server 2025 | 2 vCPU, 4 GB RAM | Active Directory DS, DNS, File Server |
| **CLIENT01** | Windows 11 Pro | 2 vCPU, 4 GB RAM | Domain-joined workstation (`lab.local`) |

*Note: All screenshots and scripts in this repository have been sanitized to remove personal identifiers, host paths, and real credentials.*

## Projects
1. **[Active Directory User Lifecycle & RBAC](./01-AD-User-Lifecycle/README.md)**  
   Structured OU hierarchy, AGDLP group nesting, onboarding, department transfers, and a documented offboarding checklist.
2. **[Shared Folder Permissions (NTFS, Share & ABE)](./02-Shared-Folder-Permissions/README.md)**  
   Granular folder permissions using Access-Based Enumeration (ABE), GPO drive mapping, and client-side verification.
3. **[PowerShell Bulk User Provisioning](./03-PowerShell-Bulk-Provisioning/README.md)**  
   Automated CSV-to-Active Directory user creation script with duplicate account detection and group assignment.
