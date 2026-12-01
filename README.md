# UrbanFix — Full-Stack Citizen Reporting & Urban Management Platform

A comprehensive full-stack platform for citizen reporting and urban management, enabling communities to report urban problems, track their resolution, and engage with local authorities.

## Project Overview

UrbanFix is a modern web and mobile application that streamlines the reporting and management of urban issues such as potholes, faulty lighting, waste accumulation, and damaged signage. The platform provides citizens with intuitive tools to report problems with photos and geolocation, while giving municipal authorities efficient dashboards to prioritize, assign, and resolve incidents.

The system consists of three integrated applications:
- **Backend API**: RESTful API built with Spring Boot and Java 21
- **Web Application**: React-based responsive web interface
- **Mobile Application**: Cross-platform iOS/Android app built with React Native and Expo

## Problem and Solution

### Problem

Urban areas face constant challenges with infrastructure maintenance and public services. Traditional reporting channels—phone calls, emails, or in-person visits—are often slow, bureaucratic, and lack transparency. Citizens struggle to track the status of their reports, while municipal authorities face difficulties in prioritizing issues, avoiding duplicate reports, and measuring service performance.

This disconnect leads to:
- Prolonged resolution times for urban problems
- Citizen frustration and distrust in public institutions
- Inefficient allocation of municipal resources
- Lack of data-driven decision making for urban planning

### Solution

UrbanFix provides a digital platform that:
- **Democratizes reporting**: Any citizen can report issues through web or mobile apps
- **Improves transparency**: Real-time status tracking and audit trails
- **Optimizes management**: Tools for categorization, prioritization, and assignment
- **Encourages participation**: Community validation through confirmations and comments
- **Ensures security**: Robust authentication, authorization, and data protection

## Key Features

### For Citizens
- **Easy Reporting**: Create reports with photos, descriptions, and GPS location
- **Multiple Authentication**: Email/password and Google OAuth support
- **Status Tracking**: Real-time updates on report resolution progress
- **Community Engagement**: Confirm reports and add comments
- **Personal Dashboard**: View and manage own reports

### For Municipal Authorities
- **Role-Based Access**: Six user roles (Citizen, Admin, Technician, Supervisor, Operator, Auditor)
- **Report Management**: Change report statuses with full audit trail
- **Categorization**: Organize reports by type (infrastructure, lighting, cleaning, etc.)
- **Geographic Zoning**: Assign reports to specific zones for regional teams
- **Analytics**: Data-driven insights for resource allocation

### Technical Features
- **JWT Authentication**: Secure token-based auth with refresh mechanism
- **Asynchronous Events**: Non-blocking email notifications
- **RESTful API**: Well-documented endpoints for all operations
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Cross-Platform Mobile**: Single codebase for iOS and Android

## Technology Stack

### Backend
- **Framework**: Spring Boot 4.1.1
- **Language**: Java 21
- **Database**: PostgreSQL 16 with Hibernate ORM
- **Security**: Spring Security, JWT (JJWT 0.12.3), BCrypt
- **Testing**: JUnit 5, Mockito, TestContainers 1.20.4
- **Email**: Spring Boot Mail with Thymeleaf
- **Logging**: Logstash Logback Encoder (JSON)
- **Build**: Maven
- **CI/CD**: GitHub Actions

### Frontend Web
- **Framework**: React 19.3.1
- **Language**: TypeScript 7.0.2
- **Build**: Vite 8.3.5
- **Styling**: Tailwind CSS 4.3.4
- **Routing**: React Router DOM 7.18.5
- **HTTP**: Axios 1.21.0
- **Forms**: React Hook Form 7.91.0 with Zod 4.6.7
- **Maps**: Leaflet 1.9.4
- **Auth**: @react-oauth/google 0.13.5
- **Deployment**: Vercel

### Mobile
- **Framework**: React Native 0.88.1
- **SDK**: Expo 58
- **Routing**: Expo Router 58
- **Language**: TypeScript 6.0.3
- **Auth**: expo-secure-store, @react-native-google-signin/google-signin 17.0.0
- **Location**: expo-location 58
- **Camera**: expo-image-picker 58
- **Build**: EAS Build

## System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Web[Web App - React/Vite]
        Mobile[Mobile App - React Native/Expo]
    end
    
    subgraph "API Layer"
        API[Backend API - Spring Boot]
        Auth[JWT Authentication]
        Events[Async Event System]
    end
    
    subgraph "Data Layer"
        DB[(PostgreSQL 16)]
        Email[Email Service - Brevo]
    end
    
    Web -->|REST + JWT| API
    Mobile -->|REST + JWT| API
    API --> Auth
    API --> Events
    API --> DB
    Events --> Email
    
    style Web fill:#e1f5ff
    style Mobile fill:#e1f5ff
    style API fill:#fff4e1
    style DB fill:#e8f5e9
