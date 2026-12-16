# 🎓 Student Course and Internship Management System
### Task 30 – Capstone: AI-Assisted Product

A full-stack web application designed to simplify student management, course enrollment, internship tracking, fee collection, and administrative operations for training and internship companies.

---

## 📌 Project Overview

The **Student Course and Internship Management System** is a centralized management platform that helps training institutes and internship companies manage their daily operations efficiently.

The system provides separate access for administrators and staff members, allowing authorized users to manage student records, courses, enrollments, payments, reports, and notifications.

The application is developed using React, TypeScript, Tailwind CSS, Python FastAPI, SQLAlchemy, and SQLite/MySQL.

**Project Type:** Full-Stack Web Application  
**Project Category:** AI-Assisted Software Development  
**Task Number:** 30 – Capstone Project  
**Application:** Student Course and Internship Management System

---

## 🎯 Problem Statement

Training and internship companies often manage student details, course registrations, fee payments, and progress tracking using spreadsheets or separate applications.

This creates several problems:

- Difficulty maintaining student records.
- Manual errors in payment calculations.
- Lack of centralized course management.
- Difficulty tracking student progress.
- Time-consuming report generation.
- Limited access control for staff members.

This project provides a centralized digital solution to overcome these challenges.

---

## 🎯 Objectives

- Develop a centralized student management platform.
- Automate course enrollment and progress tracking.
- Maintain accurate payment records.
- Calculate pending fees automatically.
- Provide secure admin and staff authentication.
- Generate useful management reports.
- Improve operational efficiency.
- Use AI responsibly throughout software development.

---

## ✨ Key Features

### 1. Authentication and Authorization
- Admin login.
- Staff login.
- Secure password hashing.
- JWT-based authentication.
- Protected application routes.
- Role-based access control.
- Secure logout.

### 2. Dashboard
Displays important business information:

- Total students.
- Total courses.
- Total enrollments.
- Active students.
- Completed courses.
- Total course fees.
- Collected payments.
- Pending payments.

### 3. Student Management
- Add new students.
- Edit student information.
- Delete student records.
- Automatic student ID generation.
- Contact information management.
- Course enrollment.
- Student status management.
- Search and filtering.

### 4. Course Management
- Create new courses.
- Update course details.
- Course descriptions.
- Course duration.
- Course fees.
- Active and inactive course status.

### 5. Enrollment Management
- Enroll students in courses.
- Record enrollment dates.
- Set course start dates.
- Set expected completion dates.
- Track course progress.
- Update completion status.

### 6. Payment Management
- Record course fee payments.
- Calculate total paid amounts.
- Calculate pending balances.
- Maintain payment history.
- Record payment dates.
- Support different payment methods.
- Generate payment receipts.
- Prevent duplicate payment processing.

### 7. Student Status Management

Supported statuses:

- Registered.
- Active.
- On Hold.
- Completed.
- Dropped.

Authorized staff can update student status, with changes recorded for tracking and auditing.

### 8. Reports
- Student report.
- Course report.
- Enrollment report.
- Payment report.
- Pending payment report.
- Completed course report.

### 9. Notifications
- Pending payment reminders.
- Course completion reminders.
- Important student status updates.

### 10. Settings
- Company information.
- User management.
- Role permissions.
- Application configuration.

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Frontend | React |
| Programming Language | TypeScript |
| Styling | Tailwind CSS |
| Icons | Lucide Icons |
| Backend | Python FastAPI |
| API | REST API |
| ORM | SQLAlchemy |
| Database | SQLite / MySQL |
| Authentication | JWT |
| Password Security | Password Hashing |
| Backend Testing | Pytest |
| Frontend Testing | Vitest |
| UI Testing | React Testing Library |

---

## 🏗️ Application Architecture

The application follows a three-tier architecture.

```text
        USER
         |
         v
  REACT FRONTEND
  TypeScript + Tailwind CSS
         |
         v
     REST API
      FASTAPI
         |
         v
  BUSINESS LOGIC
      SERVICES
         |
         v
     SQLALCHEMY
         |
         v
   DATABASE
   SQLite / MySQL
```

### Architecture Components

**Frontend:** Handles the user interface, navigation, forms, dashboards, and API communication.

**Backend:** Handles authentication, authorization, validation, business logic, and API requests.

**Database:** Stores student information, courses, enrollments, payments, users, and application settings.

---

## 🗄️ Database Design

The application uses a relational database with the following major entities:

| Table | Purpose |
|---|---|
| users | Admin and staff accounts |
| students | Student information |
| courses | Course details |
| enrollments | Student course registrations |
| payments | Payment transactions |
| student_status_history | Student status changes |
| notifications | Application notifications |
| company_settings | Company configuration |

Foreign keys and database constraints maintain relationships and data integrity.

---

## 📁 Project Structure

