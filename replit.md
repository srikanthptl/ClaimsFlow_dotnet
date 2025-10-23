# Healthcare RCM AR Follow-Up Engine

## Overview

This project is a Healthcare Revenue Cycle Management (RCM) Accounts Receivable (AR) Follow-Up Engine. Built with **.NET 8.0 Web API** and **React TypeScript**, its primary purpose is to help healthcare organizations manage and track outstanding insurance claims. It automates claim categorization into aging buckets, assigns them to agents based on business rules, and provides a modern web-based dashboard for claim management, data visualization, and CSV import. The system aims to streamline AR processes, improve collection efficiency, and offer robust analytics for strategic decision-making in healthcare finance.

## User Preferences

Preferred communication style: Simple, everyday language.

## Technology Stack

### Backend
- **.NET 8.0 Web API** - Modern C# RESTful API framework
- **Entity Framework Core 8.0** - ORM for database interactions
- **Azure SQL Server** - Cloud-based relational database (SQL Server for production, LocalDB for development)
- **JWT Bearer Authentication** - Secure token-based authentication
- **BCrypt.Net** - Password hashing for security
- **CsvHelper** - CSV data processing
- **AutoMapper** - Object-to-object mapping
- **Swashbuckle (Swagger)** - API documentation and testing

### Frontend
- **React 18** - Modern UI library with functional components and hooks
- **TypeScript** - Type-safe JavaScript
- **Vite** - Fast build tool and development server
- **React Router DOM** - Client-side routing
- **Bootstrap 5** - Responsive CSS framework
- **React Bootstrap** - Bootstrap components for React
- **Chart.js & React-Chartjs-2** - Data visualization
- **Axios** - HTTP client for API communication
- **Font Awesome** - Icon library

### Database
- **Azure SQL Server** - Production database
- **SQL Server Data Tools (SSDT)** - Database project for DACPAC deployments
- **Stored Procedures** - Optimized queries for reporting and bulk operations

## System Architecture

### Backend Architecture (.NET 8.0 API)
The backend is a RESTful API built with ASP.NET Core Web API. Authentication is JWT-based with BCrypt password hashing and role-based access control (Admin, Manager, Agent). Data storage is managed via Azure SQL Server with Entity Framework Core as the ORM. 

Key features include:
- **CsvHelper-based CSV processing** for flexible data import
- **Automated smart claim prioritization** (Low, Medium, High, Urgent) based on value, aging, and payer difficulty
- **Comprehensive multi-user management** system with role-based permissions
- **Advanced workflow automation engine** for smart task assignment, automated appeals generation, and intelligent follow-up scheduling
- **Robust ticket assignment system** with lead-to-agent workflows and smart assignment engines
- **Performance analytics** with agent workload distribution and productivity metrics

### Frontend Architecture (React + TypeScript)
The frontend uses React with TypeScript for type safety and modern development practices. It features a single-page application (SPA) architecture with React Router for seamless navigation. Bootstrap 5 provides a responsive, professional, and accessible design.

Key components:
- **Authentication Context** - Global state management for user authentication and JWT tokens
- **Protected Routes** - Role-based access control for sensitive pages
- **Chart.js Integration** - Interactive dashboards with pie charts, bar charts, and data visualizations
- **Axios Interceptors** - Automatic JWT token injection and error handling
- **Modal Forms** - Clean UX for data entry and editing
- **Real-time Updates** - Responsive UI that reflects backend changes immediately

### Database Architecture (SQL Server)
The database is designed for Azure SQL Server with a SQL Database Project (.sqlproj) that generates DACPAC files for automated deployments via Azure DevOps.

Schema includes:
- **Users Table** - User accounts with roles, password hashes, and audit fields
- **Claims Table** - Healthcare claims with aging buckets, agent assignments, priorities, and balances
- **Tickets Table** - Support tickets with types, statuses, assignments, and time tracking
- **6 Stored Procedures** - Optimized for dashboard stats, aging breakdowns, payer analysis, agent workload, and bulk operations
- **Indexes & Constraints** - Performance-optimized with unique constraints and foreign keys
- **Post-Deployment Scripts** - Automated seeding of admin and agent users

