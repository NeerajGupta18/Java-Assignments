<h1 align="center">☕ Java Assignments — MPJ Coursework</h1>
<p align="center"><em>Core Java and object-oriented programming, from a first class to a JSP + Servlet + MySQL web app, completed at MIT World Peace University.</em></p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-OOP-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/JSP%20%2B%20Servlet-web%20app-007396?style=for-the-badge" />
  <img src="https://img.shields.io/badge/MySQL-JDBC-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Tomcat-deploy-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black" />
  <img src="https://img.shields.io/badge/ASSIGNMENTS-5%2F5-2ea44f?style=for-the-badge" />
  <img src="https://img.shields.io/badge/STATUS-COMPLETE-2ea44f?style=for-the-badge" />
</p>

---

## 📌 Overview

Java programming assignments from the **MPJ** course at **MIT World Peace University**. Each folder is a standalone
assignment that demonstrates one Java / OOP concept, in the order they were taught: classes and objects,
inheritance, method overloading and overriding, exception handling, and finally **EmployeeApp**, a small web
application that saves employees to MySQL through a Servlet.

---

## ✅ What's built

| # | Assignment | Concept | Files | What it does |
|---|------------|---------|-------|--------------|
| 1 | 🎓 [MPJ Assignment 1](<MPJ Assignment 1>) | Classes & objects | `student_info.java` | A `Student` class that calculates a percentage and prints the result |
| 2 | 👔 [MPJ Assignment 2](<MPJ Assignment 2>) | Inheritance | `inheritance.java` | `Employee` with `FullTimeEmployee` and `InternEmployee` subclasses, each calculating salary its own way |
| 3 | 🏔️ [MPJ Assignment 3](<MPJ Assignment 3>) | Overloading & overriding | `method_overloading_shapes.java`, `method_overriding_hillstations.java` | `area()` overloaded for different shapes; hill stations (Manali, Mussoorie, Mahabaleshwar, Shimla) overriding `famousfood()` and `famousfor()` |
| 4 | 🏦 [MPJ Assignment 4](<MPJ Assignment 4>) | Exception handling | `exception_handling_banking_system.java` | A menu-driven bank system with a custom `BankException` |
| 5 | 🗂️ [MPJ Assignment 5](<MPJ Assignment 5/EmployeeApp>) | Web app with JDBC | `EmployeeApp/` | A JSP registration form posts to `EmployeeServlet`, which inserts the employee into MySQL with a prepared statement and shows a success page |

---

## 1. Quick start

### Assignments 1 to 4 (console programs)

```bash
cd "MPJ Assignment 1"
javac student_info.java
java student_info
```

Some files declare a public class with a different name from the file (for example `inheritance.java` declares
`InheritanceDemo`). Rename the file to match the public class, or remove the `public` modifier, before compiling.

### Assignment 5 (EmployeeApp)

1. Run `db_setup.sql` in MySQL to create `employee_db` and the `employee` table.
2. Put your MySQL password in `src/com/employee/DBConnection.java`.
3. Add `mysql-connector-java-8.0.13.jar` to the `lib/` folder.
4. Import the project into Eclipse as a **Dynamic Web Project**.
5. Deploy on **Apache Tomcat** and open `http://localhost:8080/EmployeeApp/index.jsp`.

---

## 📁 Project structure

```
Java-Assignments/
├── MPJ Assignment 1/   student_info.java
├── MPJ Assignment 2/   inheritance.java
├── MPJ Assignment 3/   method_overloading_shapes.java · method_overriding_hillstations.java
├── MPJ Assignment 4/   exception_handling_banking_system.java
└── MPJ Assignment 5/
    └── EmployeeApp/
        ├── src/com/employee/   DBConnection.java · EmployeeServlet.java
        ├── WebContent/         index.jsp · success.jsp · WEB-INF/web.xml
        ├── db_setup.sql
        └── README.txt
```

---

## 📍 Project status

- ✅ All 5 assignments complete

---

<p align="center">Built with ☕ and 🧠 by <a href="https://github.com/NeerajGupta18">Neeraj Sudesh Gupta</a></p>
