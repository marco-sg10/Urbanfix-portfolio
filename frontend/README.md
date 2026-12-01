# UrbanFix Frontend Web

Modern web application for the UrbanFix citizen reporting platform, built with React, TypeScript, and Vite.

## Overview

The frontend provides a responsive interface for citizens to report urban problems, track their status, and engage with the community. It features real-time map visualization, report management, and seamless integration with the backend API.

## Technology Stack

- **Framework:** React 19.3.1
- **Language:** TypeScript 7.0.2
- **Build Tool:** Vite 8.3.5
- **Styling:** Tailwind CSS 4.3.4
- **Routing:** React Router DOM 7.18.5
- **HTTP Client:** Axios 1.21.0
- **Forms:** React Hook Form 7.91.0 with Zod 4.6.7 validation
- **Maps:** Leaflet 1.9.4 with react-leaflet 5.0.0
- **Icons:** Lucide React 1.67.0
- **UI Components:** Radix UI, motion 14.9.1
- **Authentication:** @react-oauth/google 0.13.5
- **State Management:** React Context API
- **Notifications:** react-hot-toast 2.6.1
- **Deployment:** Vercel

## Project Structure

```
src/
├── api/              # API clients and endpoints
├── components/       # Reusable components
│   ├── layout/      # Layout components (AppShell, AuthLayout)
│   ├── map/         # Map components (LocationMapPicker, ReportesMapView)
│   └── ui/          # UI components (Button, Input, Card, etc.)
├── contexts/         # React contexts (AuthContext, ThemeContext)
├── hooks/            # Custom React hooks
├── pages/            # Page components
├── types/            # TypeScript type definitions
├── utils/            # Utility functions
└── main.tsx          # Application entry point
```

## Features

### Authentication
- Email/password registration and login
- Google OAuth integration
- Password reset flow
- Protected routes with authentication guards
- Session management with JWT tokens

### Report Management
- Create reports with photos and geolocation
- Interactive map for location selection
- Edit and delete own reports
- View report details with comments and confirmations
- Filter reports by status, category, and zone

### User Dashboard
- Personal report statistics
- My Reports page
- Profile management
- Logout functionality

### Map Visualization
- Interactive map with Leaflet
- Report pins colored by status
- Location picker for new reports
- Clustered markers for dense areas

### Admin Panel
- Report management interface
- Status change capabilities
- Category and zone management (for admin roles)

## Installation

### Prerequisites

- Node.js v18 or higher
- npm v9 or higher (or yarn/pnpm)

### Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables:
```bash
cp .env.example .env
```

Edit `.env` with your configuration:
```env
VITE_API_URL=http://localhost:8080
VITE_GOOGLE_CLIENT_ID=your-google-web-client-id.apps.googleusercontent.com
```

4. Run the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run linter (oxlint)

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `VITE_API_URL` | Backend API base URL | Yes |
| `VITE_GOOGLE_CLIENT_ID` | Google OAuth Web Client ID | Optional |

## API Integration

The frontend communicates with the backend via REST API using Axios. All API calls are centralized in the `src/api/` directory:

- `auth.ts` - Authentication endpoints
- `reportes.ts` - Report management endpoints
- `axios.ts` - Axios instance with interceptors for token handling

### Authentication Flow

1. User logs in via email/password or Google OAuth
2. Backend returns access token and refresh token
3. Access token stored in memory
4. Refresh token stored in HTTP-only cookie
5. Axios interceptors automatically attach tokens to requests
6. Expired tokens trigger automatic refresh

## Pages

| Route | Component | Description |
|-------|-----------|-------------|
| `/` | Home | Landing page |
| `/login` | Login | User login |
| `/register` | Register | User registration |
| `/dashboard` | Dashboard | User dashboard with statistics |
| `/reportes` | ReporteList | List of all reports with filters |
| `/reportes/create` | ReportéCreate | Create new report |
| `/reportes/:id` | ReportéDetail | Report details |
| `/reportes/:id/edit` | ReportéEdit | Edit report |
| `/mis-reportes` | MisReportes | User's reports |
| `/mapa` | Mapa | Interactive map view |
| `/perfil` | Perfil | User profile |
| `/password-reset/*` | PasswordReset* | Password reset flow |

## Styling

The application uses Tailwind CSS with a custom dark theme:

- Background: `#1A1A1A` (carbon)
- Surfaces: `#2B2B2B`
- Accent: `#D4F58C` (lime)
- Typography: Anton (headings), Inter (body)

Custom UI components are located in `src/components/ui/` and follow a consistent design system.

## Deployment

### Vercel

The application is configured for Vercel deployment via `vercel.json`. To deploy:

1. Connect your repository to Vercel
2. Configure environment variables in Vercel dashboard
3. Deploy automatically on push to main branch

### Manual Build

```bash
npm run build
```

Build artifacts are generated in the `dist/` directory.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Development Notes

- The application requires a running backend server
- Google OAuth requires a configured Client ID in Google Cloud Console
- Map functionality requires internet connection (OpenStreetMap tiles)
- File uploads are limited to 10MB

## License

See the main project LICENSE file for details.
