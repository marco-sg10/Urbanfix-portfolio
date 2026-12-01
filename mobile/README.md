# UrbanFix Mobile

Cross-platform mobile application for UrbanFix, built with React Native and Expo SDK 58.

## Overview

The mobile app provides iOS and Android users with the same functionality as the web application, optimized for mobile devices. It features native camera integration, GPS location services, and offline-capable map visualization.

## Technology Stack

- **Framework:** React Native 0.88.1
- **SDK:** Expo 58
- **Routing:** Expo Router 58 (file-based routing)
- **Language:** TypeScript 6.0.3
- **HTTP Client:** Axios 1.21.1
- **Authentication:** expo-secure-store, @react-native-google-signin/google-signin 17.0.0
- **Location:** expo-location 58
- **Camera:** expo-image-picker 58
- **Maps:** WebView with Leaflet (OpenStreetMap)
- **Build:** EAS Build
- **Fonts:** @expo-google-fonts/anton, @expo-google-fonts/inter

## Project Structure

```
src/
├── app/                 # Expo Router file-based routes
│   ├── (auth)/         # Authentication screens
│   ├── (app)/         # Main app screens
│   │   ├── (tabs)/   # Tab navigation
│   │   └── reportes/ # Report detail screens
│   └── _layout.tsx   # Root layout
├── api/               # API client and endpoints
├── components/        # Reusable components
├── context/           # React contexts (AuthContext)
├── hooks/             # Custom hooks
├── theme/             # Theme tokens and colors
└── auth/              # Authentication utilities
```

## Features

### Authentication
- Email/password registration and login
- Google OAuth integration
- Secure token storage with expo-secure-store
- Automatic token refresh
- Logout functionality

### Report Management
- Create reports with camera or gallery photos
- GPS location capture
- Manual location selection on map
- Edit and delete own reports
- View report details with comments

### Tab Navigation

| Tab | Screen | Description |
|-----|--------|-------------|
| Inicio | inicio.tsx | Home dashboard with statistics |
| Informes | informes.tsx | List of reports with filters |
| + | crear.tsx | Create new report |
| Mapa | mapa.tsx | Interactive map view |
| Perfil | perfil.tsx | User profile and settings |

### Map Visualization
- WebView with Leaflet for OpenStreetMap
- Report pins colored by status
- Legend for status colors
- No API key required (uses free OSM tiles)

## Installation

### Prerequisites

- Node.js v18 or higher
- npm or yarn
- Expo CLI: `npm install -g expo-cli`
- For Android: Android Studio or Android SDK
- For iOS: Xcode (macOS only)

### Setup

1. Navigate to the mobile directory:
```bash
cd mobile
```

2. Install dependencies:
```bash
npm install
```

3. Configure backend URL in `app.json`:
```json
"extra": {
  "apiUrl": "http://localhost:8080",
  "googleWebClientId": "your-google-web-client-id.apps.googleusercontent.com"
}
```

For local development with a physical device, create `.env`:
```env
EXPO_PUBLIC_API_URL=http://192.168.1.XX:8080
```
Replace with your PC's IP address on the same WiFi network.

For Android emulator, use:
```env
EXPO_PUBLIC_API_URL=http://10.0.2.2:8080
```

4. Start the development server:
```bash
npm start
```

5. Run on device:
- **Expo Go app:** Scan QR code (limited features)
- **Development build:** `npm run android` or `npm run ios`
- **Web:** `npm run web`

## Building for Production

### EAS Build

Build APK for Android:

1. Install EAS CLI:
```bash
npm install -g eas-cli
eas login
```

2. Initialize project (first time only):
```bash
eas init
```

3. Build APK:
```bash
eas build --platform android --profile preview
```

Build AAB for Google Play:
```bash
eas build --platform android --profile production
```

### Build Profiles

- `preview`: APK for direct installation (testing)
- `production`: AAB for Google Play Store

## Google OAuth Configuration

Google Sign-in requires configuration in Google Cloud Console:

1. **Web Client ID**: Used for both web and mobile
   - Create OAuth 2.0 Client ID for Web application
   - Add to `app.json` → `extra.googleWebClientId`
   - Add to backend `GOOGLE_CLIENT_IDS` environment variable

2. **Android Client ID**: Required for APK builds
   - Create OAuth 2.0 Client ID for Android
   - Package: `pe.urbanfix.app`
   - Get SHA-1 fingerprint: `eas credentials`
   - Add to Google Cloud Console

3. **iOS Client ID** (optional):
   - Create OAuth 2.0 Client ID for iOS
   - Bundle: `pe.urbanfix.app`
   - Add to `app.json` → `extra.googleIosClientId`
   - Configure iOS URL scheme in EAS

**Note:** Google Sign-in does not work in Expo Go. Use a development build or APK.

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `EXPO_PUBLIC_API_URL` | Backend API URL (overrides app.json) | Optional (local dev) |

## Permissions

The app requests the following permissions:

- **Location**: `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` - For report geolocation
- **Camera**: `CAMERA` - For taking photos of reports
- **Photo Library**: For selecting photos from gallery

Permissions are configured in `app.json` with user-friendly descriptions.

## Theme

The app uses the same dark theme as the web application:

- Background: `#0F172A`
- Surfaces: `#1A1A1A`
- Accent: `#D4F58C` (lime)
- Typography: Anton (headings), Inter (body)

Theme tokens are defined in `src/theme/tokens.ts`.

## Screens

| Route | File | Description |
|-------|------|-------------|
| `/login` | `(auth)/login.tsx` | User login |
| `/register` | `(auth)/register.tsx` | User registration |
| `/password-reset` | `(auth)/password-reset.tsx` | Password reset |
| `/` | `(app)/(tabs)/inicio.tsx` | Home dashboard |
| `/informes` | `(app)/(tabs)/informes.tsx` | Report list |
| `/crear` | `(app)/(tabs)/crear.tsx` | Create report |
| `/mapa` | `(app)/(tabs)/mapa.tsx` | Map view |
| `/perfil` | `(app)/(tabs)/perfil.tsx` | User profile |
| `/reportes/[id]` | `(app)/reportes/[id]/index.tsx` | Report detail |
| `/reportes/[id]/editar` | `(app)/reportes/[id]/editar.tsx` | Edit report |

## Development Notes

- The app requires a running backend server
- For local development with physical devices, use your PC's IP address
- Android emulator uses `10.0.2.2` to access localhost
- Google Sign-in requires a development build, not Expo Go
- Map tiles require internet connection
- File uploads are limited to 10MB

## Troubleshooting

### Backend Connection Issues
- Verify backend is running
- Check firewall settings
- Ensure device and PC are on same network
- Try using IP address instead of localhost

### Google Sign-in Not Working
- Ensure using development build or APK, not Expo Go
- Verify Client IDs are correctly configured
- Check SHA-1 fingerprint matches Google Cloud Console

### Build Errors
- Run `expo doctor` to diagnose issues
- Ensure EAS is properly authenticated
- Check that `eas.json` configuration is correct

## License

See the main project LICENSE file for details.

## Additional Resources

- [Expo Documentation](https://docs.expo.dev/)
- [Expo Router Documentation](https://docs.expo.dev/router/introduction/)
- [React Native Documentation](https://reactnative.dev/)
