# Firebase Google Auth Integration TODO

## Approved Plan Steps:
1. [x] Install Firebase SDK: `npm install firebase`
2. [x] Create src/lib/firebase.ts with config/init/auth providers
3. [x] Create src/lib/useAuth.ts custom hook (signInGoogle, signOut, user state)
4. [x] Update src/components/Navbar.tsx: Add Sign In with Google button (onClick handler), conditional Sign Out
5. [ ] Test: `npm run dev`, click button, verify Google popup/auth state
6. [ ] Optional: Protect /apply, /jobs with middleware (Firebase user check)
7. [ ] Integrate backend: Link Firebase UID to PostgreSQL users table (if exists)

Progress will be updated after each step.
