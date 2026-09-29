# .NET-REPO
Help desk system
# Service Help Desk System

A full-stack Service Help Desk System built using .NET 8, ASP.NET Core Web API, React, Entity Framework Core and SQLite.

The application provides user and admin workflows for creating, managing, tracking, closing and reopening service requests through a REST-based Web API and React frontend.

## 🚀 Key Features

- User authentication
- User and admin application flows
- Service request creation and management
- View service request details
- Request status management
- Close and reopen service requests
- Delete service requests
- Protected React routes
- Request dashboards
- Form validation
- REST API integration using Axios
- Swagger/OpenAPI API documentation
- Entity Framework Core database access
- Repository Pattern-based data access
- EF Core migrations
- Azure DevOps CI/CD pipeline configuration
- Azure Web App deployment stages

## 🏗️ Project Architecture

The solution is organized into three main components:

### Capstone.API
ASP.NET Core Web API backend responsible for:

- REST API endpoints
- Controllers
- Dependency Injection
- Business/application logic
- API communication
- Swagger/OpenAPI

### Capstone.DAL
Data access layer responsible for:

- Entity models
- Entity Framework Core
- DbContext
- Repository Pattern
- SQLite database
- EF Core migrations

### Capstone.React
React frontend responsible for:

- User interface
- User and admin dashboards
- React routing
- Protected routes
- Forms and validation
- API integration using Axios

## 🛠️ Technology Stack

### Backend
- C#
- .NET 8
- ASP.NET Core Web API
- REST APIs
- Entity Framework Core
- Repository Pattern
- Dependency Injection
- Swagger/OpenAPI

### Frontend
- React
- JavaScript / JSX
- React Router
- Axios
- Bootstrap
- HTML5
- CSS3
- Vite

### Database
- SQLite
- SQL
- Entity Framework Core Migrations

### DevOps
- Git
- GitHub
- Azure DevOps
- CI/CD
- Azure Web App deployment

## 🔌 API Capabilities

The application provides REST API functionality for:

- Authentication
- Creating service requests
- Retrieving requests
- Retrieving requests by user
- Retrieving request details
- Closing requests
- Reopening requests
- Deleting requests
- Managing request statuses

## 🔄 Application Flow

```text
React Frontend
      |
      | Axios
      ↓
ASP.NET Core Web API
      |
      ↓
Repository Layer
      |
      ↓
Entity Framework Core
      |
      ↓
SQLite Database
