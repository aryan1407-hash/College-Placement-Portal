# 🚀 College Placement Portal

A comprehensive desktop application built using **Java Swing**, **JDBC**, and **MySQL** to digitize the campus placement process. The system enables students to explore job opportunities, apply for placements, and track their application progress, while providing administrators with powerful tools to manage companies, job postings, and recruitment activities.

---

## 🌟 Project Highlights

- 🎓 User-friendly interface built with Java Swing
- 🔐 Separate authentication for Students and Admin
- 🏢 Company and Job Management
- 📄 Easy Job Application System
- 📊 Real-time Application Status Tracking
- 💾 MySQL database integration using JDBC
- 🖥️ Clean, modular, and object-oriented architecture

---

## 💡 Key Functionalities

### 👨‍🎓 Student Portal

- Register a new account
- Secure login
- Browse company listings
- Apply for available jobs
- Track application status
- Access a personalized dashboard

### 👨‍💼 Admin Portal

- Secure admin login
- Add and manage companies
- Create job opportunities
- Review student applications
- Update recruitment status

---

## ⚙️ Built With

| Technology | Purpose |
|------------|---------|
| Java | Core Programming |
| Java Swing | Graphical User Interface |
| JDBC | Database Connectivity |
| MySQL | Data Storage |
| Git | Version Control |
| GitHub | Project Hosting |

---

## 📁 Project Architecture

```text
College-Placement-Portal
│
├── src
│   ├── database
│   ├── dao
│   ├── model
│   ├── ui
│   └── Main
│
├── screenshots
├── placement_portal.sql
└── README.md
```

---

## 🗃️ Database Design

The project uses a relational MySQL database consisting of:

- Students
- Companies
- Jobs
- Applications

The complete database schema and sample data are included in:

```text
placement_portal.sql
```

---

## ▶️ Running the Project

### Clone the repository

```bash
git clone https://github.com/aryan1407-hash/College-Placement-Portal.git
```

### Import the Database

Import the provided `placement_portal.sql` file into MySQL.

### Configure JDBC

Update your database credentials in:

```text
src/database/DBConnection.java
```

### Launch the Application

Run:

```text
Main.java
```

---

# 📸 Project Preview

| Home Page | Student Dashboard |
|-----------|-------------------|
| ![](screenshots/1_home_page.png) | ![](screenshots/4_student_dashboard.png) |

| Student Registration | Student Login |
|----------------------|---------------|
| ![](screenshots/2_student_registration.png) | ![](screenshots/3_student_login.png) |

| Companies | Apply for Job |
|-----------|---------------|
| ![](screenshots/5_view_companies.png) | ![](screenshots/6_apply_job.png) |

| Application Status | Admin Dashboard |
|--------------------|-----------------|
| ![](screenshots/7_application_status.png) | ![](screenshots/9_admin_dashboard.png) |

---

## 📚 What I Learned

Developing this project helped me strengthen my understanding of:

- Object-Oriented Programming
- Java Swing GUI Development
- JDBC Integration
- MySQL Database Management
- CRUD Operations
- Event-Driven Programming
- Exception Handling
- Git & GitHub Workflow

---

## 🔭 Future Scope

- Resume Upload
- Password Encryption
- Search & Filter Jobs
- Email Notifications
- Profile Management
- Enhanced UI/UX
- Analytics Dashboard

---

## 👨‍💻 Developer

**Aryan**

GitHub: https://github.com/aryan1407-hash

---

## ⭐ Show Your Support

If you like this project, please consider giving it a ⭐ on GitHub. Your support is greatly appreciated!
