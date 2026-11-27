
# 🔍 LostLink – Lost & Found Management System

### Backend Application | Advanced Web Technology

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-FE0803?style=for-the-badge)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white)

---

## 📖 Project Overview

LostLink is a backend application designed around the management of lost and found items, connecting users through a structured digital platform.

The project explores how modern web technologies can simplify the process of reporting missing items, organizing found-item information, identifying potential matches, and facilitating communication between users.

Built with NestJS and TypeScript, LostLink follows a modular backend architecture supported by PostgreSQL, TypeORM, Redis, and REST API technologies.

The project serves as a practical implementation of advanced web development, relational database design, application architecture, authentication, and software engineering concepts.

---

## 🎯 Project Objectives

- Develop a structured lost and found management platform.
- Organize lost and found item reports.
- Manage item categories and category-specific attributes.
- Support potential matches between related reports.
- Establish communication between users.
- Design structured relational database models.
- Explore authentication and application security.
- Support notification and payment-related workflows.
- Implement modular backend architecture.
- Explore scalable and maintainable application development.
- Apply advanced web technology concepts to real-world problems.

---

## ✨ Core Application Modules

### 👤 User Management

- User entity modeling
- User information management
- Account-related data organization
- User relationships with application records

### 🔐 Authentication

- Dedicated authentication module
- JWT-based authentication architecture
- Authentication provider integration
- OAuth2 and OIDC configuration
- Bearer token authentication support

### 📋 Lost and Found Reports

- Lost and found item report modeling
- Report information management
- Report-specific attributes
- Location and area-related records
- Relationships between users and reports

### 📂 Categories and Dynamic Fields

- Item category management
- Category-specific fields
- Flexible item attribute modeling
- Category database seeding
- Category field constraints

### 🔍 Item Matching

- Dedicated matching module
- Relationships between item reports
- Potential lost and found item matching
- Match record management

### 🖼️ Report Images

- Dedicated report image module
- Image-related database entities
- Primary image constraints
- Static upload directory support

### 💬 Chat and Communication

- Dedicated chat module
- Conversation data modeling
- Message entity management
- Socket.IO and WebSocket dependencies
- Foundation for real-time communication

### 🔔 Notifications

- Dedicated notification module
- Notification record modeling
- Background job infrastructure
- Foundation for user activity notifications

### 💳 Payments

- Dedicated payment module
- Payment-related database entities
- Payment record organization
- Foundation for transaction-related workflows

### 📧 Email Infrastructure

- Dedicated mail directory
- Nodemailer dependency
- SMTP environment configuration
- Foundation for email-based communication

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| TypeScript | Primary programming language |
| Node.js | Server-side JavaScript runtime |
| NestJS | Modular backend framework |
| Express.js | HTTP application platform |
| PostgreSQL | Relational database |
| TypeORM | Object-relational mapping |
| Redis | In-memory data and queue infrastructure |
| Bull | Background job processing |
| Socket.IO | Real-time communication infrastructure |
| JWT | Token-based authentication |
| Passport.js | Authentication strategies |
| Argon2 | Password hashing dependency |
| Swagger | Interactive API documentation |
| Nodemailer | Email infrastructure |
| Multer | File upload dependency |
| Zod | Schema validation |
| Class Validator | Data validation |
| Helmet | HTTP security middleware |
| Docker | Application containerization |
| Docker Compose | Container configuration |
| pnpm | Dependency management |
| Jest | Testing framework |
| ESLint | Source code analysis |
| Prettier | Code formatting |
| Git and GitHub | Version control and documentation |

---

## 🏗️ Backend Architecture

LostLink is organized around a modular NestJS architecture.

The application separates business logic, configuration, database models, shared components, infrastructure providers, and application modules.

### Conceptual Architecture

    Client / Frontend Application
                 |
                 v
          HTTP / REST API
                 |
                 v
          NestJS Application
                 |
       Authentication Layer
                 |
                 v
          Feature Modules
                 |
        Business Logic Layer
                 |
                 v
         TypeORM Data Layer
                 |
                 v
            PostgreSQL

    Supporting Infrastructure:

    Redis       -> Queue Infrastructure
    Bull        -> Background Jobs
    Socket.IO   -> Communication
    Nodemailer  -> Email Infrastructure
    Swagger     -> API Documentation
    Docker      -> Containerization

