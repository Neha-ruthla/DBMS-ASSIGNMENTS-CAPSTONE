# CampusConnect – Smart Internship Management System

**A Web-Based Internship Management Platform**

## Live Project Links

| Resource | Link |
|---|---|
| Live Application | https://dbms-capstone-six.vercel.app/ |
| Backend API | https://campusconnect-api-production-07c06932.up.railway.app/ |
| Backend Health Check | https://campusconnect-api-production-07c06932.up.railway.app/health |
| GitHub Repository | YOUR_GITHUB_REPOSITORY_LINK |

---

## 1. Project Overview

CampusConnect is a web-based Smart Internship Management System developed to organize and simplify internship-related activities within a college environment.

The platform provides a centralized system where students can explore available internship opportunities, submit applications and track their application status. It also provides an Admin workspace to manage student records, company details, internship opportunities, applications and interview information.

The backend includes authentication, database connectivity and company-related registration and management APIs. The application uses a relational MySQL database to maintain structured records and relationships between different entities.

The primary objective of CampusConnect is to reduce manual record management and bring important internship-related information together in one platform.

## 2. Project Objectives

- Develop a centralized platform for internship management.
- Maintain student, company and internship records in a structured database.
- Allow students to explore and apply for internship opportunities.
- Provide application tracking functionality.
- Enable administrators to manage internship-related records.
- Implement authentication and protected backend routes.
- Integrate the React frontend with REST APIs.
- Demonstrate practical implementation of database management and full-stack development.

## 3. Project Modules and Features

### 3.1 Admin Module

The Admin module provides access to the main internship management operations.

**Features:**

- Admin login with authentication.
- Dashboard displaying student and application information.
- View and manage student records.
- Add, update, view and delete company information.
- Create and manage internship opportunities.
- Manage student internship applications.
- Maintain interview-related records.
- View dashboard analytics and reports.
- Access calendar, notifications, profile and support pages.
- Protected Admin APIs for authorized data management.

### 3.2 Student Module

The Student module allows students to interact with available internship opportunities.

**Features:**

- Student registration and login.
- View available internship opportunities.
- Apply for internships.
- Track submitted applications.
- View personal profile information.
- Save internships for later using browser local storage.

### 3.3 Backend and Authentication

The backend handles API requests, authentication and communication with the MySQL database.

**Implemented backend components include:**

- User registration and login routes.
- JWT-based authentication.
- Password hashing using bcryptjs.
- Database connection using MySQL2.
- Protected routes and role-based authorization.
- Student and internship management APIs.
- Company-related registration and management APIs.
- Backend health-check endpoint.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | Styling and layout |
| JavaScript | Application functionality |
| React.js | Frontend development |
| Vite | Frontend development and build tool |
| Node.js | Backend runtime environment |
| Express.js | REST API development |
| MySQL | Relational database management |
| MySQL2 | Node.js and MySQL connectivity |
| JWT | Authentication and authorization |
| bcryptjs | Password hashing |
| Recharts | Dashboard charts and analytics |
| Git | Version control |
| GitHub | Source code management |
| Railway | Backend and database deployment |
| Vercel | Frontend deployment |

## 5. System Architecture

CampusConnect follows a frontend-backend-database architecture.

### Architecture Components

**1. Frontend Layer**

- Developed using React.js and Vite.
- Provides the user interface for Admin and Student operations.
- Sends API requests to the backend.
- Displays information received from the server.

**2. Backend Layer**

- Developed using Node.js and Express.js.
- Handles application logic and API requests.
- Performs authentication and authorization.
- Communicates with the MySQL database.

**3. Database Layer**

- Uses MySQL for structured data storage.
- Maintains student, company, internship and application records.
- Uses primary keys and foreign key relationships to maintain data consistency.

### Application Flow

```text
          User
           |
           v
    React Frontend
       (Vite)
           |
           | HTTP Requests
           v
    Express.js Backend
       (Node.js)
           |
           | MySQL Queries
           v
      MySQL Database
           |
           v
    Response to Frontend
```

## 6. Database Design

CampusConnect uses MySQL as its relational database management system.

The database contains eight main tables that organize information related to users, students, companies, internships and applications.

| Table Name | Description |
|---|---|
| `users` | Stores login credentials and user roles for authentication |
| `students` | Stores student information |
| `companies` | Stores company details |
| `internships` | Stores internship opportunity information |
| `applications` | Maintains student internship application records |
| `interviews` | Stores interview-related information |
| `skills` | Stores available skill records |
| `internship_skills` | Maintains relationships between internships and skills |

### Database Relationships

- A student can submit multiple internship applications.
- An internship can receive applications from multiple students.
- Companies are associated with internship opportunities.
- Applications connect students with internships.
- Interviews maintain information related to the application process.
- The `internship_skills` table connects internship records with required skills.
- The `users` table maintains authentication details and role information.

Primary keys and foreign key constraints are used to establish relationships and maintain referential integrity.

## 7. Project Structure

The following structure represents the main project files and directories:

```text
CampusConnect/
│
├── server.js
│   └── Express application, REST endpoints,
│       CORS configuration and health check
│
├── auth.routes.js
│   └── Registration, login and JWT authentication
│
├── db.js
│   └── MySQL database connection pool
│
├── create-admin.js
│   └── Initial Admin account creation
│
├── reset-admin-password.js
│   └── Admin password reset utility
│
├── schema_additions.sql
│   └── Authentication-related database migration
│
├── package.json
│
├── .gitignore
│
├── README.md
│
├── README_SETUP.md
│
└── frontend/
    │
    ├── index.html
    ├── package.json
    ├── vite.config.js
    │
    └── src/
        ├── main.jsx
        ├── App.jsx
        ├── App.css
        ├── Analytics.jsx
        ├── Analytics.css
        ├── index.css
        │
        └── assets/
```

