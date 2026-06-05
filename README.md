# Bid. Call. Build.

A modern workflow management platform that streamlines the entire project lifecycle by connecting **Bidders**, **Callers**, and **Developers** in one centralized system.

From winning opportunities to project delivery, every stage can be tracked, managed, and collaborated on efficiently.

---

## 🚀 Overview

This platform is designed to simplify internal operations by providing a structured workflow:

```text
Bidder
   ↓
Schedule Won
   ↓
Caller
   ↓
Project Assigned
   ↓
Developer
   ↓
Project Completed
```

Each role has its own dashboard and permissions, ensuring a secure and organized experience.

---

## ✨ Features

* 🔐 Secure Login & Registration
* 👤 Role-Based Access Control
* 📊 Real-Time Dashboard
* 📝 Bid Management
* 📞 Caller Assignment & Scheduling
* 💻 Development Task Tracking
* 🔔 Notifications & Activity Logs
* 📈 Project Progress Monitoring

---

## 👥 User Roles

### 👤 Bidder

Create and manage project opportunities.

* Submit new bids
* Track bid status
* Monitor project progress

---

### 📞 Caller

Coordinate client communication and scheduling.

* Manage assigned schedules
* Contact clients
* Prepare projects for development

---

### 💻 Developer

Build and deliver assigned projects.

* Receive development tasks
* Track work progress
* Complete and deliver projects

---

## 🛠 Tech Stack

### Frontend

* Nuxt 4
* Vue 3
* TypeScript
* Tailwind CSS

### Backend

* Django
* Django REST Framework (DRF)
* PostgreSQL
* JWT Authentication

---

## 📁 Project Structure

```text
project/

├── frontend/
│   ├── app/
│   ├── components/
│   ├── layouts/
│   ├── pages/
│   ├── middleware/
│   ├── stores/
│   ├── composables/
│   └── services/
│
└── backend/
    ├── apps/
    ├── config/
    ├── manage.py
    └── requirements.txt
```

---

## 📄 Main Pages

* Home
* Login
* Register
* Dashboard
* Admin Panel
* Bidder Workspace
* Caller Workspace
* Developer Workspace

---

## 🔄 Workflow

1. A bidder creates or wins a project opportunity.
2. The project moves to the caller for scheduling and communication.
3. The caller assigns the work for development.
4. The developer completes the assigned tasks.
5. The project is marked as completed.

---

## ❓ Frequently Asked Questions

### What is this platform?

A centralized workflow management system connecting bidders, callers, and developers.

### Who can use this system?

Users with one of the supported roles:

* Bidder
* Caller
* Developer
* Administrator

### How does the workflow operate?

Projects move through the following stages:

**Bidder → Caller → Developer → Completion**

### Can I monitor project progress?

Yes. The dashboard provides real-time updates and status tracking.

### Is user data secure?

Yes. Authentication and role-based authorization ensure that users only access resources relevant to their responsibilities.

### Can multiple team members collaborate?

Absolutely. The platform is designed to facilitate collaboration between all project participants.

---

## ⚙️ Local Development

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Runs on:

```
http://localhost:3000
```

---

### Backend

```bash
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Runs on:

```
http://localhost:8000
```

---

## 🤝 Collaboration

This project is being developed collaboratively:

* **Frontend:** Nuxt 4 / Vue 3
* **Backend:** Django / DRF

Both applications communicate through REST APIs.

---

## 📜 License

This project is intended for internal use and development purposes.

---

## 💡 Motto

> **Bid. Call. Build.**
>
> One platform for your entire project workflow.