This architectural approach supports separation of concerns, maintainability, reusable components, and future application expansion.

---

## 📂 Project Structure

    LostLink/
    |
    |-- backend/
        |
        |-- src/
        |   |-- @types/
        |   |-- common/
        |   |-- config/
        |   |-- database/
        |   |-- jobs/
        |   |-- mails/
        |   |-- modules/
        |   |-- providers/
        |   |-- script/
        |   |
        |   |-- app.controller.ts
        |   |-- app.module.ts
        |   |-- app.service.ts
        |   |-- main.ts
        |   |-- seeder.ts
        |
        |-- .env.example
        |-- .eslintrc.js
        |-- .gitignore
        |-- .nvmrc
        |-- .prettierignore
        |-- .prettierrc
        |-- Dockerfile
        |-- docker-compose.yml
        |-- nest-cli.json
        |-- package.json
        |-- pnpm-lock.yaml
        |-- pnpm-workspace.yaml
        |-- tsconfig.json
        |-- tsconfig.build.json
        |-- README.md

---

## 📁 Directory Responsibilities

| Directory | Responsibility |
|---|---|
| @types | TypeScript type definitions |
| common | Shared application components |
| config | Application configuration |
| database | Database entities and migrations |
| jobs | Background processing components |
| mails | Email-related components |
| modules | Feature-specific application logic |
| providers | External and infrastructure providers |
| script | Database and development utilities |
| main.ts | Application bootstrap |
| app.module.ts | Root application module |
| app.controller.ts | Root application controller |
| app.service.ts | Root application service |
| seeder.ts | Database seeding entry point |

---

## 🧩 Application Modules

| Module | Responsibility |
|---|---|
| Authentication | Authentication-related workflows |
| Users | User data and account entities |
| Categories | Item categories and dynamic fields |
| Reports | Lost and found report management |
| Report Images | Image information and report relationships |
| Matches | Potential item matching |
| Chat | Conversations and messages |
| Notifications | Notification-related records |
| Payments | Payment-related records |

---

## 🗄️ Database Design

LostLink uses PostgreSQL and TypeORM to organize application data through relational entities and database migrations.

### Database Components

| Entity / Table Area | Purpose |
|---|---|
| Users | User account information |
| Categories | Item classification |
| Category Fields | Category-specific attributes |
| Reports | Lost and found item information |
| Report Areas | Report location-related data |
| Report Attributes | Detailed item characteristics |
| Report Images | Images associated with reports |
| Matches | Relationships between matched reports |
| Payments | Payment-related records |
| Conversations | Communication sessions |
| Messages | User communication records |
| Notifications | User notification information |

### Conceptual Database Relationships

    Users
      |
      |-- Reports
      |     |-- Report Areas
      |     |-- Report Attributes
      |     |-- Report Images
      |     |-- Matches
      |
      |-- Conversations
      |     |-- Messages
      |
      |-- Notifications
      |
      |-- Payments

    Categories
      |
      |-- Category Fields

The relationship overview illustrates the intended application domains. Refer to the entity definitions and migrations for exact database relationships and constraints.

---

## 🔄 Database Migration System

The repository includes database migrations covering:

- User table creation
- Category and field creation
- Category data seeding
- Gadget-specific field seeding
- Additional category field seeding
- Report table creation
- Report area table creation
- Report attribute table creation
- Match table creation
- Payment table creation
- Conversation table creation
- Message table creation
- Notification table creation
- Category field unique constraints
- Report image table creation
- Report image primary unique index

The migration system supports structured and reproducible database schema management.

---

## 🔐 Authentication and Security Infrastructure

The backend includes authentication-related modules, configuration, and security dependencies.

### Security Components

- JWT authentication configuration
- Passport authentication strategies
- OAuth2 and OIDC configuration
- Argon2 password hashing dependency
- HTTP security headers through Helmet
- Cookie parsing middleware
- CORS configuration
- Request validation dependencies
- Rate-limiting dependencies
- Environment-based configuration
- HTTP request logging

These components provide a foundation for secure application development.

Security-sensitive workflows require proper configuration, implementation review, and testing before production deployment.

---

## 📡 API Documentation

LostLink integrates Swagger and OpenAPI for interactive API exploration.