### Feature Specifications
The engine categorizes claims into standard aging buckets (0-30, 31-60, 61-90, 91-120, 120+ days) and assigns them based on business rules (e.g., high-value claims to Senior Agents, aged claims to Escalation Team). 

It supports:
- **Inline editing** of claim status, remarks, and assignments
- **Real-time updates** via API calls
- **Enhanced SLA tracking** with color-coded aging alerts and high-value breach detection
- **CSV Import/Export** for bulk data operations
- **Automation workflows** including smart assignment, appeal letter generation, and follow-up scheduling
- **Comprehensive dashboards** with statistics, charts, and agent performance metrics
- **Ticket management** for tracking follow-ups, appeals, and escalations

## External Dependencies

### Backend NuGet Packages
- **Microsoft.EntityFrameworkCore.SqlServer** (8.0.11) - SQL Server provider for EF Core
- **Microsoft.AspNetCore.Authentication.JwtBearer** (8.0.11) - JWT authentication
- **BCrypt.Net-Next** (4.0.3) - Password hashing
- **CsvHelper** (33.0.1) - CSV processing
- **AutoMapper.Extensions.Microsoft.DependencyInjection** (12.0.1) - Dependency injection for AutoMapper
- **Swashbuckle.AspNetCore** (7.2.0) - Swagger/OpenAPI documentation

### Frontend npm Packages
- **react** & **react-dom** (18.x) - React library
- **react-router-dom** (6.x) - Client-side routing
- **axios** (1.x) - HTTP client
- **bootstrap** (5.x) - CSS framework
- **react-bootstrap** (2.x) - Bootstrap components for React
- **chart.js** & **react-chartjs-2** (5.x) - Data visualization
- **@fortawesome/fontawesome-free** (6.x) - Icons

### Database
- **Azure SQL Server** - Production cloud database
- **SQL Server LocalDB** - Local development database (not supported on Replit Linux)
- **SSDT (SQL Server Data Tools)** - Database project tooling for DACPAC generation

## Project Structure

```
workspace/
├── HealthcareRCM.API/                    # .NET Solution
│   ├── HealthcareRCM.API/                # Main API Project
│   │   ├── Controllers/                  # API endpoints
│   │   ├── Models/                       # Entity models
│   │   ├── Services/                     # Business logic
│   │   ├── Data/                         # DbContext
│   │   ├── DTOs/                         # Data transfer objects
│   │   └── Program.cs                    # App configuration
│   │
│   └── HealthcareRCM.Database/           # SQL Database Project
│       ├── Tables/                       # Table definitions
│       ├── StoredProcedures/             # Stored procedures
│       ├── Scripts/PostDeployment/       # Seed scripts
│       └── HealthcareRCM.Database.sqlproj # DACPAC project
│
├── healthcare-rcm-frontend/              # React Frontend
│   ├── src/
│   │   ├── components/                   # Reusable components
│   │   ├── contexts/                     # React contexts
│   │   ├── pages/                        # Page components
│   │   ├── services/                     # API integration
│   │   ├── App.tsx                       # Main app & routing
│   │   └── main.tsx                      # Entry point
│   │
│   ├── package.json                      # npm dependencies
│   ├── vite.config.ts                    # Vite configuration
│   └── tsconfig.json                     # TypeScript config
│
└── Documentation/
    ├── AZURE_SQL_DEPLOYMENT_GUIDE.md     # Azure deployment guide
    ├── SQL_SERVER_MIGRATION_SUMMARY.md   # SQL migration summary
    ├── FINAL_CODEBASE_STRUCTURE.md       # Complete codebase guide
    └── CONVERSION_STATUS.md              # Conversion overview
```

## Deployment Strategy

### Development
- **Frontend**: Vite dev server on port 5000
- **Backend**: .NET API on port 8080 (requires Azure SQL connection)
- **Database**: SQL Server LocalDB (Windows only) or Azure SQL

