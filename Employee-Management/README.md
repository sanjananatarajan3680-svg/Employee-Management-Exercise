# Employee Management

A Spring Boot REST API for managing employee records. This is an **Employee Management** application, not a User Management application.

## Requirements
- Java 17 or later
- Maven 3.6+ (or use the Maven wrapper if you add one)
- VS Code with the Extension Pack for Java and Spring Boot Extension Pack

## Run in VS Code
1. Extract this project folder.
2. Open the `Employee-Management` folder in VS Code.
3. Open Terminal → New Terminal.
4. Run:

   ```bash
   mvn spring-boot:run
   ```

5. The application starts at `http://localhost:8080`.

## Employee fields
- `employeeId` (generated automatically)
- `firstName`
- `lastName`
- `email` (must be unique and valid)
- `department`
- `designation`
- `salary`

## REST API

Base URL: `http://localhost:8080/api/employees`

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/employees` | Add an employee |
| GET | `/api/employees` | Get all employees |
| GET | `/api/employees/{employeeId}` | Get one employee |
| PUT | `/api/employees/{employeeId}` | Update an employee |
| DELETE | `/api/employees/{employeeId}` | Delete an employee |

### Example: create an employee
Send this JSON to `POST http://localhost:8080/api/employees`:

```json
{
  "firstName": "Arun",
  "lastName": "Kumar",
  "email": "arun.kumar@example.com",
  "department": "Engineering",
  "designation": "Software Developer",
  "salary": 45000
}
```

Do not send `employeeId` when creating a record; the database generates it.

### Example: update an employee
Send the employee's complete updated details to `PUT http://localhost:8080/api/employees/1`.

### H2 database console
Open `http://localhost:8080/h2-console` while the application is running.
- JDBC URL: `jdbc:h2:mem:employeedb`
- User Name: `sa`
- Password: leave blank

The H2 database is in-memory, so its data is cleared when the application stops.

## Project structure

```text
Employee-Management/
├── pom.xml
├── README.md
└── src/
    ├── main/
    │   ├── java/com/example/employeemanagement/
    │   │   ├── EmployeeManagementApplication.java
    │   │   ├── controller/EmployeeController.java
    │   │   ├── exception/
    │   │   ├── model/Employee.java
    │   │   ├── repository/EmployeeRepository.java
    │   │   └── service/EmployeeService.java
    │   └── resources/application.properties
    └── test/java/com/example/employeemanagement/
```
