# Keep Reading Micro-Credentials Platform - Implementation Blueprint

## Table of Contents
1. [High-Level Blueprint](#high-level-blueprint)
2. [Implementation Phases](#implementation-phases)
3. [LLM Implementation Prompts](#llm-implementation-prompts)

---

## High-Level Blueprint

### Architecture Overview
This PoC consists of three main layers:
1. **Database Layer** - SQLite with user, credential, and metadata tables
2. **Backend Layer** - FastAPI with authentication, CRUD operations, and Blockcerts integration
3. **Frontend Layer** - Next.js with admin and student portals

### Development Strategy
- **Incremental Development**: Each step builds on previous work
- **Vertical Slices**: Implement complete features end-to-end before moving to next feature
- **Test Early**: Manual testing after each step to ensure integration
- **No Orphaned Code**: Every piece of code wired up immediately

### Technology Stack
- **Frontend**: Next.js 14+ (App Router), React, TypeScript, Tailwind CSS
- **Backend**: FastAPI, Python 3.10+, SQLAlchemy, Pydantic
- **Database**: SQLite (development), PostgreSQL-compatible schema
- **Blockchain**: Ethereum Sepolia via Infura, Blockcerts cert-tools & cert-issuer
- **Auth**: JWT tokens, bcrypt password hashing

---

## Implementation Phases

### Phase 1: Foundation & Infrastructure (Steps 1-5)
- Project setup with monorepo structure
- Database schema and models
- Basic authentication system
- Initial API structure
- Development environment configuration

### Phase 2: Core Backend API (Steps 6-10)
- User management endpoints
- Credential CRUD operations
- Authorization middleware
- Data validation
- Error handling

### Phase 3: Basic Frontend (Steps 11-15)
- Next.js app structure
- Authentication UI (login/logout)
- Admin dashboard shell
- Student dashboard shell
- API client setup

### Phase 4: Admin Features (Steps 16-20)
- Credential creation form
- Student listing
- Credential listing with filters
- Credential detail view
- Integration testing

### Phase 5: Student Features (Steps 21-25)
- Wallet setup flow
- Credential listing for students
- Credential detail view
- Profile management
- Download functionality

### Phase 6: Blockchain Integration (Steps 26-30)
- Blockcerts configuration
- Certificate generation (cert-tools)
- Blockchain issuance (cert-issuer)
- Transaction tracking
- Verification links

### Phase 7: Polish & Testing (Steps 31-35)
- Error handling improvements
- Loading states
- UI/UX refinements
- End-to-end testing
- Documentation

---

## LLM Implementation Prompts

### Context: Project Overview
This is a blockchain-based micro-credentials platform for educational institutions. Students earn verifiable credentials stored on Ethereum blockchain using the Blockcerts standard. Admins create credential records, and students claim them to their Blockcerts wallets.

**Tech Stack**: Next.js (frontend), FastAPI (backend), SQLite (database), Ethereum Sepolia (blockchain), Blockcerts

**Key Concepts**:
- Credentials are created by admins but not issued until students claim them
- Students need a Blockcerts wallet public key to receive credentials
- Credentials are anchored to Ethereum blockchain using Merkle trees
- The system follows W3C Verifiable Credentials standards

---

## Step 1: Project Initialization & Structure

### Context
Setting up the monorepo project structure with both frontend (Next.js) and backend (FastAPI) in a clean, organized way.

### Prompt

```
Create the initial project structure for a full-stack application with Next.js frontend and FastAPI backend.

Requirements:
1. Create a monorepo structure with:
   - `/backend` directory for FastAPI
   - `/frontend` directory for Next.js
   - Root-level `.gitignore`, `README.md`

2. Backend setup:
   - Initialize Python project with `pyproject.toml` (using Poetry) or `requirements.txt`
   - Required dependencies: fastapi, uvicorn, sqlalchemy, pydantic, python-jose[cryptography], passlib[bcrypt], python-multipart, python-dotenv
   - Create `backend/app/__init__.py` as Python package
   - Create `backend/main.py` with basic FastAPI app and health check endpoint
   - Create `backend/.env.example` with placeholder environment variables

3. Frontend setup:
   - Initialize Next.js 14+ with TypeScript, Tailwind CSS, App Router
   - Create basic folder structure: `app/`, `components/`, `lib/`, `types/`
   - Create `frontend/.env.local.example` with placeholder environment variables

4. Root configuration:
   - Create `.gitignore` ignoring node_modules, .env, __pycache__, .venv, .next
   - Create `README.md` with project overview and setup instructions
   - Optional: `docker-compose.yml` for local development (if using containerization)

5. Initial files to create:
   - `backend/main.py` with FastAPI app and GET `/health` endpoint returning {"status": "ok"}
   - `frontend/app/page.tsx` with simple welcome message
   - Both `.env.example` files with comments explaining each variable

Output:
- Complete file structure tree
- All initial files with content
- Instructions to run both frontend and backend locally
```

### Deliverables
- [ ] Project structure created with `/backend` and `/frontend` directories
- [ ] Backend runs successfully with `uvicorn main:app --reload` on port 8000
- [ ] Frontend runs successfully with `npm run dev` on port 3000
- [ ] `/health` endpoint returns 200 OK with `{"status": "ok"}`
- [ ] Both `.env.example` files present with documented variables
- [ ] README.md contains setup and run instructions

---

## Step 2: Database Schema & Models

### Context
Create SQLite database with SQLAlchemy ORM models for users, credentials, and metadata tables as defined in the spec.

### Prompt

```
Implement the database layer using SQLAlchemy for a credential management system.

Requirements:
1. Create `backend/app/database.py`:
   - SQLAlchemy engine setup for SQLite
   - SessionLocal and Base configuration
   - get_db() dependency for FastAPI

2. Create `backend/app/models.py` with three models:

   **User Model**:
   - id: UUID primary key (use uuid.uuid4 as default)
   - username: String(50), unique, not null
   - password_hash: String(255), not null
   - email: String(255), unique, not null
   - full_name: String(255), not null
   - role: Enum('admin', 'student'), not null
   - wallet_public_key: String(255), nullable (for students)
   - created_at: DateTime, default now
   - updated_at: DateTime, default now, onupdate now

   **Credential Model**:
   - id: UUID primary key
   - student_id: UUID foreign key to users(id)
   - credential_identifier: String(255), unique, not null (auto-generated)
   - subject: String(255), not null
   - topic: String(255), not null
   - assessment_score: Numeric(5,2), not null
   - assessment_date: Date, not null
   - passing_threshold: Numeric(5,2), not null
   - status: Enum('pending', 'issued', 'failed'), not null, default 'pending'
   - blockchain_tx_hash: String(255), nullable
   - credential_hash: String(255), nullable
   - credential_json: JSON, nullable
   - issued_at: DateTime, nullable
   - created_by: UUID foreign key to users(id)
   - created_at: DateTime, default now
   - updated_at: DateTime, default now, onupdate now
   - Relationship: student (backref to User)

   **CredentialMetadata Model**:
   - id: UUID primary key
   - credential_id: UUID foreign key to credentials(id)
   - metadata_key: String(255), not null
   - metadata_value: Text, nullable
   - created_at: DateTime, default now
   - Relationship: credential (backref to Credential)

3. Create `backend/app/init_db.py`:
   - Function to create all tables
   - Function to seed initial admin and student accounts (use bcrypt for passwords)
   - Sample data:
     - Admin: username="admin1", password="admin123", email="admin@keepreading.org"
     - Student: username="student1", password="student123", email="student1@keepreading.org"

4. Update `backend/.env.example`:
   - DATABASE_URL=sqlite:///./keepreading.db

5. Add database initialization to `backend/main.py`:
   - On startup, create tables if they don't exist
   - Import and use init_db module

Output:
- Complete models with proper relationships
- Database initialization script
- Instructions to initialize database and verify tables created
```

### Deliverables
- [ ] `database.py`, `models.py`, `init_db.py` files created
- [ ] SQLite database file created successfully
- [ ] Three tables present: users, credentials, credential_metadata
- [ ] Seed data inserted: 1 admin and 1 student account
- [ ] Can query database and see sample users with `sqlite3 keepreading.db "SELECT * FROM users;"`

---

## Step 3: Authentication System - Backend

### Context
Implement JWT-based authentication with password hashing, login endpoint, and token verification.

### Prompt

```
Implement a secure authentication system for the FastAPI backend using JWT tokens.

Requirements:
1. Create `backend/app/auth.py`:
   - Function `hash_password(password: str) -> str` using bcrypt
   - Function `verify_password(plain: str, hashed: str) -> bool`
   - Function `create_access_token(data: dict) -> str` creating JWT with expiration
   - Function `decode_access_token(token: str) -> dict` validating and decoding JWT
   - Function `get_current_user(token: str, db: Session) -> User` dependency for protected routes

2. Create `backend/app/schemas.py` with Pydantic models:
   - LoginRequest: username, password
   - LoginResponse: access_token, token_type, user (id, username, email, role)
   - UserResponse: id, username, email, full_name, role, wallet_public_key

3. Create `backend/app/routers/auth.py`:
   - POST `/api/auth/login` endpoint:
     - Accept LoginRequest
     - Query user by username
     - Verify password
     - Create JWT token with user_id and role in payload
     - Return LoginResponse
   - POST `/api/auth/logout` endpoint (for now, just return 204):
     - Require authentication
     - Return 204 No Content (client-side token removal)

4. Update `backend/main.py`:
   - Include auth router with prefix `/api/auth`
   - Add CORS middleware allowing frontend origin

5. Update `backend/.env.example`:
   - JWT_SECRET=your-secret-key-change-in-production
   - JWT_ALGORITHM=HS256
   - JWT_EXPIRATION_MINUTES=60

6. Error handling:
   - Return 401 for invalid credentials
   - Return 422 for validation errors
   - Return 401 for expired/invalid tokens

Output:
- Complete authentication module
- Login endpoint that returns JWT token
- Protected route example using get_current_user dependency
- Instructions to test login with curl or Postman
```

### Deliverables
- [ ] `auth.py`, `schemas.py`, `routers/auth.py` created
- [ ] POST `/api/auth/login` endpoint works
- [ ] Login with admin1/admin123 returns JWT token
- [ ] Invalid credentials return 401 error
- [ ] JWT token contains user_id and role in payload
- [ ] Can decode token manually to verify contents

---

## Step 4: Student Endpoints - Backend

### Context
Create API endpoints for students to view profile, update wallet, and list their credentials.

### Prompt

```
Implement student-facing API endpoints in the FastAPI backend.

Requirements:
1. Update `backend/app/schemas.py` with new schemas:
   - UpdateWalletRequest: wallet_public_key (string, min 26 chars)
   - UpdateWalletResponse: success (bool), wallet_public_key (string)
   - CredentialListItem: id, credential_identifier, subject, topic, assessment_score, assessment_date, status, blockchain_tx_hash, credential_hash, issued_at
   - CredentialListResponse: credentials (list of CredentialListItem)
   - CredentialDetailResponse: extends CredentialListItem, adds credential_json

2. Create `backend/app/routers/student.py`:

   **GET `/api/student/profile`**:
   - Require authentication (student role only)
   - Return current user's profile (UserResponse schema)

   **PUT `/api/student/wallet`**:
   - Require authentication (student role only)
   - Accept UpdateWalletRequest
   - Validate wallet_public_key format (basic validation: length > 26)
   - Update user's wallet_public_key in database
   - Return UpdateWalletResponse

   **GET `/api/student/credentials`**:
   - Require authentication (student role only)
   - Query credentials where student_id = current_user.id
   - Order by created_at DESC
   - Return CredentialListResponse

   **GET `/api/student/credentials/{credential_id}`**:
   - Require authentication (student role only)
   - Query credential by id
   - Verify credential belongs to current user (403 if not)
   - Return CredentialDetailResponse

3. Authorization helper:
   - Create `backend/app/dependencies.py`:
     - `require_student()` dependency: checks user.role == 'student', raises 403 if not
     - `require_admin()` dependency: checks user.role == 'admin', raises 403 if not

4. Update `backend/main.py`:
   - Include student router with prefix `/api/student`

5. Error handling:
   - 401 for unauthenticated requests
   - 403 for wrong role or accessing other user's data
   - 404 for credential not found
   - 422 for validation errors

Output:
- Complete student router with all endpoints
- Role-based authorization working
- Instructions to test each endpoint with sample JWT token
```

### Deliverables
- [ ] `routers/student.py` and `dependencies.py` created
- [ ] GET `/api/student/profile` returns student data for authenticated student
- [ ] PUT `/api/student/wallet` updates wallet_public_key successfully
- [ ] GET `/api/student/credentials` returns empty list (no credentials yet)
- [ ] Admin trying to access student endpoints gets 403 error
- [ ] Unauthenticated requests return 401

---

## Step 5: Admin Endpoints - Backend

### Context
Create API endpoints for admins to list students, create credentials, and view all credentials with filtering.

### Prompt

```
Implement admin-facing API endpoints in the FastAPI backend for credential management.

Requirements:
1. Update `backend/app/schemas.py`:
   - StudentListItem: id, username, email, full_name, wallet_public_key
   - StudentListResponse: students (list), total (int)
   - CreateCredentialRequest: student_id (UUID), subject, topic, assessment_score, assessment_date, passing_threshold, metadata (dict, optional)
   - CreateCredentialResponse: success (bool), credential_id (UUID), credential_identifier, status
   - AdminCredentialListItem: id, student (StudentListItem), credential_identifier, subject, topic, assessment_score, assessment_date, status, blockchain_tx_hash, issued_at, created_at
   - AdminCredentialListResponse: credentials (list), total (int)
   - AdminCredentialDetailResponse: extends AdminCredentialListItem, adds passing_threshold, credential_hash, credential_json, metadata (list of key-value pairs)

2. Create `backend/app/routers/admin.py`:

   **GET `/api/admin/students`**:
   - Require admin authentication
   - Accept query params: search (optional), limit (default 50), offset (default 0)
   - Query users where role='student'
   - If search provided, filter by username/email/full_name ILIKE search
   - Return StudentListResponse with total count

   **GET `/api/admin/credentials`**:
   - Require admin authentication
   - Accept query params: student_id, status, subject, from_date, to_date, limit, offset
   - Query credentials with filters
   - Join with student user data
   - Order by created_at DESC
   - Return AdminCredentialListResponse

   **POST `/api/admin/credentials`**:
   - Require admin authentication
   - Accept CreateCredentialRequest
   - Validate student exists and is a student role
   - Generate credential_identifier (format: "KR-{year}-{random_6_chars}")
   - Create Credential record with status='pending'
   - If metadata provided, create CredentialMetadata records
   - Set created_by to current admin user
   - Return CreateCredentialResponse

   **GET `/api/admin/credentials/{credential_id}`**:
   - Require admin authentication
   - Query credential by id with student join
   - Query related metadata
   - Return AdminCredentialDetailResponse

3. Helper function in `backend/app/utils.py`:
   - `generate_credential_identifier()`: returns format "KR-{year}-{random_string}"
   - Use secrets module for random string generation

4. Update `backend/main.py`:
   - Include admin router with prefix `/api/admin`

5. Validation:
   - assessment_score must be between 0 and 100
   - passing_threshold must be between 0 and 100
   - assessment_date cannot be in the future
   - student_id must reference existing student user

Output:
- Complete admin router with all endpoints
- Credential creation working with validation
- Search and filtering working
- Instructions to test creating a credential for student1
```

### Deliverables
- [ ] `routers/admin.py` and `utils.py` created
- [ ] GET `/api/admin/students` returns list with student1
- [ ] POST `/api/admin/credentials` creates credential successfully
- [ ] Created credential has status='pending' and valid credential_identifier
- [ ] GET `/api/admin/credentials` returns the created credential
- [ ] GET `/api/admin/credentials/{id}` returns credential details
- [ ] Student cannot access admin endpoints (403 error)

---

## Step 6: Frontend Authentication Setup

### Context
Set up Next.js app with authentication context, API client, and login page.

### Prompt

```
Create the authentication infrastructure for the Next.js frontend with login page and protected routes.

Requirements:
1. Create `frontend/lib/api.ts`:
   - API client with base URL from environment variable
   - Functions: login(username, password), logout()
   - Helper function to get/set/remove token from localStorage
   - Axios instance with auth token interceptor

2. Create `frontend/types/index.ts`:
   - User type: { id: string, username: string, email: string, full_name: string, role: 'admin' | 'student', wallet_public_key?: string }
   - AuthContextType: { user: User | null, login: fn, logout: fn, loading: boolean }

3. Create `frontend/components/AuthProvider.tsx`:
   - React context for authentication state
   - Load user from token on mount
   - Provide login/logout functions
   - Store token in localStorage

4. Create `frontend/app/login/page.tsx`:
   - Login form with username and password fields
   - Call login API on submit
   - On success, redirect to appropriate dashboard (admin or student)
   - Show error message for invalid credentials
   - Use Tailwind CSS for styling

5. Create `frontend/components/ProtectedRoute.tsx`:
   - Component that checks authentication
   - Redirects to /login if not authenticated
   - Optionally checks role (admin or student)
   - Shows loading state while checking auth

6. Update `frontend/app/layout.tsx`:
   - Wrap children with AuthProvider
   - Add basic styling and meta tags

7. Update `frontend/.env.local.example`:
   - NEXT_PUBLIC_API_URL=http://localhost:8000

8. Create `frontend/lib/hooks.ts`:
   - useAuth() hook to access auth context
   - useRequireAuth() hook that redirects if not authenticated

Output:
- Complete authentication system for frontend
- Login page with form
- Auth context accessible throughout app
- Instructions to test login flow
```

### Deliverables
- [ ] Login page accessible at `http://localhost:3000/login`
- [ ] Can login with admin1/admin123 and see success
- [ ] Token stored in localStorage after login
- [ ] Auth context provides user data throughout app
- [ ] Invalid login shows error message
- [ ] Protected routes redirect to login when not authenticated

---

## Step 7: Admin Dashboard Shell

### Context
Create the basic admin dashboard layout with navigation and placeholder pages.

### Prompt

```
Build the admin dashboard shell with navigation, layout, and placeholder pages.

Requirements:
1. Create `frontend/app/admin/layout.tsx`:
   - Protected layout requiring admin role
   - Navigation sidebar/header with links:
     - Dashboard (/)
     - Credentials (/admin/credentials)
     - Students (/admin/students)
     - Logout button
   - Keep Reading branding/logo placeholder
   - Responsive design with Tailwind CSS

2. Create `frontend/app/admin/page.tsx` (Dashboard):
   - Protected route for admins
   - Statistics cards (placeholder data for now):
     - Total Credentials Issued
     - Pending Credentials
     - Total Students
     - Recent Activity
   - "Create New Credential" button (navigates to /admin/credentials/create)
   - Welcome message with admin's name

3. Create `frontend/app/admin/credentials/page.tsx`:
   - Placeholder page with title "Credentials"
   - Empty state message: "Credential list coming soon"

4. Create `frontend/app/admin/students/page.tsx`:
   - Placeholder page with title "Students"
   - Empty state message: "Student list coming soon"

5. Create `frontend/app/admin/credentials/create/page.tsx`:
   - Placeholder page with title "Create Credential"
   - Message: "Form coming soon"

6. Create `frontend/components/admin/Sidebar.tsx`:
   - Reusable sidebar component
   - Navigation links with active state styling
   - User info display
   - Logout button that calls auth context logout

7. Add redirect on login:
   - If user role is 'admin', redirect to /admin
   - If user role is 'student', redirect to /student

Output:
- Complete admin dashboard shell
- All pages accessible and protected
- Navigation working between pages
- Instructions to access admin dashboard after login
```

### Deliverables
- [ ] Can login as admin1 and redirect to `/admin`
- [ ] Admin dashboard shows welcome message with admin name
- [ ] Navigation links work and show active state
- [ ] Statistics cards display with placeholder data
- [ ] Clicking "Create New Credential" navigates to create page
- [ ] Logout button works and redirects to login
- [ ] Student user cannot access admin pages (redirects or shows error)

---

## Step 8: Student Dashboard Shell

### Context
Create the basic student dashboard layout with navigation and placeholder pages.

### Prompt

```
Build the student dashboard shell with navigation, layout, and placeholder pages.

Requirements:
1. Create `frontend/app/student/layout.tsx`:
   - Protected layout requiring student role
   - Navigation header with links:
     - Dashboard (/)
     - My Credentials (/student/credentials)
     - Profile (/student/profile)
     - Logout button
   - Keep Reading branding
   - Responsive design

2. Create `frontend/app/student/page.tsx` (Dashboard):
   - Protected route for students
   - Statistics cards (placeholder):
     - Total Credentials Earned
     - Average Score
     - Recent Achievements
   - Wallet status indicator:
     - If wallet_public_key is null: "⚠️ Set up your wallet to claim credentials"
     - If wallet_public_key exists: "✅ Wallet connected"
   - Button to set up wallet (navigates to /student/profile)
   - List of recent credentials (placeholder: "No credentials yet")

3. Create `frontend/app/student/credentials/page.tsx`:
   - Placeholder page with title "My Credentials"
   - Empty state: "You haven't earned any credentials yet"

4. Create `frontend/app/student/profile/page.tsx`:
   - Placeholder page with title "Profile"
   - Display user info: name, email, username
   - Display wallet status
   - Placeholder for wallet setup form

5. Create `frontend/components/student/Header.tsx`:
   - Reusable header component
   - Navigation links
   - User info with dropdown

6. Add redirect on login:
   - Update login page to redirect students to /student

Output:
- Complete student dashboard shell
- All pages accessible and protected
- Navigation working
- Wallet status displayed
- Instructions to test student dashboard
```

### Deliverables
- [ ] Can login as student1 and redirect to `/student`
- [ ] Student dashboard shows welcome message
- [ ] Wallet status shows warning (no wallet set up yet)
- [ ] Navigation works between pages
- [ ] Profile page displays student info
- [ ] Logout works
- [ ] Admin user cannot access student pages

---

## Step 9: Admin - Student List Page

### Context
Implement the admin students list page with API integration, search, and pagination.

### Prompt

```
Build the admin students list page with search functionality and data table.

Requirements:
1. Create `frontend/lib/api.ts` additions:
   - fetchStudents(params: { search?: string, limit?: number, offset?: number })
   - Returns StudentListResponse from backend

2. Create `frontend/components/admin/StudentTable.tsx`:
   - Data table component with columns:
     - Full Name
     - Username
     - Email
     - Wallet Status (icon: ✅ if has wallet, ⚠️ if not)
   - Props: students array
   - Responsive design with Tailwind

3. Update `frontend/app/admin/students/page.tsx`:
   - Fetch students on mount using API
   - Search input that filters students
   - Display StudentTable with fetched data
   - Loading state while fetching
   - Error state if fetch fails
   - Pagination controls (if total > limit)
   - Empty state: "No students found"

4. Create `frontend/components/LoadingSpinner.tsx`:
   - Reusable loading spinner component

5. Add error handling:
   - Display user-friendly error messages
   - Retry button on error

Output:
- Working students list page
- Search functionality
- Pagination working
- Loading and error states
- Instructions to verify data matches backend
```

### Deliverables
- [ ] `/admin/students` page shows student1 in table
- [ ] Search filters students by name/username/email
- [ ] Wallet status column shows ⚠️ (student1 has no wallet yet)
- [ ] Loading spinner shows while fetching
- [ ] Pagination controls appear if >50 students
- [ ] Table is responsive on mobile

---

## Step 10: Admin - Create Credential Form

### Context
Build the credential creation form with validation, student selection, and API integration.

### Prompt

```
Implement the admin credential creation form with all required fields and validation.

Requirements:
1. Create `frontend/lib/api.ts` additions:
   - createCredential(data: CreateCredentialRequest)
   - Returns CreateCredentialResponse

2. Create `frontend/components/admin/StudentSelect.tsx`:
   - Searchable dropdown component for selecting student
   - Fetches students from API
   - Displays student name and email
   - Search by name or email

3. Update `frontend/app/admin/credentials/create/page.tsx`:
   - Form with fields:
     - Student (StudentSelect component)
     - Subject (text input)
     - Topic (text input)
     - Assessment Score (number input, 0-100)
     - Assessment Date (date picker)
     - Passing Threshold (number input, 0-100, default 70)
     - Metadata (optional, key-value pairs, dynamic add/remove)
   - Client-side validation:
     - All required fields filled
     - Score and threshold between 0-100
     - Assessment date not in future
   - On submit:
     - Call createCredential API
     - Show success message
     - Redirect to credentials list
   - Error handling with user-friendly messages

4. Create `frontend/components/admin/MetadataInput.tsx`:
   - Component for adding key-value metadata pairs
   - Add/remove buttons
   - Props: value, onChange

5. Use react-hook-form for form management:
   - Install and configure
   - Validation rules
   - Error display

Output:
- Complete credential creation form
- All validations working
- Successfully creates credential in database
- Redirects after success
- Instructions to test creating a credential
```

### Deliverables
- [ ] `/admin/credentials/create` form displays with all fields
- [ ] Can select student1 from dropdown
- [ ] Can fill all required fields
- [ ] Form validation prevents invalid submissions
- [ ] Successfully creates credential and redirects
- [ ] New credential appears in database with status='pending'
- [ ] Error messages display for validation failures

---

## Step 11: Admin - Credentials List Page

### Context
Build the credentials list page with filtering, sorting, and credential details.

### Prompt

```
Implement the admin credentials list page with filtering and data table.

Requirements:
1. Create `frontend/lib/api.ts` additions:
   - fetchCredentials(params: { student_id?, status?, subject?, from_date?, to_date?, limit?, offset? })
   - Returns AdminCredentialListResponse

2. Create `frontend/components/admin/CredentialTable.tsx`:
   - Data table with columns:
     - Student Name
     - Subject
     - Topic
     - Score
     - Assessment Date
     - Status (badge with color coding)
     - Actions (View Details button)
   - Click row or button to navigate to detail page
   - Sort by clicking column headers

3. Create `frontend/components/StatusBadge.tsx`:
   - Reusable status badge component
   - Color coding: pending=yellow, issued=green, failed=red

4. Update `frontend/app/admin/credentials/page.tsx`:
   - Fetch credentials on mount
   - Filter controls:
     - Student search/select
     - Status dropdown (all, pending, issued, failed)
     - Subject text filter
     - Date range picker
     - "Apply Filters" button
   - Display CredentialTable
   - Pagination
   - Loading and error states
   - Empty state: "No credentials found"

5. Create `frontend/components/admin/CredentialFilters.tsx`:
   - Reusable filter component
   - Props: filters, onFilterChange
   - All filter inputs grouped

Output:
- Working credentials list page
- Filtering works for all fields
- Table displays credentials correctly
- Status badges color-coded
- Navigation to detail page
- Instructions to verify credentials displayed
```

### Deliverables
- [ ] `/admin/credentials` displays credentials in table
- [ ] Credential created in Step 10 appears in list
- [ ] Status badge shows "pending" in yellow
- [ ] Can filter by student, status, subject
- [ ] Date range filter works
- [ ] Click "View Details" navigates to detail page
- [ ] Sorting by columns works

---

## Step 12: Admin - Credential Detail Page

### Context
Build the credential detail view showing all information and metadata.

### Prompt

```
Implement the admin credential detail page with all credential information.

Requirements:
1. Create `frontend/lib/api.ts` additions:
   - fetchCredentialDetail(credentialId: string)
   - Returns AdminCredentialDetailResponse

2. Create `frontend/app/admin/credentials/[id]/page.tsx`:
   - Fetch credential detail by ID from URL params
   - Display credential information in sections:

     **Student Information**:
     - Full name
     - Email
     - Wallet status

     **Credential Information**:
     - Credential ID
     - Subject
     - Topic
     - Assessment Score (with visual indicator/progress bar)
     - Assessment Date
     - Passing Threshold
     - Status (badge)

     **Blockchain Information** (if issued):
     - Transaction Hash (with link to Sepolia Etherscan)
     - Credential Hash
     - Issued At timestamp

     **Metadata** (if any):
     - Display all metadata key-value pairs

   - Loading state
   - Error state (credential not found)
   - Back button to credentials list

3. Create `frontend/components/admin/CredentialDetailCard.tsx`:
   - Reusable card component for displaying credential sections
   - Clean, organized layout

4. Create `frontend/components/ScoreIndicator.tsx`:
   - Visual score display with progress bar
   - Color coding based on score vs threshold

Output:
- Complete credential detail page
- All information displayed clearly
- Blockchain links (placeholder for now, will be active after blockchain integration)
- Back navigation working
- Instructions to view credential detail
```

### Deliverables
- [ ] `/admin/credentials/[id]` displays credential details
- [ ] Student information section shows student1 data
- [ ] Credential information shows all fields
- [ ] Blockchain section shows "Not yet issued" message
- [ ] Metadata displays if present
- [ ] Score indicator shows visual representation
- [ ] Back button navigates to list
- [ ] Invalid ID shows error state

---

## Step 13: Student - Wallet Setup Flow

### Context
Implement the wallet setup interface for students to provide their Blockcerts wallet public key.

### Prompt

```
Build the student wallet setup flow with instructions and key input.

Requirements:
1. Create `frontend/lib/api.ts` additions:
   - updateWallet(walletPublicKey: string)
   - Returns UpdateWalletResponse

2. Create `frontend/components/student/WalletSetupInstructions.tsx`:
   - Step-by-step instructions component:
     1. Download Blockcerts Wallet (with links)
     2. Create wallet and save recovery phrase
     3. Navigate to Settings
     4. Copy Public Key/Address
     5. Paste below
   - Expandable/collapsible instructions
   - Links to Blockcerts resources

3. Update `frontend/app/student/profile/page.tsx`:
   - Display current wallet status:
     - If no wallet: show WalletSetupInstructions
     - If has wallet: show masked wallet key with copy button

   - Wallet input form (if no wallet):
     - Text input for public key
     - Validation: minimum 26 characters
     - "Connect Wallet" button
     - Help text

   - On submit:
     - Call updateWallet API
     - Show success message
     - Update user context
     - Redirect to dashboard

   - Update wallet option (if has wallet):
     - "Update Wallet Key" button
     - Confirmation dialog
     - Same form as initial setup

4. Create `frontend/components/student/WalletStatusCard.tsx`:
   - Display wallet connection status
   - Show public key (masked: first 8 chars ... last 6 chars)
   - Copy button

5. Add validation helper in `frontend/lib/validation.ts`:
   - validateWalletKey(key: string): boolean
   - Basic format validation

Output:
- Complete wallet setup flow
- Clear instructions for students
- Validation working
- Success/error handling
- Instructions to test wallet setup
```

### Deliverables
- [ ] `/student/profile` shows wallet setup instructions
- [ ] Can enter a test wallet key (at least 26 chars)
- [ ] Validation prevents invalid keys
- [ ] Successfully updates wallet in database
- [ ] Success message appears
- [ ] Dashboard wallet status changes to ✅
- [ ] Masked wallet key displays on profile

---

## Step 14: Student - Credentials List Page

### Context
Build the student credentials view showing pending and issued credentials.

### Prompt

```
Implement the student credentials list page with card layout and filtering by status.

Requirements:
1. Create `frontend/lib/api.ts` additions:
   - fetchStudentCredentials()
   - Returns CredentialListResponse

2. Create `frontend/components/student/CredentialCard.tsx`:
   - Card component displaying:
     - Subject badge (colored by subject)
     - Topic (prominent)
     - Assessment Score with visual indicator
     - Assessment Date
     - Status badge
     - "View Details" button
   - Different styling for pending vs issued
   - Responsive card design

3. Update `frontend/app/student/credentials/page.tsx`:
   - Fetch student's credentials on mount
   - Tab navigation:
     - All Credentials
     - Pending
     - Issued
   - Display credentials in card grid layout
   - Empty states:
     - "No credentials yet"
     - "No pending credentials"
     - "No issued credentials"
   - Loading state
   - Error handling

4. Create `frontend/components/student/CredentialGrid.tsx`:
   - Grid layout component for credential cards
   - Responsive (1 col mobile, 2 col tablet, 3 col desktop)

5. Add warning for pending credentials without wallet:
   - If status=pending and user has no wallet:
     - Show alert: "Set up your wallet to claim this credential"
     - Link to profile page

Output:
- Working credentials list page
- Card layout responsive
- Tab filtering working
- Empty and loading states
- Wallet warning displayed
- Instructions to view credentials
```

### Deliverables
- [ ] `/student/credentials` displays credential cards
- [ ] Credential created in Step 10 appears in "Pending" tab
- [ ] Card shows subject, topic, score, date, status
- [ ] Warning appears: "Set up your wallet to claim"
- [ ] Empty state shows for "Issued" tab
- [ ] Grid is responsive on different screen sizes
- [ ] Loading spinner shows during fetch

---

## Step 15: Student - Credential Detail Page

### Context
Build the student credential detail view with claim functionality (placeholder for now).

### Prompt

```
Implement the student credential detail page with claim button and credential information.

Requirements:
1. Create `frontend/lib/api.ts` additions:
   - fetchStudentCredentialDetail(credentialId: string)
   - Returns CredentialDetailResponse
   - issueCredential(credentialId: string) - will implement blockchain logic later

2. Create `frontend/app/student/credentials/[id]/page.tsx`:
   - Fetch credential detail by ID
   - Verify credential belongs to current user (API handles this)
   - Display sections:

     **Credential Information**:
     - Subject and Topic (prominent)
     - Assessment Score with visual
     - Assessment Date
     - Status badge

     **Claim Credential** (if status=pending):
     - Check wallet setup
     - If no wallet: "Set up your wallet first" with link
     - If has wallet: "Issue Credential to My Wallet" button
     - On click (for now): show "Coming soon" message

     **Blockchain Details** (if status=issued):
     - Credential Hash
     - Transaction Hash with Etherscan link
     - Issued Date
     - QR Code placeholder

     **Actions** (if issued):
     - "Download JSON" button (placeholder)
     - "Verify with Blockcerts" button (placeholder)
     - "Import Instructions" (expandable)

   - Loading and error states
   - Back button

3. Create `frontend/components/student/ClaimCredentialSection.tsx`:
   - Section for claiming pending credentials
   - Wallet check
   - Claim button with confirmation dialog

4. Create `frontend/components/student/IssuedCredentialSection.tsx`:
   - Section for issued credentials
   - Blockchain info display
   - Action buttons

5. Create `frontend/components/student/ImportInstructions.tsx`:
   - Expandable instructions for importing to Blockcerts wallet

Output:
- Complete credential detail page
- Claim section for pending credentials
- Issued section for issued credentials (will have data after blockchain integration)
- All buttons present (some placeholder functionality)
- Instructions to navigate to detail page
```

### Deliverables
- [ ] `/student/credentials/[id]` displays credential details
- [ ] Pending credential shows "Set up wallet" message (if no wallet)
- [ ] After wallet setup, shows "Issue Credential" button
- [ ] Clicking issue button shows "Coming soon" message
- [ ] Issued section hidden for pending credentials
- [ ] Back button works
- [ ] 403 error if trying to view another student's credential

---

## Step 16: Backend - Credential Issuance Endpoint

### Context
Create the API endpoint that will trigger blockchain credential issuance (placeholder logic for now).

### Prompt

```
Implement the backend endpoint for students to issue their pending credentials to the blockchain.

Requirements:
1. Update `backend/app/routers/student.py`:

   **POST `/api/student/credentials/{credential_id}/issue`**:
   - Require student authentication
   - Validate:
     - Credential exists and belongs to current student
     - Credential status is 'pending'
     - Student has wallet_public_key set
     - Assessment score >= passing_threshold
   - For now (placeholder):
     - Update credential status to 'processing'
     - Return success response
   - Return validation errors for failed checks

2. Update `backend/app/schemas.py`:
   - IssueCredentialResponse: success (bool), credential_id (UUID), status (string), message (string)

3. Add validation errors:
   - 400: "Wallet not set up"
   - 400: "Credential already issued"
   - 400: "Score below passing threshold"
   - 403: "Credential does not belong to you"
   - 404: "Credential not found"

4. Create `backend/app/services/__init__.py`:
   - Prepare services directory for blockchain logic

5. Add endpoint for checking credential status:
   **GET `/api/student/credentials/{credential_id}/status`**:
   - Return current status for polling
   - Returns: { status: string, tx_hash: string | null }

Output:
- Issuance endpoint with validation
- Status endpoint for polling
- Proper error handling
- Instructions to test validation errors
```

### Deliverables
- [ ] POST `/api/student/credentials/{id}/issue` endpoint works
- [ ] Returns 400 if no wallet set up
- [ ] Returns 400 if already issued
- [ ] Returns 400 if score below threshold
- [ ] Successfully updates status to 'processing' for valid request
- [ ] GET `/api/student/credentials/{id}/status` returns status
- [ ] Admin cannot issue student's credentials

---

## Step 17: Frontend - Credential Issuance Flow

### Context
Connect the frontend claim button to the backend issuance endpoint with status polling.

### Prompt

```
Implement the credential issuance flow on the frontend with loading states and success handling.

Requirements:
1. Update `frontend/lib/api.ts`:
   - issueCredential(credentialId: string) - call POST endpoint
   - checkCredentialStatus(credentialId: string) - call GET status endpoint

2. Update `frontend/app/student/credentials/[id]/page.tsx`:
   - Wire up "Issue Credential" button:
     - Show confirmation dialog
     - Call issueCredential on confirm
     - Show loading spinner during request
     - On success:
       - Show success message
       - Poll status endpoint every 2 seconds
       - Update UI when status changes
     - Handle errors with user-friendly messages

3. Create `frontend/components/ConfirmationDialog.tsx`:
   - Reusable confirmation dialog
   - Props: title, message, onConfirm, onCancel

4. Update ClaimCredentialSection:
   - Loading state: "Processing your credential..."
   - Success state: "Credential issued successfully!"
   - Error state: display error message
   - Disable button while processing

5. Add polling logic:
   - Poll status every 2 seconds max 30 attempts (1 minute)
   - Stop polling when status becomes 'issued' or error
   - Show progress indicator
   - For now, status will stay 'processing' (will change after blockchain integration)

6. Add success flow (for when status becomes 'issued'):
   - Confetti animation (optional)
   - Show transaction hash (when available)
   - Refresh credential data
   - Show action buttons (Download, Verify)

Output:
- Complete issuance flow
- Confirmation dialog working
- Loading and success states
- Error handling
- Status polling (even though status won't change yet)
- Instructions to test issuance attempt
```

### Deliverables
- [ ] Click "Issue Credential" shows confirmation dialog
- [ ] Confirm triggers API call
- [ ] Loading spinner shows during processing
- [ ] Success message appears
- [ ] Status polling starts and continues
- [ ] Error handling works (test by removing wallet key)
- [ ] UI prevents multiple simultaneous issuance attempts

---

## Step 18: Blockcerts Environment Setup

### Context
Set up the Blockcerts tools (cert-tools and cert-issuer) and Ethereum Sepolia connection.

### Prompt

```
Set up the Blockcerts infrastructure for issuing blockchain credentials to Ethereum Sepolia.

Requirements:
1. Install Blockcerts tools in backend:
   - Add to requirements: cert-tools, cert-issuer
   - Install Ethereum libraries: web3.py, eth-account

2. Create `backend/app/config/blockcerts_config.py`:
   - Configuration for Blockcerts issuer
   - Ethereum Sepolia RPC URL (Infura or Alchemy)
   - Issuer address and private key (from env)
   - Chain configuration
   - Issuer profile information

3. Update `backend/.env.example`:
   - ETHEREUM_NETWORK=sepolia
   - INFURA_API_KEY=your-infura-key
   - ISSUER_PRIVATE_KEY=your-ethereum-private-key
   - ISSUER_ADDRESS=your-ethereum-address
   - ISSUER_NAME=Keep Reading
   - ISSUER_URL=https://keepreading.org
   - ISSUER_EMAIL=credentials@keepreading.org

4. Create `backend/app/services/ethereum.py`:
   - Function to connect to Ethereum Sepolia
   - Function to check balance
   - Function to estimate gas
   - Test connection on startup

5. Create issuer profile JSON:
   - `backend/app/static/issuer-profile.json`
   - Follow Blockcerts issuer profile spec
   - Include issuer name, URL, email, public key

6. Add startup checks in `backend/main.py`:
   - Verify Ethereum connection
   - Check issuer wallet balance (warn if low)
   - Verify Blockcerts tools installed

7. Create setup documentation:
   - `docs/blockcerts-setup.md`:
     - How to get Sepolia testnet ETH
     - How to create Ethereum wallet for issuer
     - How to get Infura/Alchemy API key
     - Environment variable setup

Output:
- Blockcerts tools installed
- Ethereum connection working
- Configuration files created
- Startup checks passing
- Documentation for setup
- Instructions to verify Ethereum connection
```

### Deliverables
- [ ] Blockcerts packages installed (cert-tools, cert-issuer)
- [ ] Can connect to Ethereum Sepolia via Infura/Alchemy
- [ ] Issuer wallet address funded with testnet ETH (>0.1 ETH)
- [ ] `issuer-profile.json` created with valid structure
- [ ] Startup checks pass and display wallet balance
- [ ] Configuration loaded from environment variables
- [ ] Setup documentation complete

---

## Step 19: Blockcerts Certificate Generation

### Context
Implement the cert-tools integration to generate unsigned Blockcerts certificates.

### Prompt

```
Implement certificate generation using cert-tools to create unsigned Blockcerts certificates.

Requirements:
1. Create `backend/app/services/cert_generator.py`:
   - Function `generate_unsigned_certificate(credential: Credential, student: User) -> dict`:
     - Build Blockcerts JSON structure following spec
     - Include context, id, type
     - Build issuer object from config
     - Build credentialSubject with student info and achievement
     - Include metadata (subject, topic, score, date)
     - Return complete unsigned certificate JSON

2. Create `backend/app/services/credential_service.py`:
   - Function `create_credential_json(credential_id: UUID) -> dict`:
     - Load credential and student from database
     - Call generate_unsigned_certificate
     - Return JSON structure

3. Certificate structure requirements:
   - Follow W3C Verifiable Credentials format
   - Include all fields from spec section 6.1
   - Use credential_identifier as certificate ID
   - Set student wallet_public_key as recipient ID
   - Include achievement with subject/topic
   - Add assessment score in resultDescription

4. Create `backend/app/utils/certificate_utils.py`:
   - Function `format_issuer_did() -> str`
   - Function `format_recipient_did(wallet_key: str) -> str`
   - Function `generate_credential_hash(cert_json: dict) -> str` (SHA-256)

5. Create test script `backend/test_cert_generation.py`:
   - Load a pending credential from database
   - Generate unsigned certificate
   - Print JSON to console
   - Validate JSON structure

6. Add certificate preview to admin detail page:
   - New endpoint GET `/api/admin/credentials/{id}/preview`
   - Generate and return unsigned certificate JSON
   - For testing before blockchain issuance

Output:
- Certificate generation service working
- Unsigned certificates have correct structure
- Preview endpoint available
- Test script confirms valid JSON
- Instructions to test certificate generation
```

### Deliverables
- [ ] `cert_generator.py` and `credential_service.py` created
- [ ] Can generate unsigned certificate for test credential
- [ ] Certificate JSON follows Blockcerts v3 format
- [ ] Contains all required fields (context, id, type, issuer, credentialSubject)
- [ ] Student wallet key appears as recipient DID
- [ ] Test script outputs valid JSON
- [ ] Preview endpoint returns certificate JSON
- [ ] Certificate hash generation works

---

## Step 20: Blockcerts Blockchain Issuance

### Context
Implement cert-issuer integration to sign certificates and anchor them to Ethereum Sepolia.

### Prompt

```
Implement blockchain issuance using cert-issuer to anchor certificates to Ethereum Sepolia.

Requirements:
1. Create `backend/app/services/cert_issuer_service.py`:
   - Function `issue_credential_to_blockchain(credential_id: UUID) -> dict`:
     - Generate unsigned certificate
     - Create Merkle tree (using cert-issuer)
     - Sign certificate with issuer private key
     - Anchor Merkle root to Ethereum Sepolia
     - Generate Merkle proof for certificate
     - Return: { tx_hash, credential_hash, signed_certificate_json }

2. Implement signing process:
   - Use cert-issuer library
   - Create batch (even for single certificate)
   - Build Merkle tree
   - Create Ethereum transaction
   - Broadcast to Sepolia network
   - Wait for confirmation (1 block)

3. Update credential record after issuance:
   - Set blockchain_tx_hash
   - Set credential_hash
   - Set credential_json (signed certificate with proof)
   - Set status to 'issued'
   - Set issued_at timestamp

4. Update `backend/app/routers/student.py`:
   - In POST `/api/student/credentials/{id}/issue`:
     - Remove placeholder logic
     - Call issue_credential_to_blockchain
     - Handle blockchain errors gracefully
     - Update credential in database
     - Return success with tx_hash

5. Error handling:
   - Insufficient gas
   - Network errors
   - Transaction failures
   - Update status to 'failed' on error
   - Store error message in metadata

6. Create `backend/app/services/blockchain_monitor.py`:
   - Function to check transaction confirmation
   - Function to verify credential on blockchain
   - Link to Etherscan

7. Add logging:
   - Log each issuance attempt
   - Log transaction hashes
   - Log errors

Output:
- Complete blockchain issuance service
- Certificates successfully anchored to Sepolia
- Transaction hashes stored
- Error handling working
- Logging in place
- Instructions to issue first blockchain credential
```

### Deliverables
- [ ] `cert_issuer_service.py` created and working
- [ ] Can issue credential to blockchain successfully
- [ ] Transaction hash returned and stored in database
- [ ] Credential status updates to 'issued'
- [ ] Signed certificate JSON includes Merkle proof
- [ ] Can view transaction on Sepolia Etherscan
- [ ] Error handling works (test with insufficient gas)
- [ ] Logs show issuance process steps

---

## Step 21: Student - View Issued Credential

### Context
Update the student credential detail page to display blockchain information for issued credentials.

### Prompt

```
Update the student credential detail page to show blockchain information and enable downloads.

Requirements:
1. Update `frontend/app/student/credentials/[id]/page.tsx`:
   - After successful issuance, refresh credential data
   - Display IssuedCredentialSection when status='issued'
   - Hide ClaimCredentialSection

2. Update `frontend/components/student/IssuedCredentialSection.tsx`:
   - Display blockchain information:
     - Credential Hash (with copy button)
     - Transaction Hash (with copy button and Etherscan link)
     - Issued Date (formatted)
     - QR Code of credential JSON

   - Action buttons:
     - "Download JSON" - download credential_json as file
     - "Verify on Blockcerts" - open Universal Verifier with credential
     - "View on Etherscan" - open transaction

3. Create QR code functionality:
   - Install qrcode.react package
   - Generate QR code from credential JSON
   - Display in modal/expandable section

4. Create download functionality in `frontend/lib/utils.ts`:
   - Function `downloadCredentialJSON(credential, filename)`
   - Triggers file download
   - Filename format: `KR-credential-{identifier}.json`

5. Create `frontend/components/student/BlockchainInfo.tsx`:
   - Display hash with copy button
   - External link icon for Etherscan
   - Sepolia network indicator

6. Add verification button:
   - Opens https://www.blockcerts.org/verify in new tab
   - Pre-loads credential JSON (if possible via URL param)
   - Otherwise, shows instructions to paste JSON

Output:
- Complete blockchain information display
- Download working
- QR code generated
- Verification link working
- Copy buttons functional
- Instructions to view issued credential
```

### Deliverables
- [ ] After credential issued, blockchain section appears
- [ ] Credential hash displayed and copyable
- [ ] Transaction hash links to correct Sepolia Etherscan page
- [ ] QR code displays credential data
- [ ] Download JSON button downloads valid file
- [ ] Downloaded file can be imported to Blockcerts wallet
- [ ] "Verify on Blockcerts" opens Universal Verifier
- [ ] All copy buttons work

---

## Step 22: Download Credential Endpoint

### Context
Create backend endpoint for downloading credential JSON files.

### Prompt

```
Implement the backend endpoint for downloading issued credential JSON files.

Requirements:
1. Update `backend/app/routers/student.py`:

   **GET `/api/student/credentials/{credential_id}/download`**:
   - Require student authentication
   - Validate credential belongs to student
   - Validate credential status is 'issued'
   - Return credential_json as downloadable JSON file
   - Set proper headers:
     - Content-Type: application/json
     - Content-Disposition: attachment; filename="KR-credential-{identifier}.json"

   - Return 400 if credential not yet issued
   - Return 403 if not student's credential
   - Return 404 if credential not found

2. Add same endpoint for admin:
   **GET `/api/admin/credentials/{credential_id}/download`**:
   - Require admin authentication
   - Return credential JSON for any issued credential

3. Validate JSON before returning:
   - Ensure credential_json is not null
   - Ensure JSON is valid Blockcerts format
   - Return 500 if JSON is malformed

4. Update `frontend/lib/api.ts`:
   - downloadCredential(credentialId: string)
   - Handle file download response
   - Trigger browser download

5. Wire up download button:
   - Call API endpoint
   - Handle errors
   - Show loading state
   - Success feedback

Output:
- Download endpoint working
- Proper file download headers
- Frontend download working
- Error handling
- Instructions to test download
```

### Deliverables
- [ ] GET `/api/student/credentials/{id}/download` returns JSON file
- [ ] File downloads with correct filename format
- [ ] Downloaded file contains valid Blockcerts JSON
- [ ] Returns 400 for pending credentials
- [ ] Admin can download any credential
- [ ] Student can only download own credentials
- [ ] Frontend download button triggers file download

---

## Step 23: Admin - View Blockchain Status

### Context
Update admin credential detail page to show blockchain information.

### Prompt

```
Enhance the admin credential detail page to display blockchain issuance information.

Requirements:
1. Update `frontend/app/admin/credentials/[id]/page.tsx`:
   - Show blockchain section for issued credentials
   - Display:
     - Transaction Hash with Etherscan link
     - Credential Hash
     - Issued At timestamp
     - Block number (if available)
     - Confirmation status

   - For pending credentials:
     - Show "Not yet issued" message
     - No blockchain info

2. Create `frontend/components/admin/BlockchainStatusCard.tsx`:
   - Card displaying blockchain status
   - Color-coded status (pending=yellow, issued=green, failed=red)
   - Transaction details for issued credentials

3. Add transaction verification:
   - Link to Etherscan transaction page
   - Display gas used (if available)
   - Display block timestamp

4. Add download button for admins:
   - Same as student view
   - Download credential JSON

5. Add timeline view:
   - Create `frontend/components/admin/CredentialTimeline.tsx`
   - Show credential lifecycle:
     - Created (date)
     - Student claimed (date) - when status changed to processing
     - Issued to blockchain (date)
   - Visual timeline component

Output:
- Admin credential detail shows blockchain info
- Timeline displays credential lifecycle
- Download works for admins
- Etherscan links work
- Instructions to view issued credential as admin
```

### Deliverables
- [ ] Admin credential detail shows blockchain section for issued credentials
- [ ] Transaction hash links to Etherscan
- [ ] Credential hash displayed
- [ ] Timeline shows creation and issuance dates
- [ ] Download button works
- [ ] "Not yet issued" shown for pending credentials
- [ ] Failed status shown if issuance failed

---

## Step 24: Error Handling & Loading States

### Context
Improve error handling, loading states, and user feedback throughout the application.

### Prompt

```
Enhance error handling and loading states across the entire application.

Requirements:
1. Create `frontend/components/ErrorBoundary.tsx`:
   - React error boundary component
   - Catches JavaScript errors
   - Shows user-friendly error page
   - Logs errors to console
   - "Try again" button

2. Create `frontend/components/Toast.tsx`:
   - Toast notification system
   - Success, error, warning, info types
   - Auto-dismiss after 5 seconds
   - Stack multiple toasts

3. Create toast context:
   - `frontend/lib/toast-context.tsx`
   - useToast() hook
   - showSuccess, showError, showWarning, showInfo methods

4. Update all API calls:
   - Show loading spinner during requests
   - Show success toast on success
   - Show error toast on error
   - Disable buttons during loading
   - Clear error states appropriately

5. Improve form validation:
   - Real-time validation
   - Field-level error messages
   - Form-level error summary
   - Prevent submission while invalid

6. Add retry logic:
   - Retry button on failed API calls
   - Exponential backoff for retries
   - Max retry attempts (3)

7. Add network error handling:
   - Detect offline status
   - Show "You are offline" message
   - Retry when back online

8. Update loading states:
   - Skeleton loaders for data tables
   - Spinner for buttons
   - Progress indicators for long operations

Output:
- Error boundary catching errors
- Toast notifications working
- Loading states on all async operations
- Retry functionality
- Network error detection
- Instructions to test error scenarios
```

### Deliverables
- [ ] Error boundary catches and displays errors
- [ ] Toast notifications appear for success/error
- [ ] All forms show loading states during submission
- [ ] API errors show user-friendly messages
- [ ] Retry buttons work on failed requests
- [ ] Offline detection shows message
- [ ] Skeleton loaders on list pages
- [ ] Button spinners during async operations

---

## Step 25: Verification Flow

### Context
Add credential verification functionality using Blockcerts Universal Verifier.

### Prompt

```
Implement credential verification flow and links to Blockcerts Universal Verifier.

Requirements:
1. Create verification endpoint:
   **GET `/api/verify/credential/{credential_identifier}`**:
   - Public endpoint (no auth required)
   - Query credential by identifier
   - Return credential_json if status='issued'
   - Return 404 if not found or not issued
   - CORS enabled for this endpoint

2. Create public verification page:
   - `frontend/app/verify/[identifier]/page.tsx`
   - Public page (no auth)
   - Display credential information
   - Embedded Blockcerts verification
   - Link to Universal Verifier

3. Add verification button improvements:
   - Option 1: Link to Universal Verifier with JSON
   - Option 2: Embedded verification in app
   - Instructions for manual verification

4. Create `frontend/components/VerificationInstructions.tsx`:
   - Step-by-step verification guide
   - How to use Universal Verifier
   - How to import to wallet
   - How to share credential

5. Add verification badge:
   - QR code on credential links to public verification page
   - Public URL format: `https://app.com/verify/{identifier}`

6. Create verification helper:
   - `backend/app/services/verification.py`
   - Verify certificate structure
   - Check blockchain transaction
   - Validate Merkle proof
   - Return verification status

7. Add public API documentation:
   - Document verification endpoint
   - Example requests/responses
   - Use cases for employers/institutions

Output:
- Public verification endpoint working
- Verification page accessible without auth
- Instructions clear
- QR codes link to verification
- Documentation complete
- Instructions to verify a credential
```

### Deliverables
- [ ] GET `/api/verify/credential/{identifier}` returns credential JSON
- [ ] Public verification page displays credential info
- [ ] No authentication required for verification
- [ ] QR code on credential links to verification page
- [ ] Verification instructions displayed
- [ ] Can verify credential on Blockcerts Universal Verifier
- [ ] Merkle proof validates on blockchain

---

## Step 26: Filtering & Search Improvements

### Context
Enhance filtering, search, and sorting capabilities across admin and student pages.

### Prompt

```
Improve search, filtering, and sorting functionality throughout the application.

Requirements:
1. Update admin credentials list:
   - Add sorting by all columns (click headers)
   - Add advanced filters:
     - Date range for assessment dates
     - Date range for issued dates
     - Multiple status selection
     - Score range filter
   - Save filter preferences in localStorage
   - "Clear all filters" button
   - Show active filter count

2. Update student credentials list:
   - Add sorting options:
     - Date (newest/oldest)
     - Score (highest/lowest)
     - Subject (A-Z)
   - Add search by subject/topic
   - Filter by date range

3. Update admin students list:
   - Sort by name, email, join date
   - Filter by wallet status (has wallet / no wallet)
   - Export student list (CSV)

4. Create `frontend/components/FilterPanel.tsx`:
   - Reusable filter panel component
   - Expandable/collapsible
   - Apply/Reset buttons
   - Props: filters, onApply, onReset

5. Create `frontend/components/SortableTable.tsx`:
   - Reusable table with sortable columns
   - Sort indicators (up/down arrows)
   - Props: columns, data, onSort

6. Add debouncing to search inputs:
   - Wait 300ms after typing stops
   - Reduces API calls

7. Add URL query parameters:
   - Store filters in URL
   - Allow direct links to filtered views
   - Browser back/forward works with filters

Output:
- Enhanced filtering on all list pages
- Sorting working
- Search optimized with debouncing
- Filter state persisted
- URL parameters for sharing filtered views
- Instructions to test filtering
```

### Deliverables
- [ ] Can sort admin credentials by any column
- [ ] Advanced filters apply correctly
- [ ] Filter preferences saved in localStorage
- [ ] Student list sortable by multiple fields
- [ ] Search debouncing reduces API calls
- [ ] URL contains filter parameters
- [ ] Filters persist on page refresh
- [ ] "Clear all" resets filters

---

## Step 27: Batch Operations & Bulk Actions

### Context
Add batch credential creation and bulk operations for admins.

### Prompt

```
Implement batch operations for admins to manage multiple credentials efficiently.

Requirements:
1. Create bulk credential creation:
   **POST `/api/admin/credentials/batch`**:
   - Accept array of credential data
   - Validate all before creating any
   - Create all in database transaction
   - Return list of created credentials
   - Return errors for any invalid entries

2. Create CSV import page:
   - `frontend/app/admin/credentials/import/page.tsx`
   - Upload CSV file
   - Map CSV columns to credential fields
   - Preview before import
   - Show validation errors
   - Import on confirm

3. Create CSV template:
   - Downloadable template file
   - Example data included
   - Column headers match required fields

4. Add bulk status update:
   - Select multiple credentials (checkboxes)
   - Bulk actions dropdown
   - Actions: Export selected, Delete selected (with confirmation)

5. Create export functionality:
   **GET `/api/admin/credentials/export`**:
   - Accept filter parameters
   - Generate CSV of credentials
   - Return downloadable file

6. Add progress indicators:
   - Progress bar during bulk import
   - Success/error count
   - Detailed error list

7. Create `frontend/components/admin/CSVImporter.tsx`:
   - File upload component
   - CSV parsing (use papaparse library)
   - Validation before import
   - Error display

Output:
- Batch credential creation working
- CSV import functional
- Export to CSV working
- Bulk selection and actions
- Progress indicators
- Instructions to import credentials via CSV
```

### Deliverables
- [ ] Can create multiple credentials via API
- [ ] CSV import page accessible
- [ ] Can upload CSV and see preview
- [ ] Validation errors displayed before import
- [ ] Successful import creates all credentials
- [ ] Export CSV downloads credential list
- [ ] Bulk select works on credentials list
- [ ] Template CSV downloadable

---

## Step 28: Dashboard Statistics & Analytics

### Context
Implement real dashboard statistics with actual data from the database.

### Prompt

```
Build real dashboard statistics and analytics for both admin and student dashboards.

Requirements:
1. Create analytics endpoints:
   **GET `/api/admin/analytics`**:
   - Return:
     - total_credentials (all time)
     - pending_credentials
     - issued_credentials
     - failed_credentials
     - total_students
     - students_with_wallets
     - recent_issuances (last 10)
     - credentials_by_subject (grouped count)
     - credentials_by_month (last 12 months)

   **GET `/api/student/analytics`**:
   - Return:
     - total_credentials_earned
     - pending_credentials
     - average_score
     - highest_score
     - recent_credentials (last 5)
     - credentials_by_subject

2. Update admin dashboard:
   - Fetch real analytics on mount
   - Display in statistics cards
   - Add charts:
     - Credentials by month (line chart)
     - Credentials by subject (bar chart)
     - Credentials by status (pie chart)
   - Recent activity feed
   - Quick stats at a glance

3. Update student dashboard:
   - Fetch student analytics
   - Display statistics cards
   - Achievement badges (based on counts/scores)
   - Recent credentials list (real data)
   - Progress indicators

4. Create chart components:
   - Install chart library (recharts or chart.js)
   - `frontend/components/charts/LineChart.tsx`
   - `frontend/components/charts/BarChart.tsx`
   - `frontend/components/charts/PieChart.tsx`

5. Create activity feed:
   - `frontend/components/admin/ActivityFeed.tsx`
   - Shows recent credentials created/issued
   - Timestamp with relative time
   - Links to credential details

6. Add refresh button:
   - Manual refresh of analytics
   - Auto-refresh every 5 minutes
   - Loading state during refresh

Output:
- Real analytics data displayed
- Charts showing credential trends
- Activity feed working
- Student dashboard shows real progress
- Auto-refresh functional
- Instructions to view dashboards with data
```

### Deliverables
- [ ] Admin analytics endpoint returns real data
- [ ] Admin dashboard shows accurate statistics
- [ ] Charts display credential trends
- [ ] Activity feed shows recent actions
- [ ] Student analytics endpoint works
- [ ] Student dashboard shows real earned credentials
- [ ] Average score calculated correctly
- [ ] Auto-refresh updates data

---

## Step 29: Security Enhancements

### Context
Implement security best practices including rate limiting, input sanitization, and security headers.

### Prompt

```
Add security enhancements to protect the application from common vulnerabilities.

Requirements:
1. Add rate limiting:
   - Install slowapi for FastAPI
   - Rate limit authentication endpoints:
     - Login: 5 requests per minute per IP
     - All API: 100 requests per minute per user
   - Return 429 Too Many Requests
   - Rate limit by IP and user token

2. Add input sanitization:
   - Sanitize all text inputs
   - Prevent SQL injection (verify parameterized queries)
   - Prevent XSS in frontend
   - Validate all user inputs server-side

3. Add security headers:
   - Content-Security-Policy
   - X-Frame-Options
   - X-Content-Type-Options
   - Strict-Transport-Security
   - Use helmet middleware in Next.js

4. Improve password security:
   - Enforce password requirements:
     - Minimum 8 characters
     - At least one uppercase, lowercase, number
   - Password strength indicator on frontend
   - Consider adding password reset (optional)

5. Add CSRF protection:
   - CSRF tokens for state-changing operations
   - Verify tokens on backend

6. Add request validation:
   - Validate all UUIDs
   - Validate email formats
   - Validate date formats
   - Return 422 for invalid data

7. Add audit logging:
   - Log all credential creations
   - Log all credential issuances
   - Log authentication attempts
   - Store in database or separate log file

8. Create `backend/app/middleware/security.py`:
   - Security middleware
   - Rate limiting
   - Request validation
   - Logging

Output:
- Rate limiting active
- Security headers set
- Input validation comprehensive
- Audit logging working
- Password requirements enforced
- Instructions to test rate limiting
```

### Deliverables
- [ ] Login rate limiting prevents brute force (5 attempts/min)
- [ ] API rate limiting returns 429 after limit
- [ ] All inputs validated and sanitized
- [ ] SQL injection prevented (verified with test)
- [ ] XSS prevented (verified with test)
- [ ] Security headers present in responses
- [ ] Password requirements enforced
- [ ] Audit log created for credential operations

---

## Step 30: Responsive Design & Mobile Optimization

### Context
Ensure the application is fully responsive and optimized for mobile devices.

### Prompt

```
Optimize the application for mobile devices and ensure responsive design across all pages.

Requirements:
1. Update all layouts for mobile:
   - Admin sidebar becomes hamburger menu on mobile
   - Tables become stacked cards on mobile
   - Forms adjust layout for smaller screens
   - Navigation optimized for touch

2. Create mobile-specific components:
   - `frontend/components/MobileNav.tsx`
   - Hamburger menu
   - Slide-out drawer
   - Touch-optimized buttons

3. Update tables for mobile:
   - Switch to card view on screens < 768px
   - Important info visible without scrolling
   - Horizontal scroll for wide tables
   - Sticky headers

4. Optimize forms for mobile:
   - Larger input fields
   - Touch-friendly date pickers
   - Proper input types (tel, email, number)
   - Native mobile controls where appropriate

5. Test responsive breakpoints:
   - Mobile: < 640px
   - Tablet: 640px - 1024px
   - Desktop: > 1024px
   - Adjust Tailwind config if needed

6. Improve touch targets:
   - Minimum 44x44px for buttons
   - Adequate spacing between clickable elements
   - Larger icons on mobile

7. Add mobile-specific features:
   - Pull-to-refresh on lists
   - Swipe gestures for navigation (optional)
   - Bottom navigation for students (optional)

8. Test on real devices:
   - iOS Safari
   - Android Chrome
   - Tablet devices

Output:
- All pages responsive
- Mobile navigation working
- Tables readable on mobile
- Forms usable on small screens
- Touch targets appropriately sized
- Instructions to test on mobile devices
```

### Deliverables
- [ ] All pages display correctly on mobile (< 640px)
- [ ] Hamburger menu works on mobile
- [ ] Tables switch to card view on small screens
- [ ] Forms are usable on mobile devices
- [ ] Touch targets meet minimum size (44x44px)
- [ ] Can complete full workflow on mobile
- [ ] No horizontal scroll except where intended
- [ ] Tested on real mobile devices

---

## Step 31: Testing & Quality Assurance

### Context
Add comprehensive testing including unit tests, integration tests, and E2E tests.

### Prompt

```
Implement comprehensive testing suite for backend and frontend.

Requirements:
1. Backend unit tests:
   - Use pytest
   - Test all models
   - Test authentication functions
   - Test credential generation
   - Test blockchain service (mock blockchain calls)
   - Test all utility functions
   - Target: >80% coverage

2. Backend integration tests:
   - Test all API endpoints
   - Test database operations
   - Test authentication flow
   - Use test database (separate from dev)
   - Fixtures for test data

3. Frontend unit tests:
   - Use Jest and React Testing Library
   - Test components in isolation
   - Test hooks
   - Test utility functions
   - Test API client (mock API calls)

4. Frontend integration tests:
   - Test user flows
   - Test form submissions
   - Test navigation
   - Mock API responses

5. E2E tests:
   - Use Playwright or Cypress
   - Test critical paths:
     - Admin login and create credential
     - Student login, setup wallet, claim credential
     - Verification flow
   - Run against test environment

6. Create test data seeds:
   - Script to populate test database
   - Multiple students
   - Multiple credentials in different states
   - Predictable test data

7. Set up CI/CD testing:
   - GitHub Actions or similar
   - Run tests on every commit
   - Fail build on test failures

8. Create testing documentation:
   - `docs/testing.md`
   - How to run tests
   - How to write new tests
   - Testing best practices

Output:
- Comprehensive test suite
- High code coverage
- E2E tests for critical paths
- CI/CD integration
- Testing documentation
- Instructions to run all tests
```

### Deliverables
- [ ] Backend unit tests pass (>80% coverage)
- [ ] Backend integration tests cover all endpoints
- [ ] Frontend unit tests for key components pass
- [ ] E2E tests for admin and student flows pass
- [ ] Test database setup working
- [ ] CI/CD runs tests automatically
- [ ] All tests can be run with single command
- [ ] Testing documentation complete

---

## Step 32: Documentation & User Guides

### Context
Create comprehensive documentation for users, developers, and administrators.

### Prompt

```
Create complete documentation for the application covering all user types and technical aspects.

Requirements:
1. User documentation:
   - `docs/admin-guide.md`:
     - How to login
     - How to create credentials
     - How to manage students
     - How to view blockchain status
     - How to export data
     - Troubleshooting common issues

   - `docs/student-guide.md`:
     - How to login
     - How to set up Blockcerts wallet
     - How to claim credentials
     - How to verify credentials
     - How to import to wallet
     - How to share credentials
     - FAQ

2. Technical documentation:
   - `docs/architecture.md`:
     - System architecture diagram
     - Technology stack details
     - Data flow diagrams
     - Security architecture

   - `docs/api-documentation.md`:
     - All endpoints documented
     - Request/response examples
     - Authentication details
     - Error codes and meanings

   - `docs/deployment.md`:
     - Deployment requirements
     - Environment variables
     - Database setup
     - Ethereum wallet setup
     - Production configuration
     - Monitoring and logging

3. Developer documentation:
   - `docs/development-setup.md`:
     - Prerequisites
     - Local setup steps
     - Running development servers
     - Database initialization
     - Testing setup

   - `docs/contributing.md`:
     - Code style guidelines
     - Git workflow
     - Pull request process
     - Code review checklist

4. README.md update:
   - Project overview
   - Quick start guide
   - Links to all documentation
   - Screenshots
   - Technology stack
   - License

5. Inline code documentation:
   - Add docstrings to all Python functions
   - Add JSDoc comments to TypeScript functions
   - Comment complex logic

6. Create video tutorials (optional):
   - Screen recordings for key workflows
   - Admin creating credential
   - Student claiming credential

Output:
- Complete documentation suite
- All guides written clearly
- Screenshots and examples included
- Developer setup working
- Instructions to access documentation
```

### Deliverables
- [ ] Admin guide complete with screenshots
- [ ] Student guide complete with step-by-step instructions
- [ ] API documentation covers all endpoints
- [ ] Architecture documentation with diagrams
- [ ] Deployment guide tested and accurate
- [ ] Development setup guide works for new developers
- [ ] README.md updated and comprehensive
- [ ] Code has adequate inline documentation

---

## Step 33: Performance Optimization

### Context
Optimize application performance for faster load times and better user experience.

### Prompt

```
Optimize application performance on both frontend and backend.

Requirements:
1. Frontend optimizations:
   - Code splitting in Next.js
   - Lazy loading for components
   - Image optimization (next/image)
   - Minimize bundle size
   - Implement caching strategies
   - Prefetch critical resources
   - Optimize fonts loading

2. Backend optimizations:
   - Database query optimization
   - Add database indexes:
     - users.username
     - users.email
     - credentials.student_id
     - credentials.status
     - credentials.credential_identifier
   - Implement response caching for public endpoints
   - Optimize JSON serialization
   - Connection pooling for database

3. API improvements:
   - Pagination for all list endpoints
   - Limit response sizes
   - Compress responses (gzip)
   - Implement ETag caching

4. Caching strategy:
   - Redis or in-memory cache for:
     - Analytics data (TTL: 5 minutes)
     - Public verification data (TTL: 1 hour)
   - Cache invalidation on updates

5. Frontend state management:
   - Implement SWR or React Query
   - Cache API responses
   - Optimistic updates
   - Background revalidation

6. Monitoring:
   - Add performance metrics logging
   - Track API response times
   - Track database query times
   - Frontend performance monitoring (Web Vitals)

7. Load testing:
   - Use Locust or similar
   - Test concurrent users
   - Identify bottlenecks
   - Optimize based on results

8. Create performance budget:
   - Max page load time: 2 seconds
   - Max API response time: 500ms
   - Max bundle size: 300KB
   - Monitor and enforce

Output:
- Optimized application performance
- Database indexes added
- Caching implemented
- Performance monitoring active
- Load testing results
- Instructions to verify improvements
```

### Deliverables
- [ ] Page load times under 2 seconds
- [ ] API response times under 500ms
- [ ] Database queries optimized with indexes
- [ ] Response caching reduces load
- [ ] Frontend bundle size optimized
- [ ] SWR or React Query implemented
- [ ] Load testing shows acceptable performance
- [ ] Performance metrics tracked

---

## Step 34: Accessibility (a11y) Improvements

### Context
Ensure the application is accessible to users with disabilities, meeting WCAG 2.1 AA standards.

### Prompt

```
Implement accessibility improvements throughout the application to meet WCAG 2.1 AA standards.

Requirements:
1. Semantic HTML:
   - Use proper heading hierarchy (h1, h2, h3)
   - Use semantic elements (nav, main, article, aside)
   - Proper button vs link usage
   - Form labels associated with inputs

2. Keyboard navigation:
   - All interactive elements keyboard accessible
   - Visible focus indicators
   - Logical tab order
   - Skip to main content link
   - Escape key closes modals

3. Screen reader support:
   - ARIA labels where needed
   - ARIA live regions for dynamic content
   - Alt text for all images
   - Descriptive link text (not "click here")
   - Table headers properly associated

4. Color and contrast:
   - Minimum 4.5:1 contrast ratio for text
   - Don't rely solely on color for information
   - Test with color blindness simulators
   - High contrast mode support

5. Forms accessibility:
   - Clear labels
   - Error messages associated with fields
   - Required fields indicated
   - Helpful error messages
   - Validation feedback announced to screen readers

6. Interactive components:
   - Dropdowns keyboard accessible
   - Date pickers accessible
   - Modals trap focus
   - Tooltips accessible
   - Loading states announced

7. Testing:
   - Use axe DevTools
   - Test with screen reader (NVDA, JAWS, VoiceOver)
   - Keyboard-only navigation test
   - Run automated accessibility tests

8. Create accessibility statement:
   - Document accessibility features
   - Known issues
   - Contact for accessibility concerns

Output:
- WCAG 2.1 AA compliant
- Keyboard navigation complete
- Screen reader compatible
- Accessibility testing passed
- Accessibility statement published
- Instructions to test accessibility
```

### Deliverables
- [ ] All interactive elements keyboard accessible
- [ ] Focus indicators visible throughout
- [ ] Screen reader announces dynamic changes
- [ ] All forms have proper labels and error messages
- [ ] Color contrast meets WCAG AA standards
- [ ] Automated accessibility tests pass (axe)
- [ ] Manual screen reader test completed
- [ ] Accessibility statement published

---

## Step 35: Final Integration & Production Preparation

### Context
Final integration testing, production configuration, and deployment preparation.

### Prompt

```
Prepare the application for production deployment with final integration tests and configuration.

Requirements:
1. Production configuration:
   - Update `.env.example` with all required variables
   - Create production deployment checklist
   - Configure production database (PostgreSQL)
   - Set up production environment variables
   - Configure HTTPS/SSL
   - Set up domain and DNS

2. Final integration testing:
   - Complete end-to-end test of all workflows
   - Test with multiple concurrent users
   - Test all error scenarios
   - Test backup and restore
   - Test blockchain issuance on Sepolia

3. Security hardening:
   - Remove all debug code
   - Change all default passwords
   - Rotate all secrets and keys
   - Enable production security headers
   - Set up firewall rules
   - Configure CORS for production domain

4. Monitoring and logging:
   - Set up error tracking (Sentry or similar)
   - Set up application monitoring
   - Configure log aggregation
   - Set up alerts for critical errors
   - Dashboard for system health

5. Backup strategy:
   - Database backup automation
   - Private key backup (secure)
   - Regular backup testing
   - Disaster recovery plan

6. Performance verification:
   - Load test production environment
   - Verify CDN configuration
   - Test from different geographic locations
   - Optimize based on results

7. Documentation finalization:
   - Deployment runbook
   - Incident response procedures
   - Maintenance procedures
   - Rollback procedures

8. User acceptance testing:
   - Admin UAT checklist
   - Student UAT checklist
   - Collect feedback
   - Address critical issues

9. Launch checklist:
   - All tests passing
   - Documentation complete
   - Monitoring active
   - Backups configured
   - Security review passed
   - Performance targets met
   - Stakeholder approval

Output:
- Production-ready application
- All configurations set
- Monitoring active
- Documentation complete
- UAT passed
- Deployment checklist ready
- Instructions for production deployment
```

### Deliverables
- [ ] Production environment configured
- [ ] All environment variables set correctly
- [ ] End-to-end tests pass in production environment
- [ ] Monitoring and error tracking active
- [ ] Backups configured and tested
- [ ] Security review completed
- [ ] Load testing shows production-ready performance
- [ ] UAT completed with stakeholder approval
- [ ] Deployment runbook documented
- [ ] Ready for production launch

---

## Conclusion

This blueprint provides 35 incremental steps to build the Keep Reading Micro-Credentials Platform from ground up. Each step:

- Builds on previous steps (no orphaned code)
- Has clear deliverables for verification
- Includes both backend and frontend work where applicable
- Maintains working state throughout development
- Follows best practices and security standards

The prompts are designed for a code-generation LLM to implement each step independently, while ensuring the entire system integrates cohesively at each stage.

### Key Success Factors

1. **Test After Each Step**: Verify deliverables before moving forward
2. **Incremental Commits**: Commit after each completed step
3. **Documentation**: Keep docs updated as you build
4. **Security First**: Never skip security steps
5. **User Feedback**: Test with real users early (after Step 20)

### Estimated Timeline

- **Foundation (Steps 1-5)**: 3-4 days
- **Core Features (Steps 6-15)**: 7-10 days
- **Blockchain Integration (Steps 16-23)**: 7-10 days
- **Enhancements (Steps 24-30)**: 7-10 days
- **Polish & Production (Steps 31-35)**: 5-7 days

**Total: 4-6 weeks** for complete implementation

### Next Steps

1. Review this blueprint with stakeholders
2. Set up development environment
3. Begin with Step 1
4. Follow prompts sequentially
5. Test deliverables after each step
6. Adjust timeline based on actual progress

Good luck building the Keep Reading Micro-Credentials Platform! 🚀