## 8. Installation and Setup

Follow these steps to run CampusConnect locally.

### Prerequisites

Make sure the following software is installed:

- Node.js
- npm
- MySQL Server
- MySQL Workbench (optional)
- Git

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

Navigate to the project directory:

```bash
cd CampusConnect
```

### Step 2: Install Backend Dependencies

From the root project directory, run:

```bash
npm install
```

### Step 3: Configure Environment Variables

Create a `.env` file in the root directory.

Add the required configuration values according to your database and authentication setup.

Example:

```env
PORT=3000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=SmartInternshipDB

JWT_SECRET=your_secret_key
```

Use the actual environment variable names expected by `db.js` and the authentication files.

**Important:** Do not upload `.env` files or database passwords to GitHub.

### Step 4: Configure the Database

1. Open MySQL Workbench.
2. Create the database named `SmartInternshipDB`.
3. Import the project's core database tables.
4. Run `schema_additions.sql` to create the authentication-related users table, if it is not already present.
5. Verify that the required eight tables are available.
6. Check the database connection settings in the backend configuration.

### Step 5: Create the Initial Admin Account

Run the following command from the root directory:

```bash
npm run admin
```

This command executes the Admin creation utility using the configured environment variables.

### Step 6: Install Frontend Dependencies

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install the frontend dependencies:

```bash
npm install
```

### Step 7: Start the Application

Start the backend from the root project directory:

```bash
npm start
```

Start the frontend in a separate terminal:

```bash
cd frontend
npm run dev
```

The frontend development server normally runs at:

```text
http://localhost:5173
```

The backend runs on the port configured in the environment variables.

## 9. Deployment

The application is deployed using Vercel and Railway.

### Frontend Deployment – Vercel

The React frontend is deployed on Vercel.

Live URL:

https://dbms-capstone-six.vercel.app/

The frontend communicates with the backend using the configured `VITE_API_URL` environment variable.

### Backend Deployment – Railway

The Node.js and Express.js backend is hosted on Railway.

Backend URL:

https://campusconnect-api-production-07c06932.up.railway.app/

The backend provides API endpoints for authentication and internship management operations.

### Database Deployment – Railway MySQL

The MySQL database is hosted on Railway and connected to the backend through the configured database environment variables.

This allows the deployed backend to access and manage application records.

### Backend Health Check

The health-check endpoint can be used to verify whether the backend service is responding.

```text
https://campusconnect-api-production-07c06932.up.railway.app/health
```

Expected response:

```json
{
  "status": "ok",
  "service": "CampusConnect API"
}
```

## 10. Testing and Verification

The following operations can be used to verify the main project functionality:

| No. | Test Case | Expected Result |
|---|---|---|
| 1 | Open the deployed frontend | Application loads successfully |
| 2 | Access backend health endpoint | Backend returns a successful health response |
| 3 | Check database connection | Backend connects to MySQL |
| 4 | Student registration | Student account is registered |
| 5 | Student login | Valid credentials allow login |
| 6 | Admin login | Authorized Admin can access the Admin workspace |
| 7 | Manage student records | Student information can be managed |
| 8 | Manage company records | Company information can be managed |
| 9 | Manage internships | Internship records can be managed |
| 10 | Submit internship application | Application information is stored |
| 11 | Track application status | Submitted application information is displayed |
| 12 | Database verification | Updated records are reflected in MySQL |

## 11. Security and Data Management

The project uses the following security and data-management practices:

- Passwords are hashed using bcryptjs instead of being stored as plain text.
- JWT is used to authenticate users.
- Role-based authorization is applied to protected routes.
- Parameterized SQL queries are used for database operations.
- Environment variables are used for sensitive configuration.
- CORS is configured to support communication between the deployed frontend and backend.
- Database relationships help maintain consistency between related records.

## 12. Limitations and Future Improvements

The current system provides the core foundation for internship management. The following enhancements can be considered in future versions:

- Resume upload and document management.
- Email notifications for application updates.
- Internship recommendations based on student skills.
- A dedicated company dashboard in the frontend.
- Advanced search and filtering options.
- Application status notifications.
- Report generation and data export.
- Additional analytics for internship and application records.

## 13. Learning Outcomes

Developing CampusConnect provided practical experience in:

- Building a frontend application using React.js.
- Developing REST APIs using Node.js and Express.js.
- Connecting a backend application with MySQL.
- Designing relational database tables and relationships.
- Implementing authentication using JWT.
- Hashing passwords using bcryptjs.
- Managing environment variables and application configuration.
- Testing API endpoints and database operations.
- Deploying a frontend and backend application using Vercel and Railway.
- Managing source code using Git and GitHub.

## 14. Conclusion

CampusConnect provides a structured platform for managing internship-related activities in a college environment. It brings student records, company information, internship opportunities, applications and interview details into a centralized application.

The project demonstrates the integration of frontend development, backend API development, authentication and relational database management. It also provides practical experience in deploying and connecting different components of a full-stack web application.

---

**Project Name:** CampusConnect – Smart Internship Management System

**Project Type:** Academic Full-Stack Web Development Project

**Developed By:** Neha

**Course:** B.Tech – Computer Science and Engineering (AI & ML)
