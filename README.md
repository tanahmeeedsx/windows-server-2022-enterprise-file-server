# 🚀 Advanced Enterprise File Server Administration on Windows Server 2022

A hands-on Windows Server 2022 project demonstrating Enterprise File Server Administration using Active Directory, NTFS Permissions, SMB Shares, and File Server Resource Manager (FSRM).

---

## 📌 Project Overview

In this project, I designed and implemented an **Enterprise File Server environment** using Windows Server 2022 to simulate how organizations securely manage departmental data.

The objective was to build a centralized file management solution where users can access resources based on their roles while administrators can control permissions, manage storage usage, enforce security policies, and monitor file activities.

This project goes beyond basic file sharing by implementing enterprise-level file management features used in real-world IT environments.

---

# 🎯 Project Objectives

- Build an enterprise file server infrastructure
- Configure secure departmental file sharing
- Implement Role-Based Access Control (RBAC)
- Manage permissions using Active Directory Security Groups
- Configure NTFS and SMB Share Permissions
- Control storage usage using FSRM quotas
- Restrict unauthorized file types
- Automate file classification
- Generate storage monitoring reports

---

# 🖥️ Lab Environment

| Component | Details |
|---|---|
| Operating System | Windows Server 2022 |
| Domain | crazyhub.local |
| Domain Controller | DC001 |
| Client Machine | PC001 |
| Network | 192.168.100.0/24 |

---

# 🛠️ Technologies Used

- Windows Server 2022
- Active Directory Domain Services (AD DS)
- File Server Role
- SMB File Sharing
- NTFS Permissions
- Active Directory Security Groups
- File Server Resource Manager (FSRM)
- Storage Quotas
- File Screening
- Automatic File Classification

---

# 🔐 Implemented Features

## 1. Departmental File Sharing

Created centralized departmental storage:

Implemented secure access control based on department roles.

---

## 2. Permission Management

Configured:

- NTFS Permissions
- SMB Share Permissions
- Active Directory Security Groups
- Role-Based Access Control (RBAC)

Security Groups:

---

## 3. File Server Resource Manager (FSRM)

Configured:

✅ Storage Quotas  
✅ File Screening  
✅ Automatic File Classification  
✅ Storage Reports  

---

# 🏗️ Network Architecture
             DC001
    Windows Server 2022

   AD DS | DNS | DHCP
          |
          |
 Enterprise File Server
          |
          |
        PC001
   Domain Joined Client
   
---

# 📸 Project Screenshots

## 1. Server Manager Dashboard

![Server Manager Dashboard](screenshots/1.%20Server%20Manager%20Dashboard.png)

---

## 2. CompanyData Folder Structure

![CompanyData Folder Structure](screenshots/2.%20CompanyData%20Folder%20Structure.png)

---

## 3. Active Directory Users And Groups

![Active Directory Users And Groups](screenshots/3.%20Active%20Directory%20Users%20And%20Groups.png)

---

## 4. Shared Folder

![Shared Folder](screenshots/4.%20Shared%20Folder.png)

---

## 5. NTFS Permissions

![NTFS Permissions](screenshots/5.%20NTFS%20Permissions.png)

---

## 6. SMB Share Permission

![SMB Share Permission](screenshots/6.%20SMB%20Share%20Permission.png)

---

## 7. FSRM Dashboard

![FSRM Dashboard](screenshots/7.%20FSRM%20Dashboard.png)

---

## 8. Storage Quota

![Storage Quota](screenshots/8.%20Storage%20quota.png)

---

## 9. File Screening

![File Screening](screenshots/9.%20File%20Screening.png)

---

## 10. Client Access Test

![Client Access Test](screenshots/10.%20Client%20Access%20Test.png)

---

# 💡 Key Learning Outcomes

Through this project, I gained practical experience in:

- Enterprise File Server deployment
- Windows Server Administration
- Active Directory integration
- Secure access management
- NTFS and SMB permission management
- Storage management using FSRM
- File Screening and Classification
- Troubleshooting permission and access issues

---

# 🚀 Future Improvements

Planned enhancements:

- DFS Namespace & DFS Replication
- Windows Server Backup
- Print Server Deployment
- Remote Desktop Services (RDS)
- Hyper-V Virtualization
- Microsoft Entra ID Integration

---

# 👨‍💻 Skills Demonstrated

`Windows Server`  
`Active Directory`  
`File Server Administration`  
`NTFS Permissions`  
`SMB`  
`FSRM`  
`System Administration`  
`Enterprise Infrastructure`

---

⭐ This project is part of my continuous journey toward becoming a **System Administrator / Network Engineer** through hands-on enterprise infrastructure projects.
