<div align="center">

#  DetectiveStoriesDB

### A detective-themed ASP.NET MVC web application with interactive investigations, database-driven gameplay, and an integrated administration panel.

![Platform](https://img.shields.io/badge/.NET-Framework-blue)
![ASP.NET MVC](https://img.shields.io/badge/ASP.NET-MVC%205-purple)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-red)
![License](https://img.shields.io/badge/License-Educational-green)

</div>

---

#  Overview

**DetectiveStoriesDB** is a detective-themed web application developed as a university diploma project using **ASP.NET MVC** and **Microsoft SQL Server**.

Instead of focusing on traditional CRUD operations, the application delivers an immersive detective experience where players solve criminal investigations through logical thinking, evidence analysis, suspect interrogation and an integrated command terminal.

The project also includes a complete administration panel for managing users, detective cases and game content.

---

#  Features

##  Player

- Secure Registration & Login
- SHA-256 Password Hashing + Salt
- Save & Continue Progress
- Interactive Detective Cases
- Evidence Collection
- Character Investigation
- Vehicle Investigation
- Interactive Command Terminal
- Animated 3D Book
- User Profile

---

##  Administrator

- User Management
- Progress Monitoring
- Detective Case Management
- Evidence Management
- NPC Management
- Vehicle Management
- Question Management
- Terminal Command Management
- Role-Based Access

---

#  Technology Stack

##  Back-end

- C#
- ASP.NET MVC 5
- ADO.NET Entity Data Model (Database First)
- Entity Framework
- LINQ
- Microsoft SQL Server

##  Front-end

- HTML5
- CSS3
- JavaScript
- jQuery
- AJAX

---

#  Project Architecture

```
User
   │
View
   │
Controller
   │
Service Layer
   │
EDMX Model
   │
Microsoft SQL Server
```

The application follows the **ASP.NET MVC** architectural pattern.

Business logic is separated into dedicated **Service** classes accessed through **Interfaces**, making the application easier to maintain, extend and test.

---

#  Database

The project uses **Microsoft SQL Server** together with the **Database First** approach.

Inside the **Database** folder you will find two SQL scripts:

-   SQL script to create DetectiveStoriesDB (Schema Only)
-   SQL script to create DetectiveStoriesDB (Schema and Data)

> **Recommended:** Use the **Schema and Data** script because it contains all required demo content.

Included demo data:

- Users
- Detective Cases
- Investigation Steps
- Evidence
- NPC Characters
- Vehicles
- Questions
- Terminal Commands

---

#  Getting Started

## Requirements

- Visual Studio 2022
- .NET Framework
- Microsoft SQL Server
- SQL Server Management Studio *(optional)*

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/DetectiveStoriesDB.git
```

### 2. Create the database

Execute:

```
SQL script to create DetectiveStoriesDB (Schema and Data)
```

### 3. Configure Connection String

Update the SQL Server connection string inside the project.

### 4. Restore NuGet Packages

### 5. Build & Run

---

#  Security

The application implements:

- SHA-256 Password Hashing
- Salt Generation
- Authentication
- Authorization
- Session Management
- Role-Based Access Control

---

#  Future Improvements

Some ideas for future development:

- More Detective Cases
- Additional NPC Interactions
- Improved Terminal System
- Achievement System
- AI-assisted Conversations
- Responsive Mobile Interface
- Cloud Deployment
- Enhanced Security

---

#  Authors

Developed as a university diploma project.

### Back-end

**Dragan Draganov**

### Front-end

**Stanislava Taneva**

---

#  License

This project is published for **educational and demonstration purposes**.

---

#  Acknowledgements

Special thanks to everyone who contributed to the development of this project.

---

<div align="center">

###  If you like the project, consider giving it a star!

</div>
