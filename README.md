# ReactNativeProject — Cross-Platform Mobile App & Real-Time .NET API

Full-stack monorepo combining a React Native (Expo) mobile application with an ASP.NET Core Web API backend and real-time SignalR messaging.

## Repository Structure

- **`myApp/`** — Cross-platform mobile client built with Expo 54, Expo Router 6, React Native 0.81, TypeScript, NativeWind (Tailwind CSS), Redux Toolkit, React Hook Form, `expo-secure-store`, `expo-image-picker`, and `@microsoft/signalr`.
- **`WebApiReact/`** — ASP.NET Core Web API backend using C#, Entity Framework Core, PostgreSQL, JWT authentication, multi-size image processing, database seeding (`DbSeeder`), and Docker (`Dockerfile`).

## Key Features

- **Authentication (`myApp/app/(auth)`):** Sign up, login, forgot/reset password with OTP confirmation code input (`react-native-confirmation-code-field`), and secure token storage via `expo-secure-store`.
- **Profile Management (`myApp/app/(profile)`):** User profile screens with avatar/image picker support.
- **Real-Time Messaging (`myApp/app/chat`, `myApp/app/mychat`, `myApp/hubs/chatHub.ts`):** Live chat powered by SignalR (`@microsoft/signalr`).
- **Debugging Tools:** Built-in network request logger (`myApp/app/logger.tsx` via `react-native-network-logger`).

## Getting Started

### 1. Backend (`WebApiReact/`)

> **Security note:** Never commit real database connection strings or JWT signing keys to `appsettings.json`. Use `dotnet user-secrets` or environment variables instead.

Required configuration keys:

- `ConnectionStrings:DefaultConnection` — PostgreSQL connection string
- `Jwt:Key` — Signing key for JWT tokens
- `ImagesDir` — Directory for stored images
- `ImageSizes` — Array of generated image sizes

```bash
cd WebApiReact/WebApiReact

# Configure secrets locally (example)
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Database=reactnative_db;Username=postgres;Password=YOUR_PASSWORD"
dotnet user-secrets set "Jwt:Key" "YOUR_STRONG_SECRET_KEY"

# Apply migrations and run
dotnet ef database update
dotnet run
```

You can also build and run the backend container using the `Dockerfile` in `WebApiReact/`.

### 2. Mobile Client (`myApp/`)

```bash
cd myApp
npm install
```

Configure the backend API URL in a local `.env` file, then start Expo:

```bash
npx expo start
```
