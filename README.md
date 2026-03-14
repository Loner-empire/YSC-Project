# Youth Spark Careers

## Tech Stack

- **Frontend**: Next.js 14 (App Router), Tailwind CSS
- **Backend**: Next.js API Routes
- **Database**: PostgreSQL (local)
- **Storage**: Local filesystem
- **Auth**: JWT stored in httpOnly cookies
- **Email**: Console logging (optional SMTP)

## Prerequisites

- Node.js 18+
- PostgreSQL 13+

## Setup Instructions

### 1. Clone and Install

```bash
git clone <your-repo-url>
cd youth-spark-careers
npm install
```

### 2. Environment Variables

Create `.env.local` in the project root:

```env
# Database (required)
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/postgres

# JWT Secret (required - any random string)
JWT_SECRET=your-secret-key-here-minimum-32-characters-long

# Admin email for notifications (optional)
ADMIN_EMAIL=admin@localhost

# App URL (optional, defaults to localhost:3000)
NEXT_PUBLIC_APP_URL=http://localhost:3000

# SMTP (optional - only if you want email notifications)
# SMTP_HOST=smtp.gmail.com
# SMTP_PORT=587
# SMTP_USER=your-email@gmail.com
# SMTP_PASS=your-app-password
```

### 3. Database Setup

1. Start PostgreSQL service
2. Create the database schema:

```bash
psql -U postgres -d postgres -f schema.sql
```

Or on Windows:
```bash
"C:\Program Files\PostgreSQL\13\bin\psql.exe" -U postgres -d postgres -f schema.sql
```

The schema creates: `jobs`, `applications`, `blog_posts`, `admin_users` tables with sample data.

### 4. Create Admin User

```bash
node scripts/create-admin.js admin@localhost yourpassword superadmin
```

### 5. Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

Admin panel: [http://localhost:3000/admin/login](http://localhost:3000/admin/login)

---

## Features

- **Public Site**: Job listings, job application form, blog, contact form
- **Admin Panel**: Dashboard, manage jobs, applications, blog posts
- **File Uploads**: CVs and certificates stored locally in `/public/uploads`
- **Email Notifications**: Logged to console (optional SMTP configuration)

---

## Admin User Management

```bash
# Create a new admin
node scripts/create-admin.js newadmin@localhost password123 admin

# Update a password
node scripts/create-admin.js admin@localhost newpassword superadmin
```

Admin roles:
- `admin` – full access to applications, jobs, blog
- `superadmin` – same as admin (extend as needed)

---

## Security Notes

- All cookies are `httpOnly`, `secure` (in production), and `sameSite: strict`
- Passwords are hashed using `bcryptjs` with a cost factor of 12
- File uploads are type-checked and size-limited server-side
- Rate limiting is applied to form submissions and login attempts
- Security headers (X-Frame-Options, X-Content-Type-Options) are set via `next.config.js`
- All sensitive configuration is stored in environment variables

---

## Project Structure

```
src/
  app/
    (public pages)    - page.tsx, jobs/, apply/, blog/, contact/
    admin/            - login/, dashboard/, jobs/, applications/, blog/
    api/              - REST API routes
  components/         - Shared React components
  lib/                - db.ts, auth.ts, storage.ts, email.ts, rateLimit.ts
  types/              - index.ts (shared TypeScript types)
scripts/
  create-admin.js     - CLI to create admin users
public/
  uploads/            - Local file storage
schema.sql            - Database schema and sample data
