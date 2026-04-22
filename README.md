# Student-Management-System
1. Introduction
1.1 Purpose
This document describes the complete technical design and development process of the Student Management System (SMS).
The system is designed to manage student information, courses, and academic records using full-stack development.
It demonstrates:
CRUD operations
REST API development
MongoDB schema design
Role-based authentication
Frontend + Backend integration
1.2 Target Audience
College Admin
Faculty Members
Students
Developers learning full-stack development
1.3 Learning Outcomes
Node.js & Express API creation
MongoDB database design
JWT Authentication
Role-Based Access Control (RBAC)
Frontend integration with backend
Complete CRUD implementation
2. System Overview
2.1 User Roles
Role | Description
Admin | Manages students and faculty
Faculty | Views student details & updates marks
Student | Views own profile & academic details
2.2 Core Features
Student Registration
Student Login
Add / Update / Delete Student
View Student List
Course Management
Marks Management
Role-based Dashboard
3. High-Level Architecture
[ Frontend (React / Angular) ]
      |
    REST API
      |
[ Node.js + Express ]
      |
    [ MongoDB ]
Key Concept:
Frontend communicates with backend using REST APIs.
Backend handles business logic and connects to MongoDB.

4. Database Design
4.1 Database
MongoDB (Local or Atlas)
ODM: Mongoose
4.2 Collections
4.2.1 users
{
  "_id": "ObjectId",
  "name": "string",
  "email": "string",
  "password": "string",
  "role": "admin | faculty | student",
  "department": "string",
  "createdAt": "Date",
  "updatedAt": "Date"
}
Index:
email (unique)
4.2.2 students
{
  "_id": "ObjectId",
  "rollNo": "string",
  "name": "string",
  "department": "string",
  "year": "number",
  "marks": [
    {
      "subject": "string",
      "score": "number"
    }
  ],
  "createdAt": "Date"
}

Index:

rollNo (unique)
4.2.3 courses
{
  "_id": "ObjectId",
  "courseName": "string",
  "courseCode": "string",
  "credits": "number"
}
5. Backend Design (Node.js + Express)
5.1 Technology Stack
Node.js
Express.js
MongoDB
Mongoose
JWT Authentication
bcrypt (password hashing)
5.2 Backend Folder Structure
backend/
│── src/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   └── app.js
│── .env
│── package.json
5.3 Authentication Flow
User registers
Password is hashed using bcrypt
User logs in
JWT token is generated
Token is verified for protected routes
5.4 API Endpoints
Auth APIs
Method | Endpoint | Description
POST | /auth/register | Register user
POST | /auth/login | Login user
Student APIs
Method | Endpoint | Description
POST | /students | Add student
GET | /students | Get all students
GET | /students/:id | Get single student
PUT | /students/:id | Update student
DELETE | /students/:id | Delete student
Course APIs
Method | Endpoint | Description
POST | /courses | Add course
GET | /courses | Get courses
5.5 Role-Based Access Control
Admin → Full access
Faculty → View & update marks
Student → View own details only
Middleware checks:
req.user.role === "admin"
6. Frontend Design
6.1 Tech Stack
React (or Angular)
Axios / HttpClient
React Router
6.2 Key Pages
Login Page
Admin Dashboard
Faculty Dashboard
Student Dashboard
Add Student Page
View Students Page
7. Security Considerations
JWT-based authentication
Password hashing
Role validation middleware
Input validation
Protected routes
8. Development Workflow
Design database first
Create models
Implement CRUD APIs
Test using Postman
Connect frontend
Implement authentication
Final testing
9. Future Enhancements
Attendance Management
Result Generation System
Email Notifications
Report Download (PDF)
Multi-college support
10. Conclusion
The Student Management System is a full-stack web application that demonstrates real-world backend development using Node.js, Express, and MongoDB along with secure authentication and complete CRUD operations.
It helps manage student records efficiently and showcases REST API development and role-based access control.
