# SQL Webhook Application

A Spring Boot application that automatically generates webhooks, processes SQL queries, and submits solutions with JWT authentication.

## Features

- **Automatic Startup Workflow**: No controller/endpoint triggers required - runs automatically on application start
- **PostgreSQL Integration**: Full database setup with sample data seeding
- **Dynamic SQL Execution**: Executes different SQL problems based on registration number (odd/even logic)
- **JWT Authentication**: Secure webhook submission with access tokens
- **REST API Integration**: Uses RestTemplate for external API communication

## Architecture

### Question Assignment Logic
- Registration number ending in **odd digits** → Question 1: Find highest salary not paid on 1st day of month
- Registration number ending in **even digits** → Question 2: Count younger employees by department

### Workflow Process
1. **Database Initialization**: Creates and seeds PostgreSQL tables (DEPARTMENT, EMPLOYEE, PAYMENTS)
2. **Webhook Generation**: POST to `https://bfhldevapigw.healthrx.co.in/hiring/generateWebhook/JAVA`
3. **SQL Processing**: Executes appropriate query based on REG12347 (odd → Question 1)
4. **Solution Submission**: POST solution to webhook URL with JWT token

## Database Schema

### DEPARTMENT Table
- `department_id` (Primary Key)
- `department_name` (HR, Finance, Engineering, Sales, Marketing, IT)

### EMPLOYEE Table  
- `emp_id` (Primary Key)
- `first_name`, `last_name`, `dob`, `gender`
- `department` (Foreign Key to DEPARTMENT)

### PAYMENTS Table
- `payment_id` (Primary Key, Auto-generated)
- `emp_id` (Foreign Key to EMPLOYEE)
- `amount`, `payment_time`

## Quick Start

### Prerequisites
- Java 17+
- PostgreSQL database
- Maven 3.6+

### Running the Application

1. **Set Environment Variables**:
   ```bash
   export DATABASE_URL="jdbc:postgresql://localhost:5432/your_database"
   ```

2. **Run with Maven**:
   ```bash
   mvn spring-boot:run
   ```

3. **Or run the JAR file**:
   ```bash
   java -jar target/sql-webhook-app-1.0.0.jar
   ```

### Configuration

Edit `src/main/resources/application.properties`:
```properties
# Update your registration details
webhook.reg-no=REG12347
webhook.name=Your Name
webhook.email=your.email@example.com
```

## Download Links

- **Source Code**: [GitHub Repository](https://github.com/yourusername/sql-webhook-app)
- **Executable JAR**: [Direct Download](https://github.com/yourusername/sql-webhook-app/raw/main/target/sql-webhook-app-1.0.0.jar)

## SQL Queries Implemented

### Question 1 (Odd Registration Numbers)
```sql
SELECT 
    p.amount as SALARY,
    CONCAT(e.first_name, ' ', e.last_name) as NAME,
    EXTRACT(YEAR FROM AGE(CURRENT_DATE, TO_DATE(e.dob, 'YYYY-MM-DD'))) as AGE,
    d.department_name as DEPARTMENT_NAME
FROM payments p
JOIN employees e ON p.emp_id = e.emp_id
JOIN departments d ON e.department = d.department_id
WHERE EXTRACT(DAY FROM p.payment_time) != 1
ORDER BY p.amount DESC
LIMIT 1
```

### Question 2 (Even Registration Numbers)
```sql
SELECT 
    e1.emp_id,
    e1.first_name,
    e1.last_name,
    d.department_name,
    COUNT(e2.emp_id) as YOUNGER_EMPLOYEES_COUNT
FROM employees e1
JOIN departments d ON e1.department = d.department_id
LEFT JOIN employees e2 ON e1.department = e2.department 
    AND TO_DATE(e2.dob, 'YYYY-MM-DD') > TO_DATE(e1.dob, 'YYYY-MM-DD')
GROUP BY e1.emp_id, e1.first_name, e1.last_name, d.department_name
ORDER BY e1.emp_id DESC
```

## API Endpoints

The application automatically makes these API calls on startup:

1. **Generate Webhook**:
   - **POST** `https://bfhldevapigw.healthrx.co.in/hiring/generateWebhook/JAVA`
   - **Body**: `{"name": "John Doe", "regNo": "REG12347", "email": "john@example.com"}`

2. **Submit Solution**:
   - **POST** `{webhook_url}` (received from step 1)
   - **Headers**: `Authorization: {access_token}`
   - **Body**: `{"finalQuery": "{generated_sql_query}"}`

## Building from Source

```bash
# Clone the repository
git clone https://github.com/yourusername/sql-webhook-app.git
cd sql-webhook-app

# Build the JAR file
mvn clean package

# Run the application
java -jar target/sql-webhook-app-1.0.0.jar
```

## Application Structure

```
src/main/java/com/webhook/
├── SqlWebhookApplication.java          # Main Spring Boot application
├── entity/                             # JPA entities
│   ├── Department.java
│   ├── Employee.java
│   └── Payment.java
├── repository/                         # Data access layer
│   ├── DepartmentRepository.java
│   ├── EmployeeRepository.java
│   └── PaymentRepository.java
├── service/                           # Business logic
│   ├── WebhookService.java           # API communication
│   ├── SqlService.java               # Query execution
│   └── DataInitializationService.java # Database seeding
├── startup/                           # Application startup
│   └── WebhookApplicationRunner.java # Main workflow
└── dto/                              # Data transfer objects
    ├── WebhookRequest.java
    ├── WebhookResponse.java
    └── SolutionRequest.java
```

## License

This project is available for educational and evaluation purposes.