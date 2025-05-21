Welcome to the HopeConnect_Project wiki!

# 📘 HopeConnect Project - Full Wiki

## 🟢 Introduction
HopeConnect is a web-based humanitarian management platform designed to organize and streamline the process of supporting orphans through sponsorships, donations, and volunteer services. It provides secure access for different roles and ensures trust, transparency, and effective resource distribution during normal and emergency circumstances.

---

## 🛠️ Technologies and Tools Used
- **Backend**: Node.js with Express.js using vscode
- **Database**: MySQL (with foreign key constraints and relational integrity)
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Testing Tool**: Postman (used to test and document API endpoints)
- **Documentation**: Markdown (README / GitHub Wiki)
- **Security**: Role-based access control (RBAC) using middleware

---
# 🏗️ Architecture and Database Design

This document outlines the core architectural structure and the database schema for the **HopeConnect** backend system.

---

## ⚙️ Architecture and Justification

The project follows a clean **MVC (Model-View-Controller)** structure, which separates concerns and improves overall maintainability.

### 🔧 MVC Breakdown

- **Models**:  
  Handle all database interactions, queries, and schema definitions.

- **Controllers**:  
  Manage business logic and handle incoming requests and outgoing responses.

- **Routes**:  
  Define API endpoints and apply necessary middleware for authentication, validation, etc.

### ✅ Justification

The MVC architecture was chosen for the following reasons:

- ✅ **Maintainability**: Isolating responsibilities allows easier code updates and debugging.  
- ✅ **Testability**: Logic and endpoints can be unit tested independently.  
- ✅ **Clarity**: Each component has a clear role, making the codebase easier to understand and collaborate on.

---

## 🗄️ Database and Schema Overview

- **Database System**: MySQL  
- **Database Name**: `proj`

---
## 🗃️ Database Tables Overview

1. **users** (`id`, `username`, `password_hash`, `role_name`)
2. **orphans** (`id`, `full_name`, `age`, `gender`, `education_status`, `health_condition`, `photo_url`)
3. **orphan_updates** (`id`, `orphan_id`, `update_text`)
4. **sponsorships** (`id`, `orphan_id`, `sponsor_name`, `monthly_amount`, `status`)
5. **donors** (`id`, `full_name`, `phone`, `address`)
6. **donations** (`id`, `donor_id`, `donation_type`, `amount`, `status`)
7. **donation_items** (`id`, `donation_id`, `item_name`, `quantity`)
8. **volunteers** (`id`, `full_name`, `phone`)
9. **volunteer_skills** (`id`, `volunteer_id`, `skill_name`)
10. **volunteer_assignments** (`id`, `volunteer_id`, `task_name`, `required_skill`, `status`)
11. **emergency_campaigns** (`id`, `title`, `description`, `start_date`, `end_date`)
12. **feedback** (`id`, `user_id`, `feedback_text`)
13. **notifications** (`id`, `user_id`, `message`)
14. **emergency_volunteer_assignments** (`id`, `emergency_id`, `volunteer_id`, `assigned_at`)

---

## 🔐 User Roles in the System

- **Admin**: Full access to all modules and user management.
- **Coordinator**: Manages orphans, volunteers, and emergencies.
- **Donor**: Can make donations and view related information.
- **Volunteer**: Registers skills and is matched with assignments.
- **Register/Guest**: View public orphan info but cannot take actions.

---

## 🔗 API Endpoints (Postman Tested URIs)

### 🔑 Authentication
- `POST /api/auth/login` – Login and receive a token

### 👶 Orphans
- `GET /api/orphans` – Get all (Admin/Coordinator)
- `POST /api/orphans` – Add new orphan
- `GET /api/orphans/public` – Get public orphan info
- `PUT /api/orphans/:id` – Update orphan
- `DELETE /api/orphans/:id` – Delete orphan

### 🍼 Orphan Updates
- `GET /api/orphan-updates`
- `POST /api/orphan-updates`
- `PUT /api/orphan-updates/:id`
- `DELETE /api/orphan-updates/:id`

### 🧑‍🤝‍🧑 Sponsorships
- `GET /api/sponsorships`
- `POST /api/sponsorships`
- `PUT /api/sponsorships/:id`
- `DELETE /api/sponsorships/:id`

### 💸 Donations
- `GET /api/donations`
- `POST /api/donations`

### 🎁 Donation Items
- `GET /api/donation-items`
- `POST /api/donation-items`
- `PUT /api/donation-items/:id`
- `DELETE /api/donation-items/:id`

### 👨‍💼 Donors
- `GET /api/donors`
- `POST /api/donors`

### 🚨 Emergency Campaigns
- `GET /api/emergencies`
- `POST /api/emergencies`
- `PUT /api/emergencies/:id`
- `DELETE /api/emergencies/:id`
- `POST /api/auto-assign-emergencies` – Auto-match volunteers to emergencies

### 🧠 Volunteer Skills
- `GET /api/volunteer-skills`
- `POST /api/volunteer-skills`
- `PUT /api/volunteer-skills/:id`
- `DELETE /api/volunteer-skills/:id`

### 🧑 Volunteers
- `GET /api/volunteers`
- `POST /api/volunteers`
- `PUT /api/volunteers/:id`
- `DELETE /api/volunteers/:id`

### 📋 Volunteer Assignments
- `GET /api/volunteer-assignments`
- `POST /api/volunteer-assignments`
- `PUT /api/volunteer-assignments/:id`
- `DELETE /api/volunteer-assignments/:id`

### 📨 Notifications
- `GET /api/notifications`
- `POST /api/notifications`
- `DELETE /api/notifications/:id`

### 🗣️ Feedback
- `GET /api/feedback`
- `POST /api/feedback`
- `DELETE /api/feedback/:id`

---

