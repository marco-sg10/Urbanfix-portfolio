# UrbanFix Backend API

RESTful API for the UrbanFix citizen reporting platform, built with Spring Boot and Java 21.

## Overview

The backend provides a comprehensive API for user authentication, report management, and administrative operations. It implements JWT-based authentication, role-based access control, and asynchronous event handling for email notifications.

## Technology Stack

- **Framework:** Spring Boot 4.1.1
- **Language:** Java 21
- **Database:** PostgreSQL 16 with Hibernate ORM
- **Security:** Spring Security with JWT (JJWT 0.12.3) and BCrypt
- **Testing:** JUnit 5, Mockito, TestContainers 1.20.4
- **Email:** Spring Boot Mail with Thymeleaf templates
- **Logging:** Logstash Logback Encoder (JSON format)
- **Build Tool:** Maven
- **CI/CD:** GitHub Actions

## Architecture

The application follows a layered architecture:

```
Controller Layer → Service Layer → Repository Layer → Database
                    ↓
                 Event System → Async Listeners
```

### Package Structure

- `config/`: Security configuration, async configuration, data initialization
- `controller/`: REST endpoints for auth, reports, categories, zones, comments
- `dto/`: Request/Response Data Transfer Objects
- `entity/`: JPA entities (Usuario, Reporte, Categoria, Zona, etc.)
- `event/`: Domain events (UsuarioRegistradoEvent, EstadoCambiadoEvent)
- `exception/`: Custom exceptions with global exception handler
- `mapper/**: Entity-DTO mapping
- `repository/`: JPA repositories
- `security/`: JWT filter, token service, Google OAuth verification
- `service/`: Business logic implementation
- `validation/`: Custom validators

## Database Schema

### Entities

- **Usuario**: User accounts with roles (CIUDADANO, ADMIN_MUNICIPAL, TECNICO, SUPERVISOR, OPERADOR, AUDITOR)
- **Reporte**: Urban problem reports with location, photos, and status
- **Categoria**: Report categories (infrastructure, lighting, cleaning, etc.)
- **Zona**: Geographic zones for report assignment
- **EstadoHistorial**: Audit trail for report status changes
- **Confirmacion**: User confirmations of report validity
- **Comentario**: User comments on reports

### ER Diagram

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

## API Endpoints

### Authentication (`/api/v1/auth`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/register` | Register new user | No |
| POST | `/login` | Login with email/password | No |
| POST | `/google` | Login with Google OAuth | No |
| POST | `/refresh` | Refresh access token | No |
| POST | `/logout` | Logout | No |
| GET | `/me` | Get current user info | Yes |
| POST | `/password-reset/request` | Request password reset | No |
| POST | `/password-reset/confirm` | Confirm password reset | No |

### Reports (`/api/v1/reportes`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/reportes` | List reports with filters | No |
| GET | `/reportes/{id}` | Get report by ID | No |
| GET | `/reportes/{id}/detalle` | Get full report details | No |
| GET | `/reportes/mis-reportes` | Get current user's reports | Yes |
| POST | `/reportes` | Create new report | Yes |
| PUT | `/reportes/{id}` | Update report | Yes (owner only) |
| DELETE | `/reportes/{id}` | Delete report | Yes (owner only) |
| PATCH | `/reportes/{id}/estado` | Change report status | Yes (Admin/Técnico) |
| POST | `/reportes/{id}/confirmaciones` | Confirm report | Yes |
| POST | `/reportes/{id}/comentarios` | Add comment | Yes |

### Categories (`/api/v1/categorias`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/categorias` | List all categories | No |
| POST | `/categorias` | Create category | Yes (Admin) |
| PUT | `/categorias/{id}` | Update category | Yes (Admin) |
| DELETE | `/categorias/{id}` | Delete category | Yes (Admin) |

### Zones (`/api/v1/zonas`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/zonas` | List all zones | No |
| POST | `/zonas` | Create zone | Yes (Admin) |
| PUT | `/zonas/{id}` | Update zone | Yes (Admin) |
| DELETE | `/zonas/{id}` | Delete zone | Yes (Admin) |

## Security Features

