# Tricol - Supplier Management System

A Spring MVC-based web application for managing suppliers (Gestion des Fournisseurs) built with Java, Spring Framework, and PostgreSQL.

## 📋 Table of Contents
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [API Endpoints](#api-endpoints)
- [Database Schema](#database-schema)
- [Usage Examples](#usage-examples)
- [Project Structure](#project-structure)
- [Contributing](#contributing)

## ✨ Features

- **Complete CRUD operations** for supplier management
- **RESTful API** endpoints
- **PostgreSQL database** integration
- **Spring Data JPA** for data persistence
- **Custom query methods** for advanced search
- **Transaction management** with Spring
- **Maven-based** project structure

## 🛠 Technology Stack

- **Java 17**
- **Spring Framework 7.0.0-RC1**
  - Spring Core
  - Spring MVC
  - Spring Data JPA
- **Hibernate 6.2.7.Final** (JPA implementation)
- **PostgreSQL 42.7.3** (Database)
- **Maven 3.x** (Build tool)
- **Jakarta Servlet API 6.0.0**
- **Jackson 2.17.2** (JSON processing)

## 📋 Prerequisites

Before running this application, make sure you have:

- **Java 17** or higher installed
- **Maven 3.6+** installed
- **PostgreSQL 12+** installed and running
- **Git** for version control

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/MohammedElmostaine/Tricol.git
   cd Tricol
   ```

2. **Set up PostgreSQL database**
   ```sql
   CREATE DATABASE tricoledb11;
   CREATE USER postgres WITH PASSWORD '123456';
   GRANT ALL PRIVILEGES ON DATABASE tricoledb11 TO postgres;
   ```

3. **Build the project**
   ```bash
   mvn clean compile
   ```

4. **Package the application**
   ```bash
   mvn clean package
   ```

## ⚙️ Configuration

### Database Configuration

Update the database configuration in `src/main/resources/applicationContext.xml`:

```xml
<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
    <property name="driverClassName" value="org.postgresql.Driver" />
    <property name="url" value="jdbc:postgresql://localhost:5432/tricoledb11" />
    <property name="username" value="your_username" />
    <property name="password" value="your_password" />
</bean>
```

### Application Properties

The application uses Hibernate with the following settings:
- **Dialect**: PostgreSQL
- **DDL**: Update (creates/updates tables automatically)
- **Show SQL**: Enabled for development
- **Format SQL**: Enabled for readability

## 📡 API Endpoints

### Supplier Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/fournisseurs` | Create a new supplier |
| `GET` | `/fournisseurs` | Get all suppliers |
| `GET` | `/fournisseurs/{id}` | Get supplier by ID |
| `PUT` | `/fournisseurs/{id}` | Update supplier |
| `DELETE` | `/fournisseurs/{id}` | Delete supplier |
| `GET` | `/fournisseurs/nom?nom={name}` | Search suppliers by name |
| `GET` | `/fournisseurs/email?email={email}` | Find supplier by email |

### Request/Response Examples

#### Create Supplier
**POST** `/fournisseurs`
```json
{
    "ice": "1234567890123456",
    "nom": "Mohammed Elmostaine",
    "societe": "Tricol Technologies",
    "adresse": "123 Rue Principale, Casablanca",
    "telephone": "+212612345678",
    "email": "mohammed@tricol.com",
    "ville": "Casablanca"
}
```

#### Get All Suppliers
**GET** `/fournisseurs`
```json
[
    {
        "id": 1,
        "ice": "1234567890123456",
        "nom": "Mohammed Elmostaine",
        "societe": "Tricol Technologies",
        "adresse": "123 Rue Principale, Casablanca",
        "telephone": "+212612345678",
        "email": "mohammed@tricol.com",
        "ville": "Casablanca"
    }
]
```

## 🗄️ Database Schema

### Fournisseur Table

```sql
CREATE TABLE fournisseur (
    id SERIAL PRIMARY KEY,
    ice VARCHAR(20) UNIQUE NOT NULL,
    nom VARCHAR(255) NOT NULL,
    societe VARCHAR(100) NOT NULL,
    adresse VARCHAR(255),
    telephone VARCHAR(20),
    email VARCHAR(255) UNIQUE NOT NULL,
    ville VARCHAR(255)
);
```

### Field Descriptions

- **id**: Auto-generated primary key
- **ice**: Unique business identifier (ICE number)
- **nom**: Supplier contact name
- **societe**: Company name
- **adresse**: Business address
- **telephone**: Contact phone number
- **email**: Email address (unique)
- **ville**: City location

## 💡 Usage Examples

### Starting the Application

1. **Deploy to Application Server**
   ```bash
   # Copy the WAR file to your servlet container (Tomcat, etc.)
   cp target/fourniTech-1.0-SNAPSHOT.war $CATALINA_HOME/webapps/
   ```

2. **Access the Application**
   ```
   http://localhost:8080/fourniTech-1.0-SNAPSHOT/
   ```

### Testing API Endpoints

```bash
# Create a new supplier
curl -X POST http://localhost:8080/fourniTech-1.0-SNAPSHOT/fournisseurs \
  -H "Content-Type: application/json" \
  -d '{
    "ice": "1234567890123456",
    "nom": "Test User",
    "societe": "Test Company",
    "adresse": "Test Address",
    "telephone": "123456789",
    "email": "test@example.com",
    "ville": "Test City"
  }'

# Get all suppliers
curl -X GET http://localhost:8080/fourniTech-1.0-SNAPSHOT/fournisseurs

# Search by name
curl -X GET "http://localhost:8080/fourniTech-1.0-SNAPSHOT/fournisseurs/nom?nom=Test User"
```

## 📁 Project Structure

```
src/
├── main/
│   ├── java/com/tricol/
│   │   ├── App.java                          # Main application class
│   │   ├── controller/
│   │   │   └── fournisseurController.java    # REST controller
│   │   ├── entity/
│   │   │   └── fournisseur.java             # JPA entity
│   │   ├── repository/
│   │   │   └── fournisseurRepository.java   # Data repository
│   │   └── service/
│   │       └── fournisseurService.java      # Business logic
│   ├── resources/
│   │   └── applicationContext.xml           # Spring configuration
│   └── webapp/
│       ├── index.jsp                        # Welcome page
│       └── WEB-INF/
│           └── web.xml                      # Web application config
└── target/                                  # Build output directory
```

## 🏗️ Architecture

The application follows a layered architecture pattern:

```
┌─────────────────┐
│   Controller    │  ← REST API endpoints
├─────────────────┤
│    Service      │  ← Business logic
├─────────────────┤
│   Repository    │  ← Data access layer
├─────────────────┤
│     Entity      │  ← Data models
├─────────────────┤
│    Database     │  ← PostgreSQL
└─────────────────┘
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 Development Notes

- The application uses XML-based Spring configuration
- Hibernate is configured to automatically update the database schema
- All database operations are transactional
- The project follows standard Maven directory structure
- JPA entities use Jakarta Persistence API

## 🐛 Troubleshooting

### Common Issues

1. **Database Connection Issues**
   - Verify PostgreSQL is running
   - Check database credentials in `applicationContext.xml`
   - Ensure database `tricoledb11` exists

2. **Build Issues**
   - Ensure Java 17 is installed and configured
   - Run `mvn clean compile` to refresh dependencies

3. **Deployment Issues**
   - Check servlet container logs
   - Verify WAR file is properly deployed
   - Ensure all dependencies are included

## 📄 License

This project is developed for educational and demonstration purposes.

## 👥 Authors

- **Mohammed Elmostaine** - [GitHub Profile](https://github.com/MohammedElmostaine)

---

**Built with ❤️ using Spring Framework and Java**