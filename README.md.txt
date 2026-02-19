# 📁 Assignment 1 — Windows Server File Server Deployment

## 🏫 Course
Advanced Server Administration — TSPP 2025  
British Columbia Institute of Technology (BCIT)

## 👤 Student
Zeyad Almahmoudi

---

## 🎯 Project Overview

This lab demonstrates the deployment of a dedicated Windows Server file server within an Active Directory domain environment. The server was configured with secondary storage, a hidden network share, Access-Based Enumeration (ABE), and controlled permissions to meet enterprise security requirements.

The configuration follows real-world best practices for centralized file services in corporate networks.

---

## 🖥️ Lab Environment

| Role | Hostname | Description |
|-------|-----------|-------------|
Domain Controller | DC-Z | Active Directory + DNS |
File Server | FS1 | Dedicated file services |
Client | CL-Z1 | Domain-joined workstation |
Hypervisor | ZE-BC | Hyper-V host |

---

## ⚙️ Key Tasks Completed

### 🧱 Server Deployment

- Created new Generation 2 VM in Hyper-V
- Installed Windows Server
- Renamed server to FS1
- Configured static IP addressing
- Joined server to the **corp.mog** domain

---

### 📦 File Server Role Installation

- Installed File Server role via Server Manager
- Prepared server for centralized file storage services

---

### 💾 Storage Configuration

- Attached secondary virtual disk (20 GB)
- Initialized disk using GPT
- Created NTFS volume labeled **DATA**
- Assigned drive letter **Z:**

---

### 📂 Folder & Share Configuration

- Created folder: `Z:\CompanyData`
- Configured hidden network share:

CompanyData$


Hidden shares are commonly used in enterprise environments to restrict visibility.

---

### 🔐 Security Configuration

#### Share Permissions

- Domain-based access control
- Restricted unauthorized access

#### NTFS Permissions

- Configured granular file system security
- Added Authenticated Users group

#### Access-Based Enumeration (ABE)

- Enabled to hide inaccessible content from users

#### Root Folder Protection

- Users prevented from creating directories directly under the share root

---

### 🧪 Testing & Validation

✔ Verified local access from FS1  
✔ Verified remote access from CL-Z1  
✔ Confirmed hidden share behavior  
✔ Confirmed folder creation restrictions  

---

## 📸 Screenshots

All configuration steps are documented in the `screenshots/` directory.

Key examples include:

- VM creation and configuration
- Static IP configuration
- Domain join process
- Disk initialization and formatting
- Share creation and permissions
- Access tests from server and client
- Security enforcement verification

---

## 🧠 Skills Demonstrated

This project demonstrates practical skills required for infrastructure and system administration roles:

- Windows Server deployment
- Active Directory integration
- Storage provisioning
- SMB file sharing
- NTFS permission management
- Network share security
- Access-Based Enumeration
- Enterprise file server configuration
- Client connectivity troubleshooting

---

## 🏢 Real-World Relevance

The configuration implemented in this lab mirrors production environments where organizations deploy dedicated file servers to provide secure centralized storage for users and departments.

---

## ✅ Outcome

A fully functional domain-integrated file server was successfully deployed, secured, and validated for enterprise use.

---

## 📌 Author

**Zeyad Almahmoudi**  
Technology Support Professional Student  
BCIT — British Columbia Institute of Technology  

---
