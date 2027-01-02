# 🏢 Lab 02: Server Naming, AD DS Installation & Domain Controller Promotion

## 🎯 Objective
Configure the server hostname following enterprise naming conventions, install **Active Directory Domain Services (AD DS)** and **DNS**, and promote the server to a Primary Domain Controller for the forest **`ithelpdesk.se`**.

---

## 🛠️ Configuration Details
- **Server Hostname:** `SV-GV-01` *(Sweden – Gävle – Server 01)*
- **Forest / Root Domain Name:** `ithelpdesk.se`
- **NetBIOS Domain Name:** `ITHELPDESK`
- **Forest & Domain Functional Level:** Windows Server 2025 (`Win2025`)
- **Installed Roles:** Active Directory Domain Services (AD DS), DNS Server

---

## 📋 Implementation Steps

### 1. Server Renaming (Naming Convention)
- Changed the default random Windows hostname to **`SV-GV-01`** via *Server Manager -> Local Server* to follow structured enterprise naming standards (Country–City–Role/Number).
- Restarted the server to apply the hostname change before installing directory roles.

### 2. Installing the AD DS Role
- Opened *Add Roles and Features Wizard* in Server Manager.
- Selected **Active Directory Domain Services** along with required management tools (Group Policy Management, AD DS and AD LDS Tools, Active Directory module for Windows PowerShell).

![AD DS Role Installation](./01-adds-role-installation.png)

### 3. Promoting to Domain Controller via PowerShell
- Instead of only using the GUI wizard, promoted `SV-GV-01` to a Domain Controller and created a new forest (**`ithelpdesk.se`**) using PowerShell:

```powershell
Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:\$false `
-DatabasePath "C:\WINDOWS\NTDS" `
-DomainMode "Win2025" `
-DomainName "ithelpdesk.se" `
-DomainNetbiosName "ITHELPDESK" `
-ForestMode "Win2025" `
-InstallDns:\$true `
-LogPath "C:\WINDOWS\NTDS" `
-NoRebootOnCompletion:\$false `
-SysvolPath "C:\WINDOWS\SYSVOL" `
-Force:\$true
```

![PowerShell Forest Promotion](./02-powershell-forest-promotion.png)

---

## ✅ Verification & CLI Commands
After the automatic reboot, verified that Active Directory and DNS were functioning properly using Command Prompt / PowerShell and GUI tools:

| Command / Tool | Purpose & Verification Result |
| :--- | :--- |
| `whoami` | Confirmed login context switched from local admin to domain admin (`ithelpdesk\administrator`). |
| `net user administrator /domain` | Verified domain account properties and password policies directly against the Domain Controller. |
| `systeminfo` | Confirmed `Domain: ithelpdesk.se` and `Logon Server: \\SV-GV-01`. |
| **Active Directory Users and Computers (ADUC)** | Opened via *Server Manager -> Tools* and verified the `ithelpdesk.se` domain tree loaded cleanly. |

![ADUC and Systeminfo Verification](./03-aduc-and-systeminfo.png)

---

## 📚 Reference
- Inspired by Kevtech IT Support – *IT: Helpdesk Lab 2025 (Part 2)*
