# 🖥️ Lab 01: Windows Server 2025 Installation & Post-Install Configuration

## 🎯 Objective
Set up the foundational server environment for an enterprise Active Directory home lab using Oracle VirtualBox and Windows Server 2025.

---

## 🛠️ Lab Environment & Specifications
- **Hypervisor:** Oracle VirtualBox (v7.1.4)
- **Operating System:** Windows Server 2025 (64-bit, Desktop Experience)
- **Allocated Resources:** 8 vCPUs, 13 GB RAM, Default Virtual Hard Disk (VDI)
- **Region & Time Zone:** Europe/Stockholm (CET)

---

## 📋 Implementation Steps

### 1. VM Creation & ISO Setup
- Downloaded the 64-bit evaluation ISO for **Windows Server 2025** from Microsoft Evaluation Center.
- Created a new virtual machine in VirtualBox configured with **8 CPUs** and **13 GB RAM** to ensure smooth performance when running Active Directory, DNS, and DHCP services alongside client VMs.

### 2. Operating System Installation
- Booted the VM from the Windows Server 2025 ISO.
- Selected **Windows Server 2025 Standard/Datacenter (Desktop Experience)** to include the full graphical user interface (GUI) required for Server Manager and administrative tools (avoiding Server Core for this lab).
- Completed installation using default disk partitioning and configured the local **Administrator** password.

### 3. Post-Installation Configuration
- Signed in using `Ctrl + Alt + Del` (Host + Del in VirtualBox).
- Changed the system time zone to **(UTC+01:00) Amsterdam, Berlin, Bern, Rome, Stockholm, Vienna** to ensure accurate timestamps in system logs and Kerberos authentication later.
- Removed the virtual installation ISO from the optical drive to prevent booting back into setup.

---

## 💻 CLI Commands Practiced (Server Power Management)
Practiced managing server restarts and shutdowns via Command Prompt (`cmd`), which is essential when administering servers remotely:

| Command | Description & Use Case |
| :--- | :--- |
| `shutdown /?` | Displays help documentation and all available switches for the shutdown utility. |
| `shutdown -i` | Opens the **Remote Shutdown Dialog** GUI, allowing administrators to shut down or restart remote computers on the network. |
| `shutdown /s` | Performs a full shutdown of the local server. |
| `shutdown /r` | Performs a full shutdown and restart of the server (used after applying updates or role changes). |

---

## 📸 Screenshots
![Windows Server 2025 & VirtualBox Setup](./lab-01-server-2025-setup.png)

## 📚 Reference
- Inspired by Kevtech IT Support – *IT: Helpdesk Lab 2025 (Part 1)*
