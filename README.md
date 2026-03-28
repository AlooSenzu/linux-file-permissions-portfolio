# 🔐 Linux File Permissions & Access Control (Cybersecurity Portfolio)

## 📌 Overview
This project demonstrates practical use of Linux commands to analyze, manage, and secure file permissions within a multi-user environment. The objective was to identify misconfigured permissions and enforce the principle of least privilege to improve system security.

---

## 🛠️ Tools & Commands Used
- `ls -la` – inspect file and directory permissions (including hidden files)
- `chmod` – modify file permissions
- `chown` – change file ownership
- `usermod` – manage user groups

---

## 📂 Project Structure


---

## 🔍 Key Tasks Performed

### 1. Check File Permissions
```bash
ls -la /home/researcher2/projects

Identified file permissions and ownership
Detected hidden files such as .project_x.txt
Found files with overly permissive access


### 2. Modify File Permissions
chmod o-w project_k.txt

Removed write permissions for others
Reduced risk of unauthorized modifications


### 3. Secure Hidden Files
chmod 640 .project_x.txt

User: read/write
Group: read
Others: no access


### 4. Restrict Directory Access
chmod 700 drafts

Only the owner can access the directory
Prevented unauthorized access to sensitive data

---

🔐 Security Concepts Applied
Authorization
Principle of Least Privilege
Access Control Hardening

---

🧠 Key Takeaways

This project demonstrates how improper file permissions can introduce security vulnerabilities. Using Linux commands such as ls -la and chmod, permissions were analyzed and corrected to ensure secure access control within a system.
