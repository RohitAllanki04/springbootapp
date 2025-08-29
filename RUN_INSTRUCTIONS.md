# How to Run in VS Code and Push to GitHub

## Running in VS Code

### Prerequisites
1. **Install Java Development Kit (JDK) 17+**
   - Download from [Oracle JDK](https://www.oracle.com/java/technologies/downloads/) or [OpenJDK](https://openjdk.org/)
   - Set JAVA_HOME environment variable

2. **Install Maven**
   - Download from [Apache Maven](https://maven.apache.org/download.cgi)
   - Add Maven bin directory to PATH

3. **Install PostgreSQL**
   - Download from [PostgreSQL.org](https://www.postgresql.org/download/)
   - Create a database for the application

4. **VS Code Extensions**
   - Extension Pack for Java (Microsoft)
   - Spring Boot Extension Pack (Pivotal)

### Setup Steps

1. **Clone/Download the Project**
   ```bash
   git clone <your-repo-url>
   cd sql-webhook-app
   ```

2. **Open in VS Code**
   ```bash
   code .
   ```

3. **Configure Database Connection**
   
   Create `src/main/resources/application-local.properties`:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/your_database_name
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   spring.datasource.driver-class-name=org.postgresql.Driver
   
   spring.jpa.hibernate.ddl-auto=create-drop
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
   
   # Your webhook configuration
   webhook.base-url=https://bfhldevapigw.healthrx.co.in
   webhook.reg-no=REG12347
   webhook.name=Your Name
   webhook.email=your.email@example.com
   
   logging.level.com.webhook=DEBUG
   ```

4. **Run the Application**

   **Option A: Using VS Code**
   - Open `SqlWebhookApplication.java`
   - Click the "Run" button above the main method
   - Or press `F5` to debug

   **Option B: Using Terminal in VS Code**
   ```bash
   # Build the project
   mvn clean compile
   
   # Run with local profile
   mvn spring-boot:run -Dspring-boot.run.profiles=local
   ```

   **Option C: Using JAR file**
   ```bash
   # Build JAR
   mvn clean package
   
   # Run JAR
   java -jar target/sql-webhook-app-1.0.0.jar --spring.profiles.active=local
   ```

### Expected Output

When you run the application, you should see:
```
Starting SQL Webhook Application workflow...
Step 1: Initializing database with sample data
Inserted 6 departments
Inserted 10 employees  
Inserted 16 payment records
Step 2: Generating webhook URL and access token
Step 3: Executing SQL query for registration number: REG12347
Registration number REG12347 (last digits: 47) is odd - executing Question 1
Step 4: Submitting SQL solution to webhook
SQL Webhook Application workflow completed successfully!
```

## Pushing to GitHub

### Initial Setup

1. **Create GitHub Repository**
   - Go to [GitHub.com](https://github.com)
   - Click "New repository"
   - Name it `sql-webhook-app`
   - Set it as Public
   - Don't initialize with README (we already have one)

2. **Initialize Git in Your Project**
   ```bash
   # Navigate to project directory
   cd sql-webhook-app
   
   # Initialize git
   git init
   
   # Add all files
   git add .
   
   # Create initial commit
   git commit -m "Initial commit: Spring Boot SQL Webhook Application"
   ```

3. **Connect to GitHub Repository**
   ```bash
   # Add remote origin (replace with your actual repository URL)
   git remote add origin https://github.com/yourusername/sql-webhook-app.git
   
   # Push to GitHub
   git branch -M main
   git push -u origin main
   ```

### Making the JAR Downloadable

1. **Create a Release on GitHub**
   - Go to your repository on GitHub
   - Click "Releases" → "Create a new release"
   - Tag version: `v1.0.0`
   - Release title: `SQL Webhook Application v1.0.0`
   - Description: Brief description of the application
   - Upload the JAR file: `target/sql-webhook-app-1.0.0.jar`
   - Click "Publish release"

2. **Direct Download Link**
   
   After creating the release, your JAR will be available at:
   ```
   https://github.com/yourusername/sql-webhook-app/releases/download/v1.0.0/sql-webhook-app-1.0.0.jar
   ```

### Repository Structure

Your GitHub repository should look like this:
```
sql-webhook-app/
├── src/
│   └── main/
│       ├── java/com/webhook/...
│       └── resources/application.properties
├── target/
│   └── sql-webhook-app-1.0.0.jar
├── pom.xml
├── README.md
├── RUN_INSTRUCTIONS.md
└── .gitignore (create this)
```

3. **Create .gitignore File**
   ```bash
   # Create .gitignore
   cat > .gitignore << EOF
   target/
   !target/sql-webhook-app-1.0.0.jar
   .DS_Store
   .vscode/
   *.log
   *.tmp
   *.bak
   EOF
   ```

4. **Update Repository**
   ```bash
   git add .
   git commit -m "Add run instructions and gitignore"
   git push origin main
   ```

## Troubleshooting

### Common Issues

1. **Java Not Found**
   - Verify Java installation: `java -version`
   - Check JAVA_HOME: `echo $JAVA_HOME`

2. **Maven Not Found**
   - Verify Maven installation: `mvn -version`
   - Add Maven to PATH

3. **Database Connection Issues**
   - Ensure PostgreSQL is running
   - Verify database name, username, password
   - Check firewall settings

4. **Port Already in Use**
   - Spring Boot default port is 8080
   - Change port in application.properties: `server.port=8081`

### VS Code Java Issues

1. **Project Not Recognized as Java Project**
   - Reload VS Code: `Ctrl+Shift+P` → "Java: Reload Projects"
   - Check if Maven dependencies are downloaded

2. **Extensions Not Working**
   - Install "Extension Pack for Java"
   - Restart VS Code after installation

## Final Steps

1. **Test Your Setup**
   - Run the application locally
   - Verify all workflow steps complete successfully
   - Check database tables are created and populated

2. **Share Your Repository**
   - Public GitHub repository URL
   - Direct JAR download link from releases
   - Include README.md with clear instructions

Your Spring Boot application is now ready for development in VS Code and deployment via GitHub!