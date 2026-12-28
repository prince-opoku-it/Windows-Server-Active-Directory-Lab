# Windows Server & Active Directory Lab

Built a Windows Server and Active Directory home lab in Oracle VirtualBox simulating a small company environment with HR, Finance, and IT departments. The goal was to practice real IT support tasks: user management, Group Policy, and secure file sharing with least-privilege access.

## Lab Environment

| Device | Role | Operating System |
| --- | --- | --- |
| DC01 | Domain Controller, DNS | Windows Server 2022 |
| Client PC | Domain-joined workstation | Windows 11 |
| Hypervisor | Virtualization | Oracle VirtualBox |

- **Domain:** corp.example.local
- **Departments:** HR, Finance, IT

## What I Configured

- Organizational Units (OUs) for HR, Finance, and IT
- User accounts and security groups: `HR-Users`, `Finance-Users`, `IT-Users`
- Group Policy password policy: minimum 8 characters, complexity enabled
- Account lockout policy: lock after 5 invalid logon attempts
- Shared folders for HR, Finance, and IT departments
- NTFS **Modify** + Share **Change** permissions
- Removed `Everyone` and `Users` to enforce least-privilege access
- Verified permissions with PowerShell: `Get-SmbShareAccess` and `icacls`

## Testing Performed

- Domain user login on Windows 11 client
- Account lockout after repeated wrong passwords
- Password reset and account unlock in Active Directory Users and Computers
- Department share access: users could access only their own department folder

## Skills Demonstrated

Active Directory DS, DNS, Group Policy, user and group management, NTFS vs Share permissions, PowerShell verification, VirtualBox

## Screenshots

![VirtualBox-Lab](Screenshots/01-VirtualBox-Lab.png)
![Active Directory Users and Computers](Screenshots/02-AD-Users-and-Computers.png)
![Group Policy](Screenshots/03-Group-Policy.png)
![Shared Folder Permissions](Screenshots/04-Shared-Folder-Permissions.png)
![PowerShell Verification](Screenshots/05-PowerShell-Verification.png)
