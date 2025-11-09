Employee Management System (Spring Boot + Thymeleaf + Bootstrap)

Description
A full-stack web application built using Spring Boot, Thymeleaf, and Bootstrap that allows employees to register, log in, and manage their profiles, while admins can perform CRUD operations (Create, Read, Update, Delete) on employee records.  
This project simplifies employee data management with a secure, intuitive, and responsive interface.

---

 Features
- Employee Registration & Login  
- Profile Update for Employee  
- Admin Dashboard for Employee CRUD  
- H2 In-memory Database (no setup required)  
- Responsive UI using Bootstrap  
- Session-based Authentication  

---

 Use Cases
| Use Case | Actor | Description |

| Employee Registration | Employee | Registers with personal details |
| Employee Login | Employee | Logs in using email & password |
| Create Employee | Admin | Adds a new employee |
| Read Employee | Employee/Admin | Views employee details |
| Update Employee | Employee/Admin | Edits profile information |
| Delete Employee | Admin | Deletes employee record |

---

Tech Stack
Backend: Spring Boot, Spring MVC, Spring Data JPA  
Frontend: Thymeleaf, HTML, CSS, Bootstrap 5  
Database: H2 (in-memory)  
Build Tool: Maven  
Language: Java 17+  

---

Folder Structure
Employee-MS/
├── src/
│   ├── main/
│   │   ├── java/in/chandan/ems/
│   │   │   ├── controller/
│   │   │   ├── entity/
│   │   │   ├── repository/
│   │   │   ├── service/
│   │   │   └── EmployeeMsApplication.java
│   │   └── resources/
│   │       ├── templates/
│   │       ├── static/css/
│   │       └── application.properties
├── pom.xml
└── README.md

---

Screenshots

Home Page
<img width="860" height="340" alt="image" src="https://github.com/user-attachments/assets/38e0cbe9-ef2b-495c-ab47-cb15698fc270" />

---
Admin Page
<img width="1713" height="523" alt="image" src="https://github.com/user-attachments/assets/f1f7dd03-1307-4f63-a0be-995ce9a80e08" />

---
Employee Page

<img width="1710" height="595" alt="image" src="https://github.com/user-attachments/assets/0f212ea0-94ed-433a-8a00-4cb7506bafd6" />




