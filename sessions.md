# Authentication Implementation

This codebase uses **NextAuth.js (Auth.js)** with **Google OAuth 2.0** for authentication, combined with **JWT-based sessions** and **PostgreSQL** for storing OAuth tokens.

## Components

### 1. NextAuth.js Setup (`lib/auth.ts`)

The authentication is configured with:
- **Provider**: Google OAuth only
- **Session Strategy**: JWT (not database sessions)
- **Custom Login Page**: `/login`

```typescript
export const authOptions: NextAuthOptions = {
  secret: authSecret,
  pages: { signIn: "/login" },
  session: { strategy: "jwt" },
  providers: [GoogleProvider({ ... })],
  callbacks: { jwt, session }
}
```

### 2. Google OAuth Configuration

The app requests these scopes:
- `openid email profile` - Basic user info
- `https://www.googleapis.com/auth/calendar` - Google Calendar access

Key settings:
- `access_type: "offline"` - To get refresh tokens
- `prompt: "consent"` - To ensure refresh token is issued

### 3. Database Schema (`db/schema.ts`)

Three main tables:

**`users` table:**
- Stores user profile: id, name, email, emailVerified, image, timestamps

**`accounts` table:**
- Stores OAuth tokens and metadata:
  - `accessToken`, `refreshToken`
  - `accessTokenExpiresAt`, `refreshTokenExpiresAt`
  - `scope`, `idToken`
  - Links to `users` via `userId`

**`sessions` table:**
- Custom session table (not used by NextAuth in JWT mode; likely for app-specific tracking)

### 4. User Account Management (`upsertGoogleAccount`)

When a user signs in with Google:
1. Checks if user exists by email
2. Creates or updates user record
3. Creates or updates account record with OAuth tokens
4. Stores access token, refresh token, expiry, and scopes

**Why this matters**: The tokens are stored in the database so the app can make Google Calendar API calls on behalf of users.

### 5. JWT Callback Flow

```typescript
async jwt({ token, account, profile }) {
  if (account?.provider === "google") {
    // 1. Save user & tokens to database
    const user = await upsertGoogleAccount({ account, profile });
    
    // 2. Embed user ID in JWT token
    token.uid = user.id;
    token.email = user.email;
    token.name = user.name;
    token.picture = user.image;
  }
  return token;
}
```

### 6. Session Callback

```typescript
async session({ session, token }) {
  // Transfers data from JWT token to session object
  if (session.user && token.uid) {
    session.user.id = token.uid;
    session.user.email = token.email;
    // ... etc
  }
  return session;
}
```

### 7. API Route Handler (`app/api/auth/[...nextauth]/route.ts`)

NextAuth catch-all route handles:
- `/api/auth/signin`
- `/api/auth/callback/google`
- `/api/auth/signout`
- `/api/auth/session`

### 8. Client-Side Usage (`lib/auth-client.ts`)

Re-exports NextAuth React hooks:
- `signIn()` - Initiate Google OAuth
- `signOut()` - Sign out
- `useSession()` - Get current session

### 9. Server-Side Usage

```typescript
import { getServerAuthSession } from "@/lib/auth";

// In server components or API routes
const session = await getServerAuthSession();
if (!session) {
  // User not authenticated
}
```

### 10. Token Refresh (`lib/google-calendar.ts`)

When making Google Calendar API calls:
1. Fetches stored access token from `accounts` table
2. Checks if expired
3. If expired, uses refresh token to get new access token
4. Updates database with new token

## Authentication Flow

1. User clicks "Sign in with Google" on `/login`
2. Redirected to Google OAuth consent screen
3. User grants permissions (including Calendar)
4. Google redirects to `/api/auth/callback/google`
5. NextAuth processes the callback:
   - `upsertGoogleAccount()` saves/updates user and tokens
   - JWT callback embeds user ID in token
   - Session callback populates session
6. User redirected to `/dashboard`
7. Session stored as JWT (cookie), not in database

## Security Features

- ✅ JWT-based sessions (stateless)
- ✅ OAuth tokens stored securely in PostgreSQL
- ✅ Automatic token refresh for expired access tokens
- ✅ Email uniqueness enforced in database
- ✅ Environment variables for secrets

## Why This Design?

- **Calendar Integration**: Stores OAuth tokens to make Google Calendar API calls
- **Offline Access**: Refresh tokens enable long-term access
- **User Management**: Database tracks users and their OAuth accounts
- **Scalable**: JWT sessions avoid database lookups on every request

This setup enables both authentication AND Google Calendar API access for booking features.

