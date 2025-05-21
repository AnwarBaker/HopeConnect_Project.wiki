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
# 🌐 External APIs

## 🔄 Current Integration Status

As of now, **no external APIs are integrated** into the HopeConnect system.

---

## 📦 Designed for Future Integration

The system architecture is built with extensibility in mind and is ready to support integration with third-party APIs in the future, including:

- **💳 Payment Gateways**  
  For processing online donations securely.  
  _Examples_: [Stripe](https://stripe.com/), [PayPal](https://www.paypal.com/)

- **🗺️ Geolocation API**  
  To enable mapping features such as locating:
  - Emergency campaigns
  - Donor impact zones
  - Orphan housing areas  
  _Example_: [Google Maps API](https://developers.google.com/maps)

---

This forward-compatible design ensures that integrating new services in the future will be efficient and non-disruptive to the current system.

---
# 🏁 HopeConnect Project – Final Collision (Conclusion)

## 💡 Project Overview

**HopeConnect** is a humanitarian digital platform built to **bridge the gap between vulnerable orphans and compassionate community members** willing to support them. It provides a modular, secure system to manage the **entire lifecycle** of:

- Orphan care and updates  
- Donation tracking and sponsorship  
- Volunteer coordination and task management  
- Emergency response campaigns  
- Feedback and communication

---

## 🛠️ Technology Stack

HopeConnect is built using **modern technologies** to ensure robustness and scalability:

- **Backend**: Node.js (Express.js)
- **Database**: MySQL
- **Authentication**: JWT (JSON Web Tokens)
- **Architecture**: MVC (Model-View-Controller) pattern for clean separation of concerns

---

## 👥 User Roles

The platform supports **five distinct user roles**, each with tailored permissions:

- **👑 Admins**  
  Full control over all modules: users, orphans, donations, feedback, and settings.

- **📋 Coordinators**  
  Supervise orphan records, assign volunteers, and launch emergency campaigns.

- **💰 Donors**  
  Fund needs, view orphans, and track their personal contribution history.

- **🙋 Volunteers**  
  Offer time and skills for targeted tasks, receive assignments based on skills, and submit feedback.

- **👤 Guest / Registered Users**  
  Explore general information and join the system to take part more actively.

---

## 🚀 Key Features

- ✅ **Role-Based Access Control**  
- 💬 **Feedback Collection and Review**  
- 🧠 **Skill-Based Volunteer Assignment**  
- 🔐 **Secure JWT-Based Authentication**  
- 🧩 **Modular and Scalable Architecture**

---

HopeConnect is not just a platform—it's a **mission-driven system** built to ensure transparency, accountability, and focused humanitarian impact.

> 🌍 *Bridging compassion with technology to change lives.*

---