After starting the application, access Swagger UI at:

[http://localhost:5001/api](http://localhost:5001/api)

Swagger can be used to:

- Explore registered API endpoints
- Inspect available HTTP methods
- Review request and response schemas
- Test API operations
- Configure bearer token authentication

The exact available endpoints depend on the application's registered controllers.

---

## ⚙️ Installation and Setup

### Prerequisites

Before running the backend, install the following:

- Node.js 22 or later recommended
- pnpm
- PostgreSQL
- Redis
- Git
- A suitable code editor
- Docker, if using containerization

Additional authentication and SMTP services may be required depending on the selected application workflows.

### Step 1: Clone the Repository

    git clone https://github.com/Masudur797/Advanced-Web-Technology-Project.git

### Step 2: Navigate to the Backend

    cd Advanced-Web-Technology-Project/LostLink/backend

### Step 3: Install Dependencies

    pnpm install

If pnpm is not installed:

    npm install -g pnpm

### Step 4: Configure Environment Variables

For Windows Command Prompt:

    copy .env.example .env

For PowerShell:

    Copy-Item .env.example .env

For Linux or macOS:

    cp .env.example .env

Update the .env file according to your local development environment.

---

## 🔧 Environment Configuration

The following example uses placeholder development values.

    NODE_ENV=development
    NODE_DB_ENV=development

    PORT=5001

    JWT_BEARER_SECRET=replace-with-a-secure-secret

    AUTH_SERVER_ISSUER=http://localhost:9000
    AUTH_SERVER_JWKS_URI=http://localhost:9000/oauth2/jwks

    FRONTEND_URL=http://localhost:3000
    CORS_ORIGINS=http://localhost:3000

    COOKIE_SECRET=replace-with-a-secure-cookie-secret

    DB_CLIENT=postgres
    DB_HOST=localhost
    DB_PORT=5432
    DB_DATABASE=lostlink_db
    DB_USER=postgres
    DB_PASSWORD=your_database_password

    REDIS_HOST=localhost
    REDIS_PORT=6379
    REDIS_URL=redis://localhost:6379

    MAILER_HOST=your_smtp_host
    MAILER_PORT=587
    MAILER_SECURE=false
    MAILER_USER=your_email
    MAILER_PASSWORD=your_email_password
    MAILER_FROM=your_email

### Important Security Notes

- Never commit the real .env file.
- Use strong and unique authentication secrets.
- Keep database credentials private.
- Protect SMTP credentials.
- Configure trusted CORS origins.
- Use separate development and production configurations.

---

## 🗃️ Database Setup

Start PostgreSQL and create a database matching the DB_DATABASE environment variable.

For example, execute the following SQL command using PostgreSQL or pgAdmin:

    CREATE DATABASE lostlink_db;

Run database migrations:

    pnpm run migration:run

If additional development seed data is required:

    pnpm run seeder:run:dev

Review the available seeders before running this command.

---

## ⚡ Redis Setup

Redis provides supporting infrastructure for background job processing.

To start Redis using Docker:

    docker run -d --name lostlink-redis -p 127.0.0.1:6379:6379 redis:7-alpine

Alternatively, start a locally installed Redis service.

Ensure that the Redis configuration in the .env file matches the running Redis instance.

---

## ▶️ Running the Application

### Development Mode

    pnpm run start:dev

### Standard Mode

    pnpm run start

### Debug Mode

    pnpm run start:debug

### Production Build

    pnpm run build

### Production Mode

    pnpm run start:prod

### Local Development URLs

| Service | Address |
|---|---|
| Backend Server | http://localhost:5001 |
| Swagger API | http://localhost:5001/api |
| Frontend Origin | http://localhost:3000 |
| PostgreSQL | localhost:5432 |
| Redis | localhost:6379 |

The addresses depend on the local environment configuration.

---

## 🐳 Docker Support

The backend includes Dockerfile and Docker Compose configuration for containerized application development.

Before starting the application with Docker:

1. Review the Dockerfile.
2. Configure the environment variables.
3. Ensure PostgreSQL and Redis are accessible.
4. Review the required external Docker network.
5. Configure HTTP port publishing if needed.

Create the external network if it does not already exist:

    docker network create app-network

Build and start the configured service:

    docker compose up --build

Stop the container:

    docker compose down

View application logs:

    docker compose logs -f

Note: The existing Docker Compose configuration requires environment-specific adjustments. It does not independently provision PostgreSQL or Redis.

---

## 🧪 Testing and Code Quality

The project includes scripts and dependencies for testing, formatting, and code quality analysis.

### Run Unit Tests

    pnpm run test

### Watch Mode

    pnpm run test:watch

### Test Coverage

    pnpm run test:cov

### End-to-End Tests

    pnpm run test:e2e

### Code Formatting

    pnpm run format

### Linting

    pnpm run lint

Test commands require the corresponding test files and configuration to be available.

---

## 💻 Available Development Commands

| Command | Description |
|---|---|
| pnpm install | Install project dependencies |
| pnpm run start | Start the application |
| pnpm run start:dev | Development mode with watch |
| pnpm run start:debug | Start debugging mode |
| pnpm run build | Generate application build |
| pnpm run start:prod | Run the production build |
| pnpm run migration:run | Apply database migrations |
| pnpm run migration:rollback | Roll back the latest migration |
| pnpm run seeder:run:dev | Execute development seeders |
| pnpm run test | Execute unit tests |
| pnpm run test:cov | Generate test coverage |
| pnpm run format | Format source code |
| pnpm run lint | Analyze and fix linting issues |

---

## 🧠 Software Engineering Concepts

| Concept | Application |
|---|---|
| Modular Architecture | Feature-based application organization |
| Object-Oriented Programming | Structured application components |
| Dependency Injection | Application dependency management |
| RESTful Architecture | Client-server communication |
| Relational Database Design | Structured data relationships |
| ORM | Database entity management |
| Database Migration | Schema version management |
| Database Seeding | Initial application data |
| Authentication | User identity verification |
| Authorization | Application access control concepts |
| WebSockets | Real-time communication infrastructure |
| Background Jobs | Asynchronous processing |
| Environment Configuration | Application settings management |
| Containerization | Consistent deployment environments |
| API Documentation | API exploration and documentation |
| Separation of Concerns | Maintainable application structure |
| Version Control | Source code management |

---

## 🖼️ Application Screenshots

Application screenshots, database diagrams, Swagger API demonstrations, and project workflow images can be included in this section.

---

## 🚀 Future Development Goals

- Advanced item matching algorithms
- AI-assisted image similarity detection
- Location-based item discovery
- Interactive map integration
- Verified ownership workflows
- Advanced search and filtering
- Enhanced user communication
- Push notifications
- Payment gateway integration
- Administrative dashboard
- Fraud and abuse prevention
- Advanced analytics and reporting
- Automated API testing
- CI/CD pipeline integration
- Cloud deployment
- Improved application security
- Performance optimization
- Mobile application integration

---

## 🌍 Real-World Impact

Losing valuable belongings can be stressful and time-consuming.

LostLink explores how a centralized digital platform can help organize lost and found information, support communication, and improve the process of reconnecting people with their belongings.

The project combines software engineering principles with a practical, community-oriented problem.

---

## 🎓 Academic Purpose

This project was developed as part of Advanced Web Technology and practical software development learning.

It demonstrates the exploration of modern backend engineering, relational database management, authentication, API design, asynchronous processing, and modular application architecture.

The application is an academic development project and requires further validation before production use.

---

## 🤝 Contributions and Feedback

Constructive feedback, suggestions, and recommendations are always welcome.

Feel free to explore the source code and share ideas for improving the application through GitHub Issues.

---

## 👨‍💻 Developer

### Masudur Rahman

Passionate about software engineering, backend development, modern web technologies, database systems, and solving real-world problems through programming.

[![GitHub](https://img.shields.io/badge/GitHub-Masudur797-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Masudur797)

---

## ⭐ Support

If you find this project interesting or useful, consider giving the repository a star.

Your support encourages continuous learning, development, and innovation.

---

<p align="center">
  <b>Lost Something? Find Your Connection.</b>
</p>

<p align="center">
  LostLink – Connecting People with Their Lost Belongings.
</p>

<p align="center">
  Built with NestJS, TypeScript and PostgreSQL.
</p>

<p align="center">
  Learn • Develop • Connect • Innovate
</p>

<p align="center">
  Thank you for visiting this project!
</p>
