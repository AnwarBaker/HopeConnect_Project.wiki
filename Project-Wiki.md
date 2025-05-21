# 🧑‍💼 User Roles and Permissions in the HopeConnect System

The HopeConnect system defines specific roles to manage access and actions across various modules. Each user is assigned a role upon registration or login, which determines their authority and the operations they are permitted to perform.

---

## 🎭 User Roles Overview

| Role Name    | Description |
|--------------|-------------|
| **Admin**    | The highest authority in the system. Has full control over users, orphans, volunteers, emergency campaigns, donations, feedback, and notifications. |
| **Coordinator** | A supervisory role responsible for organizing orphan cases, assigning volunteers based on their skills, and establishing emergency campaigns. Cannot control users or system settings but has broad permissions. |
| **Donor**     | A contributor who makes financial or in-kind donations. Can view orphan profiles, donate to them, and track donation records. |
| **Volunteer** | A registered user with declared skills. Assigned automatically to emergencies based on specialization. Can view tasks and submit feedback. |
| **Register**  | A user who has not completed registration or has no assigned role yet. Can only access general information (e.g., non-sensitive orphan data) until login and role assignment. |

---

## ✅ Permissions Matrix by Role

| **Unit/Function**        | **Admin** | **Coordinator** | **Donor**       | **Volunteer**     |
|--------------------------|-----------|------------------|------------------|-------------------|
| Orphans                  | CRUD      | CRUD             | ❌               | ❌                |
| Orphan Updates           | CRUD      | CRUD             | 🔍 Only Show     | ❌                |
| Sponsorships             | CRUD      | CRUD             | ❌               | ❌                |
| Donors                   | 🔍 Show   | ❌               | ➕ Add           | ❌                |
| Donations (Money)        | CRUD      | 🔍 Only Show     | ➕ Add           | ❌                |
| Donation Items           | CRUD      | CRUD             | ❌               | ❌                |
| Emergency Campaigns      | CRUD      | CRUD             | 🔍 Only Show     | 🔍 Only Show      |
| Volunteers               | CRUD      | CRUD             | ❌               | ❌                |
| Volunteer Skills         | CRUD      | CRUD             | ❌               | ❌                |
| Volunteer Assignments    | CRUD      | CRUD             | ❌               | 🔁 Only Update    |
| Feedback                 | 🔍 / ❌ Delete | 🔍 Only Show | ➕ Send          | ➕ Send           |
| Notifications            | CRUD      | ➕ / 🔍           | ❌               | 🔍 Only Show      |
| Users (Auth/Login)       | ✅ Must Login | ✅ Must Login | ✅ Must Login   | ✅ Must Login     |

---

## 🧠 Symbols Key

| Symbol | Meaning |
|--------|---------|
| ✅     | Can do all actions |
| CRUD   | Create, Read, Update, Delete |
| ➕     | Can only add |
| 🔍     | Can only view (read) |
| 🔁     | Can only update a specific status |

---

## 🔐 Accessing Protected Endpoints with Tokens

To access any **protected API endpoint**, you must use your authentication token in the request headers.

### 📌 Instructions to Use Token in Postman

1. Open **Postman**.
2. Go to the **Headers** tab in your request.
3. Add the following key-value pair:


Key:    Authorization  
Value:  Bearer “paste your token here”


---
## ✅ Summary
HopeConnect is a fully integrated humanitarian platform built with modern technologies and secure design principles. It provides end-to-end support for orphan care, donations, emergency relief, and volunteer coordination — with user role control and transparency at its core.
---