```

### Architecture Patterns

- **Layered Architecture**: Controller → Service → Repository → Entity
- **DTO Pattern**: Separation between database entities and API contracts
- **Event-Driven**: Asynchronous events for email notifications
- **Repository Pattern**: JPA repositories for data access
- **Dependency Injection**: Spring IoC container

## Database Design

### Core Entities

```mermaid
erDiagram
    USUARIO ||--o{ REPORTE : crea
    USUARIO ||--o{ CONFIRMACION : confirma
    USUARIO ||--o{ COMENTARIO : comenta
    USUARIO ||--o{ ESTADO_HISTORIAL : registra_cambio
    CATEGORIA ||--o{ REPORTE : clasifica
    ZONA ||--o{ REPORTE : ubica
    REPORTE ||--o{ ESTADO_HISTORIAL : tiene
    REPORTE ||--o{ CONFIRMACION : recibe
    REPORTE ||--o{ COMENTARIO : recibe
```

### Entity Descriptions

- **Usuario**: User accounts with email, password (BCrypt hashed), and role
- **Reporte**: Urban problem reports with title, description, coordinates, photo URL, and status
- **Categoria**: Report categories (e.g., Infrastructure, Lighting, Cleaning, Signage)
- **Zona**: Geographic zones for regional assignment
- **EstadoHistorial**: Audit trail for all status changes
- **Confirmacion**: User validations of report authenticity (one per user per report)
- **Comentario**: User discussions on reports

### Report Status Flow

```
REPORTADO → EN_PROCESO → RESUELTO
                    ↓
                  RECHAZADO
```

## Security and Authentication

### Authentication Mechanisms

1. **Email/Password**: Traditional registration and login
2. **Google OAuth**: Token-based authentication via Google Sign-In
3. **JWT Tokens**: Access tokens (15 min) and refresh tokens (7 days)
4. **Password Reset**: Email-based token recovery system

### Security Features

- **Password Hashing**: BCrypt with automatic salt generation
- **Token Validation**: Signature, audience, issuer, and expiration checks
- **Role-Based Access Control**: `@PreAuthorize` annotations on endpoints
- **CORS Configuration**: Configurable allowed origins
- **SQL Injection Prevention**: JPA parameterized queries
- **Input Validation**: Bean Validation (JSR 380) on all DTOs

### User Roles

- **CIUDADANO**: Create reports, confirm, comment
- **ADMIN_MUNICIPAL**: Full administrative access
- **TECNICO**: Update reports in progress
- **SUPERVISOR**: Oversight capabilities
- **OPERADOR**: Daily operations management
- **AUDITOR**: System review and audit

## Web Application

### Pages and Features

| Page | Route | Description |
|------|-------|-------------|
| Home | `/` | Landing page |
| Login | `/login` | User authentication |
| Register | `/register` | New user registration |
| Dashboard | `/dashboard` | Statistics and overview |
| Reports | `/reportes` | Report list with filters |
| Create Report | `/reportes/create` | New report form |
| Report Detail | `/reportes/:id` | Full report information |
| My Reports | `/mis-reportes` | User's reports |
| Map | `/mapa` | Interactive map view |
| Profile | `/perfil` | User settings |

### Key Features

- **Interactive Maps**: Leaflet-based map with report pins
- **Photo Upload**: Drag-and-drop image upload with preview
- **Real-time Filters**: Filter by status, category, zone
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Dark Theme**: Carbon background with lime accents

## Mobile Application

### Tab Navigation

| Tab | Description |
|-----|-------------|
| Inicio | Home dashboard with statistics |
| Informes | Filtered report list |
| + | Create new report |
| Mapa | Interactive map view |
| Perfil | User profile and settings |

### Mobile-Specific Features

- **Native Camera**: Direct photo capture via expo-image-picker
- **GPS Location**: Automatic location capture via expo-location
- **Secure Storage**: Token encryption with expo-secure-store
- **Offline Maps**: WebView-based Leaflet with OpenStreetMap
- **Push Notifications**: Ready for implementation

### Platform Support

- **iOS**: iPhone and iPad
- **Android**: All Android devices
- **Web**: Progressive web app support

## API Documentation

### Base URL

```
http://localhost:8080/api/v1
```

### Main Endpoints

#### Authentication
- `POST /auth/register` - Register new user
- `POST /auth/login` - Login with credentials
- `POST /auth/google` - Login with Google OAuth
- `POST /auth/refresh` - Refresh access token
- `POST /auth/logout` - Logout user
- `GET /auth/me` - Get current user info
- `POST /auth/password-reset/request` - Request password reset
- `POST /auth/password-reset/confirm` - Confirm password reset

#### Reports
- `GET /reportes` - List reports (with filters)
- `GET /reportes/{id}` - Get report by ID
- `GET /reportes/{id}/detalle` - Get full report details
- `GET /reportes/mis-reportes` - Get current user's reports
- `POST /reportes` - Create new report
- `PUT /reportes/{id}` - Update report
- `DELETE /reportes/{id}` - Delete report
- `PATCH /reportes/{id}/estado` - Change report status
- `POST /reportes/{id}/confirmaciones` - Confirm report
- `POST /reportes/{id}/comentarios` - Add comment

#### Categories & Zones
- `GET /categorias` - List categories
- `POST /categorias` - Create category (Admin)
- `PUT /categorias/{id}` - Update category (Admin)
- `DELETE /categorias/{id}` - Delete category (Admin)
- `GET /zonas` - List zones
- `POST /zonas` - Create zone (Admin)
- `PUT /zonas/{id}` - Update zone (Admin)
- `DELETE /zonas/{id}` - Delete zone (Admin)

### API Testing

Import the Postman collection from `backend/postman/UrbanFix.postman_collection.json` for complete API documentation and testing examples.

## Testing and Quality Assurance

### Backend Testing

- **Unit Tests**: JUnit 5 with Mockito for service layer
- **Integration Tests**: TestContainers with PostgreSQL for end-to-end testing
- **Security Tests**: Role-based access control validation
- **Coverage**: JaCoCo plugin for code coverage measurement

### Frontend Testing

- **Type Checking**: TypeScript strict mode
- **Linting**: oxlint for code quality
- **Manual Testing**: Comprehensive feature testing

### Mobile Testing

- **Type Checking**: TypeScript strict mode
- **Expo Doctor**: Dependency and configuration validation
- **Device Testing**: iOS Simulator and Android Emulator

## Local Installation

### Prerequisites

- **Java 21** (JDK Temurin 21 recommended)
- **Node.js 18+**
- **Maven 3.6+**
- **Docker and Docker Compose**
- **Git**

### Backend Setup

```bash
cd backend
cp .env.example .env
# Edit .env with your configuration
docker-compose up -d
./mvnw spring-boot:run
```

Backend runs on `http://localhost:8080`

### Frontend Setup

```bash
cd frontend
npm install
cp .env.example .env
# Edit .env with VITE_API_URL=http://localhost:8080
npm run dev
```

Frontend runs on `http://localhost:5173`

### Mobile Setup

```bash
cd mobile
npm install
# Configure apiUrl in app.json or create .env
npm start
```

Scan QR code with Expo Go or run `npm run android` / `npm run ios`

### Running Tests

```bash
# Backend
cd backend
./mvnw clean verify

# Frontend
cd frontend
npm run build
npm run lint

# Mobile
cd mobile
npx expo typecheck
npx expo doctor
```

## Deployment Architecture

### Current Setup

- **Backend**: Docker container with PostgreSQL
- **Frontend**: Vercel deployment
- **Mobile**: EAS Build for APK/AAB generation
- **CI/CD**: GitHub Actions for automated testing

### Production Considerations

For production deployment, the following should be configured:

1. **Infrastructure**: Cloud provider (AWS, GCP, Azure)
2. **Database**: Managed PostgreSQL service
3. **Email**: Production SMTP service (Brevo, SendGrid, etc.)
4. **CDN**: For static assets and map tiles
5. **Monitoring**: Application performance monitoring
6. **Logging**: Centralized log aggregation
7. **SSL/TLS**: HTTPS for all endpoints
8. **Backup**: Automated database backups

### CI/CD Pipeline

GitHub Actions workflows:
- `backend-ci.yml`: Automated testing on push
- `backend-deploy.yml`: Build and deployment package

Deployment steps must be configured based on your infrastructure (scp, docker push, etc.).

## Screenshots and Demo
<img width="1104" height="545" alt="Captura desde 2026-12-01 13-36-14" src="https://github.com/user-attachments/assets/b6614220-17ef-4cb1-819f-101d79f394bb" />


## License

This project maintains the original licenses from its constituent components. See individual application directories for specific license information.

## Support

For technical questions or issues, please refer to the individual application READMEs:
- [Backend README](backend/README.md)
- [Frontend README](frontend/README.md)
- [Mobile README](mobile/README.md)

## Documentation

Additional technical documentation is available in the `docs/` directory:
- Architecture documentation
- Database schema
- API reference
- Deployment guides