```text
Task_30_Capstone_AI_Assisted_Product/
│
├── README.md
├── .env.example
├── .gitignore
├── learning_notes.md
├── ai_usage.md
│
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── layouts/
│       ├── services/
│       ├── hooks/
│       └── types/
│
├── backend/
│   └── app/
│       ├── main.py
│       ├── database.py
│       ├── models/
│       ├── schemas/
│       ├── routes/
│       ├── services/
│       └── auth/
│
├── database/
│   ├── schema.sql
│   └── seed_data.sql
│
├── tests/
│   ├── backend/
│   └── frontend/
│
├── docs/
│   ├── requirements.md
│   ├── architecture.md
│   ├── database_design.md
│   ├── api_documentation.md
│   ├── testing_report.md
│   ├── security_review.md
│   ├── deployment_guide.md
│   ├── ai_usage_report.md
│   └── demo_script.md
│
├── screenshots/
│
└── demo/
```

---

## ⚙️ Installation and Setup

### Prerequisites

Install the following:

- Python 3.10 or later.
- Node.js and npm.
- Git.
- SQLite or MySQL.

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project

```bash
cd Task_30_Capstone_AI_Assisted_Product
```

### 3. Backend Setup

Create a virtual environment:

```bash
cd backend
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install fastapi uvicorn sqlalchemy python-jose[cryptography] passlib[bcrypt] python-multipart pytest
```

Configure environment variables using the provided `.env.example` as a reference. Never commit actual credentials or secret keys.

Run the backend:

```bash
uvicorn app.main:app --reload
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### 4. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

Start the frontend:

```bash
npm run dev
```

Open the local frontend URL displayed in the terminal.

---

## 🧪 Testing

The project uses automated testing to verify important application modules.

### Backend Testing

```bash
pytest -v
```

### Frontend Testing

```bash
npm run test
```

### Important Test Scenarios

| Module | Test Scenarios |
|---|---|
| Authentication | Login, logout, invalid credentials |
| Authorization | Admin and staff permissions |
| Students | Create, read, update, delete |
| Courses | Course creation and modification |
| Enrollment | Student course registration |
| Payments | Payment entry and balance calculation |
| Reports | Report data accuracy |
| Validation | Invalid inputs and missing fields |
| Database | Persistence and transaction handling |

Refer to `docs/testing_report.md` for actual test results.

---

## 🔐 Security Measures

The application follows important security practices:

- JWT-based authentication.
- Secure password hashing.
- Role-based authorization.
- Protected API endpoints.
- SQLAlchemy ORM for database operations.
- Input validation using Pydantic.
- Database transactions for payment operations.
- Environment variables for sensitive configuration.
- Prevention of duplicate payment processing.
- Proper error handling.
- No hardcoded API keys or passwords.

Refer to `docs/security_review.md` for the security review.

---

## 📸 Screenshots

Application screenshots will be maintained in the `screenshots/` directory.

Suggested screenshots:

1. Login page.
2. Admin dashboard.
3. Student management page.
4. Course management page.
5. Enrollment page.
6. Payment management page.
7. Reports page.
8. Settings page.

*Add actual application screenshots after running and verifying the application.*

---

## 🚀 Deployment

The project includes deployment preparation for frontend, backend, and database configuration.

Refer to:

`docs/deployment_guide.md`

**Live Application:** Not published / Not yet verified.

A live deployment URL will be added only after successful deployment and verification.

**Demo Video:** Not yet available.

---

## 🎥 Demo Video Script

The demonstration is planned to cover:

1. Admin login.
2. Dashboard overview.
3. Student registration.
4. Course creation.
5. Student course enrollment.
6. Payment entry.
7. Payment balance verification.
8. Report generation.

Refer to `docs/demo_script.md`.

---

## 🤖 AI Usage Disclosure

AI tools were used as development assistants throughout this project.

### AI Assistance Included

- Requirements analysis.
- Application architecture planning.
- Database design suggestions.
- Frontend component development.
- Backend API development assistance.
- Debugging and error analysis.
- Test case generation.
- Documentation preparation.

### Human Review

AI-generated code and recommendations are reviewed before acceptance.

Important implementation decisions, database operations, authentication, authorization, payment calculations, and security-related changes require manual verification and testing.

Detailed information is available in:

`docs/ai_usage_report.md`

---

## 📚 What I Learned

Through this capstone project, I learned:

- How to plan and develop a full-stack application.
- How React communicates with FastAPI.
- How to design REST APIs.
- How to use SQLAlchemy for database operations.
- How to implement JWT authentication.
- How to implement role-based access control.
- How to manage student and course records.
- How to handle payment calculations accurately.
- How to write backend and frontend tests.
- How to review application security.
- How to use AI responsibly in software development.
- Why human review is important when using AI-generated code.

---

## 🏁 Conclusion

The Student Course and Internship Management System is designed to provide an efficient, secure, and centralized platform for training and internship management.

By integrating student management, course enrollment, payment tracking, reporting, and role-based access control, the application aims to reduce manual work and improve administrative efficiency.

This capstone demonstrates the practical application of full-stack development, software engineering principles, automated testing, security practices, and responsible AI-assisted development.

---

**Project:** Student Course and Internship Management System  
**Task:** 30 – Capstone: AI-Assisted Product  
**Category:** Full-Stack Development | AI-Assisted Software Engineering