### Production (Azure)
- **Frontend**: Azure Static Web Apps or Azure App Service
- **Backend**: Azure App Service (Linux or Windows)
- **Database**: Azure SQL Database
- **CI/CD**: Azure DevOps with DACPAC deployment

## Security Features

- **JWT Token Authentication** - Secure, stateless authentication
- **BCrypt Password Hashing** - Industry-standard password encryption
- **Role-Based Authorization** - Admin, Manager, and Agent roles
- **CORS Configuration** - Controlled cross-origin requests
- **SQL Injection Prevention** - Parameterized queries via Entity Framework
- **HTTPS Enforcement** - Secure communication (Azure deployment)
- **Environment Variables** - Secrets stored securely outside codebase
- **Azure Key Vault Integration** - Production secret management

## Recent Changes (October 2025)

### Migration & Architecture
- **Migrated from Python/FastAPI to .NET 8.0** - Complete backend rewrite in C#
- **Migrated from Vanilla JavaScript to React TypeScript** - Modern frontend framework
- **Migrated from PostgreSQL to Azure SQL Server** - Cloud-first database strategy
- **Created SQL Database Project** - DACPAC-based deployments for Azure DevOps
- **Implemented 6 Stored Procedures** - Optimized reporting and analytics
- **Added Swagger/OpenAPI Documentation** - Interactive API testing

### UI/UX Redesign (October 22, 2025)
- **Complete UI redesign to match ClaimFlow Python app** - Exact visual parity with original design
- **Blue navigation header** - "Curo RCM Solutions" branding with icon-based menu (Dashboard, Claims, Performance, Compliance, Tickets, Automation, Knowledge, Wellness, Upload, Users)
- **Professional color scheme** - Blue primary (#1976d2), Red critical (#dc3545), Orange high (#fd7e14), Blue medium (#0d6efd), Green low (#28a745)
- **Redesigned Dashboard page** - Priority cards with exact color coding, stats cards, quick actions, system status, charts (Pie & Bar), and recent activity table
- **Enhanced Claims page** - Advanced filtering (status, priority, search), professional table design, pagination, and improved modal forms
- **NEW: Compliance Audit Dashboard** - Overall compliance score (87%), HIPAA (92%), Billing (84%), Documentation (86%), compliance charts, and violation tracking table
- **NEW: Knowledge Base page** - Featured articles with icons, browse by category (6 categories), search functionality, and support contact card
- **NEW: Wellness Dashboard** - Agent wellness monitoring with 6 agent cards showing workload, stress levels, efficiency, wellness scores, risk indicators, and last break tracking
- **Consistent design patterns** - All pages use white cards with subtle shadows, 8px border radius, professional typography, and consistent spacing
- **Demo mode enhancements** - "Preview All Pages" button for exploring UI without backend connection

### Technical Improvements
- **React Router integration** - Proper routing for all 9 pages (Dashboard, Claims, Users, Tickets, Automation, Compliance, Knowledge, Wellness)
- **Component optimization** - Consistent card layouts, badge styling, and hover effects across all pages
- **Configured Workflows** - Automated frontend dev server on port 5000
- **Cleaned up Python files** - Removed all legacy Python code, keeping only .NET, React, and SQL files

## Default Credentials (Development)

After DACPAC deployment, these users are created:

- **Admin**: username `admin`, password `admin123`
- **Agent**: username `agent`, password `agent123`

**⚠️ Change these credentials in production deployments!**

## Known Limitations

- **.NET API requires Azure SQL Server** - LocalDB not supported on Replit Linux environment
- **LocalDB is Windows-only** - Development on non-Windows requires Azure SQL connection
- **DACPAC deployment requires SQL Server Tools** - Visual Studio or MSBuild needed to generate DACPAC

## Future Enhancements

- Advanced analytics dashboard with predictive insights
- Real-time notifications using SignalR
- Mobile app for field agents
- Integration with healthcare payer portals
- Machine learning for claim prioritization
- Automated denial management workflows
- HIPAA compliance audit trails
- Multi-tenant architecture for SaaS deployment
