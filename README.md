# Relux ✨

A robust full-stack web application for advanced management of users, products, categories, and real-time communication, designed for academic and business environments.

## 📋 Table of Contents

- [Overview](#-overview)
- [Screenshots](#-screenshots)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
- [Installation](#installation)
- [Testing](#-testing)
- [Known Issues](#-known-issues)

## 🎯 Overview

Relux is a full-featured web application that streamlines the management of users, products, and categories, while providing real-time chat and notification capabilities. The system supports role-based access (Admin, User), secure authentication, and a rich dashboard for statistics and analytics. Built as part of the PAJ (Programação Avançada em Java) coursework, Relux demonstrates best practices in modern web development.

## 📸 Screenshots

### Product catalogue
Home page with all available products, filterable by category.

![Product catalogue](docs/screenshots/home.png)

### Product details
Full product view with breadcrumbs, category, location, state and author.

![Product details](docs/screenshots/product.png)

### Real-time chat
WebSocket messaging between users, with the user list on the side.

![Real-time chat](docs/screenshots/chat.png)

### Admin panel
Admins can manage users, products and categories, and set the session timeout.

| Manage users | Manage products |
|:---:|:---:|
| ![Admin – manage users](docs/screenshots/admin-users.png) | ![Admin – manage products](docs/screenshots/admin-products.png) |

### Authentication and profile

| Login | Register | Profile |
|:---:|:---:|:---:|
| ![Login](docs/screenshots/login.png) | ![Register](docs/screenshots/register.png) | ![Profile](docs/screenshots/profile.png) |

## ✨ Features

### 🔐 Authentication & Authorization
- Token-based authentication (a random token returned on login and sent in the `Authorization` header)
- Role-based access control (Admin, User)
- Password reset and change functionality
- Account activation and status management
- Verification and password-reset links are printed to the server log (no email is sent)

### 🛒 Product & Category Management
- **Product CRUD**: Create, edit, delete, and view products
- **Category CRUD**: Manage product categories
- **Product States**: Draft, Available, Reserved, Purchased, Deleted
- **Product Search**: Filter products by user, category, or state

### 👥 User Management
- User registration and profile management
- Avatar/profile picture support (image URL)
- Admin panel for user management (create, edit, delete)
- Bulk user statistics and status overview

### 📊 Dashboard & Statistics
> ⚠️ The statistics dashboard is currently broken: most `/admin/stats/*` endpoints return errors. See [Known Issues](#-known-issues).

- Real-time dashboard with charts (Recharts)
- Product statistics by state and category
- User statistics and activity tracking
- Time series for registrations and purchases

### 💬 Communication
- **Real-time Chat**: WebSocket-powered messaging between users
- **Notifications**: Real-time notifications for events (product updates, messages)
- **Session Management**: Configurable session timeout for security

### 🌐 User Experience
- Responsive design (mobile-friendly)
- Intuitive navigation with breadcrumbs and navbar
- Toast notifications for feedback
- Modal dialogs for CRUD operations

## 🛠 Technology Stack

### Frontend
- **React 19.x** - Modern React with hooks and functional components
- **React Router 7.x** - Client-side routing
- **Zustand 5.x** - State management
- **Axios 1.x** - HTTP client
- **Recharts** - Data visualization
- **React Toastify** - Notifications
- **Bootstrap** - UI framework

### Backend
- **Java 21** - Latest LTS version
- **Jakarta EE** - Enterprise Java platform
- **JAX-RS** - RESTful web services
- **JPA/Hibernate** - Object-relational mapping
- **EJB** - Business logic
- **WebSocket** - Real-time communication
- **Maven** - Build automation
- **JUnit 5** - Unit testing
- **Log4j2** - Logging

### Database
- **PostgreSQL** - Production database
- **JPA/Hibernate** - ORM framework

### Development Tools
- **Maven** - Backend build tool
- **npm** - Frontend package manager
- **JavaDoc** - API documentation

## 🏗 Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  React Frontend │    │    Jakarta EE   │    │     Database    │
│                 │    │   Backend       │    │                 │
│  • Components   │◄──►│  • REST APIs    │◄──►│  • JPA Entities │
│  • State Mgmt   │    │  • WebSocket    │    │  • Relationships│
│  • Routing      │    │  • Services     │    │  • Constraints  │
│  • Testing      │    │  • Repositories │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Key Components

- **Controllers**: Handle HTTP requests and responses
- **Services**: Business logic implementation
- **Repositories/DAOs**: Data access layer
- **Entities**: JPA database entities
- **DTOs**: Data transfer objects
- **WebSocket Endpoints**: Real-time communication
- **React Components**: Reusable UI components
- **Stores**: Global state management

## 🚀 Getting Started

### Prerequisites

- **Java 21** or higher
- **Node.js 18** or higher
- **npm** or **yarn**
- **Maven 3.6+**
- **Application Server** (WildFly recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/filipecosgom/ProjectRelux.git
   cd ProjectRelux
   ```

2. **Backend Setup**
   ```bash
   cd backend
   mvn clean install
   ```
   This builds `backend/target/filipe-proj5.war`.

3. **Frontend Setup**
   ```bash
   cd frontend-react
   npm install
   ```

4. **Database Configuration**
   - Create a PostgreSQL database.
   - In WildFly, install the PostgreSQL JDBC driver and add a datasource with the JNDI name **`java:/postgresDS`**. That is the name `persistence.xml` uses; the connection URL and credentials live in WildFly, not in the project.
   - Hibernate creates and updates the tables on deploy (`hibernate.hbm2ddl.auto=update`).
   - After the first deploy, add the session timeout setting. Without this row, users are logged out as soon as they log in (see [Known Issues](#-known-issues)):
     ```sql
     INSERT INTO settings (key, value) VALUES ('session_timeout', '30');
     ```

5. **Application Server**
   - Deploy the WAR to WildFly, either by copying it to `standalone/deployments/` or with `mvn wildfly:deploy` while WildFly is running.

### Running the Application

1. **Start Backend**: start WildFly, then deploy:
   ```bash
   cd backend
   mvn wildfly:deploy
   ```

2. **Start Frontend**
   ```bash
   cd frontend-react
   npm start
   ```

3. **Access the Application**
   - Frontend: `http://localhost:3000`
   - Backend API: `http://localhost:8080/filipe-proj5/rest`
   - The API URL is hard-coded in `frontend-react/src/config/config.js` and in the WebSocket services under `frontend-react/src/services/`.

### First Steps

- **Verify accounts:** new accounts must be verified before they can buy products. No email is sent; the verification link (`/rest/users/verify?token=...`) is printed to the WildFly log. Password-reset links are logged the same way.
- **Create the first admin:** the registration form does not create admins. Register one through the API with `"admin": true`:
  ```bash
  curl -X POST http://localhost:8080/filipe-proj5/rest/users/register \
    -H "Content-Type: application/json" \
    -d '{"username":"admin","password":"...","firstName":"Ana","lastName":"Martins","email":"admin@example.com","phone":"912345678","imagem":"","admin":true}'
  ```

## 🧪 Testing

Backend unit tests (JUnit 5 and Mockito) cover `CategoryBean`, `ProductBean` and `UserBean`:

```bash
cd backend
mvn test
```

## 🐞 Known Issues

The statistics dashboard, the chat (sent messages appear twice) and accented text in `PUT` requests have known bugs. A fresh database also needs the `session_timeout` row described above. Each issue, with steps to reproduce and the code involved, is listed in [docs/known-issues.md](docs/known-issues.md).
