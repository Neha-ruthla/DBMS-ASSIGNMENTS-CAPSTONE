# CampusConnect – Smart Internship Management System

CampusConnect is a web-based application developed to make the internship management process easier for students, administrators and companies. It provides a common platform where students can explore internship opportunities, apply for internships and track their application status.

The system also provides an Admin workspace to manage student records, company details, internships, applications and interview information. The backend includes company-related registration and management APIs.

The main aim of this project is to reduce manual work and organize internship-related information in one place.

## Project Features

### 1. Admin Module
- Admin login with authentication.
- Dashboard to view students and application details.
- Manage student records.
- Add, update, view and delete company information.
- Manage internship opportunities.
- Manage student applications and interview records.
- View dashboard analytics and reports.
- Access calendar, notifications, profile and support pages.
- Protected Admin APIs for secure data management.

### 2. Student Module
- Student registration and login.
- View available internship opportunities.
- Apply for internships.
- Track submitted applications.
- View personal profile details.
- Save internships for later using browser local storage.

### 3. Company Module
- Company registration and login through backend APIs.
- Create and manage internship opportunities.
- View applicants and manage application-related information.
- Access company-specific operations through protected APIs.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML, CSS | Page structure and styling |
| JavaScript | Application functionality |
| React.js | Frontend development |
| Vite | Frontend development and build tool |
| Node.js | Backend runtime environment |
| Express.js | REST API development |
| MySQL | Database management |
| MySQL2 | Database connectivity |
| JWT | User authentication |
| bcryptjs | Password hashing |
| Recharts | Dashboard charts and analytics |
| Git & GitHub | Version control and project management |
| Railway | Backend and database deployment |
| Vercel | Frontend deployment |

## Database Tables

The project uses MySQL to store and manage internship-related records.

The main database tables are:

- **students** – Stores student details.
- **companies** – Stores company information.
- **internships** – Stores internship opportunities.
- **applications** – Maintains student internship applications.
- **interviews** – Stores interview-related details.
- **skills** – Stores available skills.
- **internship_skills** – Maintains the relationship between internships and skills.
- **users** – Stores login credentials and user roles for authentication.

## Project Structure

```text
CampusConnect/
├── server.js                 # Express app, REST endpoints, CORS and health check
├── auth.routes.js            # Registration, login, JWT authentication
├── db.js                     # MySQL connection pool
├── create-admin.js           # Creates the initial Admin account
├── reset-admin-password.js  # Admin password reset utility
├── schema_additions.sql      # Additive users-table migration
├── package.json
├── .env.example
├── .gitignore
├── README.md
├── README_SETUP.md
└── frontend/
    ├── index.html
    ├── package.json
    ├── vite.config.js
    └── src/
        ├── main.jsx
        ├── App.jsx
        ├── App.css
        ├── Analytics.jsx
        ├── Analytics.css
        ├── index.css
        └── assets/
```

## Installation and Setup

### Prerequisites

Before running the project, make sure the following are installed:

- Node.js
- npm
- MySQL Server
- MySQL Workbench (optional)

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

Move into the project folder:

```bash
cd CampusConnect
```

### 2. Install Backend Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory using `.env.example` as a reference.

Add the required database credentials, JWT secret and Admin account details.

Do not upload the `.env` file to GitHub.

### 4. Setup the Database

1. Open MySQL Workbench.
2. Create a database named `SmartInternshipDB`.
3. Make sure the required core tables are available.
4. Run `schema_additions.sql` to create the authentication-related users table.
5. Check that the database tables have been created successfully.

### 5. Create Admin Account

Run the following command from the project root:

```bash
npm run admin
```

This command creates the initial Admin account using the environment variables configured in the `.env` file.

### 6. Install Frontend Dependencies

Move into the frontend directory:

```bash
cd frontend
```

Install the required packages:

```bash
npm install
```

### 7. Start the Application

Start the backend from the root project directory:

```bash
npm start
```

Open another terminal and move to the frontend directory:

```bash
npm run dev
```

The frontend will normally run at:

```text
http://localhost:5173
```

The backend runs at:

```text
http://localhost:3000
```

## Deployment

The project is deployed using Railway and Vercel.

### Backend and Database – Railway

Railway is used to host the Node.js backend and MySQL database.

The backend provides REST APIs for authentication, student management, internships, applications and other project operations.

### Frontend – Vercel

Vercel is used to deploy the React frontend.

The frontend communicates with the deployed backend through the configured API URL.

The `VITE_API_URL` environment variable is used to connect the frontend with the backend.

## Testing

The following operations can be checked while testing the project:

1. Check whether the backend server is running.
2. Verify the database connection.
3. Register and log in as a student.
4. Log in as an Admin.
5. Add and update student records.
6. Create and manage internship records.
7. Submit an internship application.
8. Check the application status.
9. Verify that the updated records are stored in MySQL.
10. Check access restrictions for different user roles.

## Security and Data Management

- Passwords are stored using bcryptjs hashing.
- JWT is used for authentication.
- Role-based authorization is implemented for protected routes.
- Parameterized SQL queries are used for database operations.
- Environment variables are used to store sensitive configuration details.
- CORS is configured to allow communication between the deployed frontend and backend.

## Future Improvements

Some features that can be added in future versions include:

- Email notifications for application updates.
- Resume upload and management.
- Advanced internship recommendation based on student skills.
- Company dashboard in the frontend.
- Advanced reports and data export.
- Improved search and filtering options.

## Conclusion

CampusConnect provides a structured way to manage internship-related activities within a college environment. It brings student information, company details, internship opportunities, applications and interview records together in one application.

Working on this project helped in understanding frontend and backend development, REST API integration, database connectivity, authentication and deployment. It also provided practical experience in connecting different technologies to develop a complete web-based application.

---

**Developed as an Academic Project**

**Project Name:** CampusConnect – Smart Internship Management System