### JWT Authentication
- Access tokens: 15 minutes expiration
- Refresh tokens: 7 days expiration
- Tokens stored in HTTP-only cookies (web) or secure storage (mobile)
- HMAC-SHA256 signing with configurable secret

### Password Security
- BCrypt hashing with automatic salt generation
- Minimum password requirements enforced
- Password reset via email tokens

### Role-Based Access Control
- `@PreAuthorize` annotations on endpoints
- Six user roles with different permissions
- Admin users can manage categories, zones, and report statuses

### Google OAuth
- Token verification via Google's tokeninfo endpoint
- Validation of audience, issuer, expiration, and email verification
- Configurable Client IDs via environment variable

### CORS Configuration
- Configurable allowed origins via `ALLOWED_ORIGINS` environment variable
- Credentials support enabled
- Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS

## Environment Variables

Create a `.env` file based on `.env.example`:

```env
# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=urbanfix
DB_USER=urbanfix_user
DB_PASSWORD=your_password

# JWT
JWT_SECRET=your_base64_encoded_jwt_secret
JWT_EXPIRATION_ACCESS=900000
JWT_EXPIRATION_REFRESH=604800000

# Google OAuth
GOOGLE_CLIENT_IDS=your-google-web-client-id.apps.googleusercontent.com

# Password Reset
PASSWORD_RESET_TOKEN_EXPIRATION_MINUTES=15

# Initial Admin User
ADMIN_EMAIL=admin@urbanfix.com
ADMIN_PASSWORD=Admin123!
ADMIN_NOMBRE=Admin
ADMIN_APELLIDO=Municipal

# Email Configuration (Brevo SMTP)
BREVO_SMTP_USERNAME=your_smtp_username
BREVO_SMTP_KEY=your_smtp_key
BREVO_SENDER_EMAIL=noreply@urbanfix.com
BREVO_SENDER_NAME=UrbanFix
```

## Installation

### Prerequisites

- Java 21 (JDK Temurin 21 recommended)
- Maven 3.6+
- Docker and Docker Compose
- Git

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd UrbanFix-Portafolio/backend
```

2. Configure environment variables:
```bash
cp .env.example .env
# Edit .env with your configuration
```

3. Start PostgreSQL with Docker Compose:
```bash
docker-compose up -d
```

4. Run the application:
```bash
./mvnw spring-boot:run
```

The API will be available at `http://localhost:8080`

## Running Tests

```bash
./mvnw clean verify
```

This runs:
- Unit tests with Mockito
- Integration tests with TestContainers (PostgreSQL)
- Code coverage with JaCoCo

## API Documentation

Import the Postman collection from `postman/UrbanFix.postman_collection.json` for complete API documentation and testing examples.

## Error Handling

The API uses a global exception handler that returns consistent error responses:

```json
{
  "timestamp": "2024-01-01T00:00:00",
  "status": 404,
  "error": "Not Found",
  "message": "Report not found",
  "path": "/api/v1/reportes/999"
}
```

Custom exceptions include:
- `UsuarioNotFoundException` (404)
- `EmailAlreadyExistsException` (409)
- `InvalidCredentialsException` (401)
- `ReporteNotFoundException` (404)
- `EstadoTransicionInvalidaException` (400)
- `UnauthorizedActionException` (403)
- And more...

## Event System

The application uses asynchronous events for non-blocking operations:

- **UsuarioRegistradoEvent**: Triggers welcome email
- **EstadoCambiadoEvent**: Triggers status change notifications
- **ReporteCreadoEvent**: Available for future extensions

Events are processed after transaction commit to ensure consistency.

## Deployment

### Docker

Build and run with Docker:
```bash
docker build -t urbanfix-backend .
docker run -p 8080:8080 --env-file .env urbanfix-backend
```

### CI/CD

GitHub Actions workflows are configured in `.github/workflows/`:
- `backend-ci.yml`: Runs tests on push to develop/main
- `backend-deploy.yml`: Builds deployment package on main

## Health Check

The application includes Spring Boot Actuator:
- `GET /actuator/health` - Health status (public)

## License

See the main project LICENSE file for details.
