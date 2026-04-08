# Student Management System API

## Project Description
This project is a Student Management System Web API built using ASP.NET Core.  
It provides CRUD operations for managing student data with JWT-based authentication.

## Features
- JWT Authentication
- Swagger API Documentation
- Layered Architecture (Controller, BAL, DAL)
- Global Exception Handling using Middleware
- Logging using ILogger
- CRUD Operations (Add, Update, Delete, Get)

## Technologies Used
- ASP.NET Core Web API
- C#
- SQL Server
- ADO.NET
- Swagger
- JWT Authentication

## Project Structure
StudentManagementSystem
- Controllers
- BAL
- DAL
- MODEL
- Middleware
- Program.cs
- appsettings.json


##Package Install
Microsoft.AspNetCore.Authentication.JwtBearer

## Authentication
JWT authentication is implemented.

Login API:
POST /api/Auth/Login

After login, use the token in headers : Authorization: Bearer YOUR_TOKEN

## API Endpoints

Auth : POST /api/Auth/Login

Student:
GET /api/StudentCtrl/GetAllStudent  
POST /api/StudentCtrl/AddNewStudent  
PUT /api/StudentCtrl/UpdateStudent  
DELETE /api/StudentCtrl/DeleteStudent  

## How to Run

1. Clone the repository:
git clone https://github.com/your-username/your-repo-name.git
2. Open project in Visual Studio
3. Update connection string in appsettings.json
4. Run the project
5. Open Swagger:
https://localhost:7009/swagger


