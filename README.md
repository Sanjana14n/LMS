# LMS
Learning Management System (LMS)

The Learning Management System (LMS) is a web-based academic management platform developed using Flask (Python) and Oracle Database. This project provides a centralized system for managing courses, assignments, students, submissions, and grades. It implements role-based access control, allowing administrators and students to interact with the system according to their respective permissions. The primary objective of this project is to demonstrate backend development, database integration, session management, and structured web application design.

The system supports two main user roles: Administrator and Student. The Administrator has full control over the academic workflow, including adding and managing courses, creating assignments, registering students, assigning grades, and monitoring student submissions. The admin dashboard provides a statistical overview of total courses, assignments, students, and submissions, enabling efficient system management. The Student role allows users to log in securely, view available assignments, submit their work, and check their grades. The student dashboard provides a personalized summary of academic activity, including total courses, assignments, and submission count.

The application uses Flask for routing and session handling, Oracle Database for storing structured academic data, and Bootstrap for creating a clean and responsive user interface. Database tables include STUDENTS, COURSES, ASSIGNMENTS, SUBMISSIONS, and GRADES, which together manage the complete academic lifecycle within the system.

This project is developed for academic and learning purposes, focusing on demonstrating CRUD operations, role-based authentication, database connectivity using oracledb, and structured backend logic. Future improvements may include password encryption, file upload support for assignments, graphical dashboards, and deployment to a cloud environment.
