# Healthcare RCM AR Follow-Up Engine

A modern healthcare Revenue Cycle Management (RCM) application for managing Accounts Receivable (AR) and tracking insurance claims.

## Technology Stack

- **Backend**: .NET 8.0 Web API with C#
- **Frontend**: React 18 with TypeScript
- **Database**: Azure SQL Server with DACPAC deployment
- **Authentication**: JWT Bearer tokens with BCrypt password hashing

## Project Structure

```
workspace/
│
├── HealthcareRCM.API/              # .NET 8.0 Backend Solution
│   ├── HealthcareRCM.API/          # Main API Project
│   └── HealthcareRCM.Database/     # SQL Database Project (DACPAC)
│
├── healthcare-rcm-frontend/        # React TypeScript Frontend
│
└── Documentation/
    ├── FINAL_CODEBASE_STRUCTURE.md
    ├── AZURE_SQL_DEPLOYMENT_GUIDE.md
    ├── SQL_SERVER_MIGRATION_SUMMARY.md
    └── CONVERSION_STATUS.md
```

## Quick Start

### Frontend (React)
```bash
cd healthcare-rcm-frontend
npm install
npm run dev
# Runs on http://localhost:5000
```

### Backend (.NET API)
```bash
cd HealthcareRCM.API/HealthcareRCM.API
dotnet restore
dotnet run --urls "http://0.0.0.0:8080"
# Requires Azure SQL Server connection
```

### Database (DACPAC)
```bash
cd HealthcareRCM.API/HealthcareRCM.Database
# Build DACPAC using PowerShell script
.\Build-DACPAC.ps1 -Configuration Release
```

## Demo Credentials

- **Admin**: username `admin`, password `admin123`
- **Agent**: username `agent`, password `agent123`

## Features

✅ Claims management with CSV import/export  
✅ User management with role-based access  
✅ Ticket tracking and assignment  
✅ Automation workflows  
✅ Interactive dashboards with Chart.js  
✅ JWT authentication  
✅ Azure SQL Server with stored procedures  

## Documentation

For detailed information, see:
- **FINAL_CODEBASE_STRUCTURE.md** - Complete file locations and navigation
- **AZURE_SQL_DEPLOYMENT_GUIDE.md** - Azure deployment instructions
- **SQL_SERVER_MIGRATION_SUMMARY.md** - Database project details
- **replit.md** - Project architecture and preferences

## Development Status

✅ Backend: Complete  
✅ Frontend: Complete and running  
✅ Database: DACPAC ready for deployment  
✅ Documentation: Complete  

## Deployment

This application is designed for Azure deployment:
- Frontend: Azure Static Web Apps or Azure App Service
- Backend: Azure App Service
- Database: Azure SQL Database

See `AZURE_SQL_DEPLOYMENT_GUIDE.md` for complete deployment instructions.

## License

© 2025 Healthcare RCM. All rights reserved.
