# AWS IAM Enterprise RBAC Project

## 📌 Overview
This project demonstrates an enterprise-grade Role-Based Access Control (RBAC) architecture on AWS using IAM Users, Groups, and Roles.

It simulates a real-world cloud environment where secure access management, least privilege, and temporary privilege escalation are enforced.

---

## 🎯 Project Objectives
- Implement secure IAM access control
- Enforce least-privilege permissions
- Enable DevOps role assumption using AWS STS
- Secure user authentication using MFA
- Protect production resources

---

## 🏗️ Architecture

<img width="625" height="649" alt="Screenshot 2026-03-13 184625" src="https://github.com/user-attachments/assets/0ccf17aa-3e9b-42e6-b794-9cd54ad2e53a" />



---

## 🔧 Implementation Details

### IAM Groups
- **Admin Group** → Full access
- **Developer Group** → Limited to development resources
- **Tester Group** → Read-only access

### IAM Roles
- **DevOpsRole**
  - Infrastructure deployment
  - CI/CD access
- **AdminRole**
  - Full administrative access (temporary)

### Role Assumption Workflow
User → MFA → DevOpsRole → AdminRole → Resource Access

---

## 🔐 Security Features
- Multi-Factor Authentication (MFA) enabled for all users
- Least-privilege access control
- Temporary credentials using AWS STS
- Separation of duties between teams

---

## 💡 Key Concepts Demonstrated
- IAM RBAC (Role-Based Access Control)
- AWS STS (Security Token Service)
- Role assumption
- Enterprise cloud security architecture

---

## 🎥 Demo Video
https://www.youtube.com/watch?v=DUXx-5xEUTw

---

## 🚀 Why This Project Matters
This project reflects how real enterprises:
- Secure cloud environments
- Control access across teams
- Prevent unauthorized actions
- Implement compliance-ready IAM policies

---

## 📌 Future Improvements
- Terraform automation of IAM resources
- Cross-account role assumption
- Security audit role implementation

---

## 🏷️ Tags
AWS, IAM, RBAC, Cloud Security, DevOps, Infrastructure, STS
