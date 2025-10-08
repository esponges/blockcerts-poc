# Keep Reading Micro-Credentials Platform - PoC Specification

## 1. Project Overview

### 1.1 Purpose
Develop a Proof of Concept (PoC) blockchain-based micro-credentials platform for Keep Reading, an educational organization serving high school and college students. The platform will issue verifiable, decentralized credentials using Blockcerts technology.

### 1.2 Credential Type
Micro-credentials for specific subject topics (e.g., "Math - Differential Equations", "Physics - Thermodynamics", etc.)

### 1.3 Credential Awarding Criteria
Students earn micro-credentials by:
- Completing courses in specific subject areas
- Taking in-person assessments
- Achieving a minimum score threshold on the assessment

## 2. Technical Architecture

### 2.1 Technology Stack

| Component | Technology |
|-----------|------------|
| Frontend | React (Next.js) |
| Backend | Python (FastAPI) |
| Database | SQLite |
| Blockchain | Ethereum Testnet (Sepolia) |
| Credentials | Blockcerts (cert-tools, cert-issuer) |

### 2.2 System Architecture

```
┌─────────────────┐
│   Next.js UI    │
│  (Admin/Student)│
└────────┬────────┘
         │
         │ REST API
         ▼
┌─────────────────┐
│  FastAPI Backend│
│                 │
├─────────────────┤
│  cert-tools     │
│  cert-issuer    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌─────────┐ ┌──────────────┐
│SQLite│ │Ethereum      │
│         │ │Sepolia       │
│         │ │Testnet       │
└─────────┘ └──────────────┘
```

## 3. User Roles & Authentication

### 3.1 Roles
1. **Admin** - Keep Reading staff members who manage credential issuance
2. **Student** - Recipients of micro-credentials

### 3.2 Authentication (PoC)
- Simple username/password authentication
- Pre-created accounts (no self-registration for PoC)
- Admin creates student accounts manually

### 3.3 Sample Accounts
```
Admin Accounts:
- username: admin1, password: [to be defined]
- username: admin2, password: [to be defined]

Student Accounts:
- username: student1, password: [to be defined]
- username: student2, password: [to be defined]
- username: student3, password: [to be defined]
```

## 4. Data Model

### 4.1 Database Schema

#### Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    full_name VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL, -- 'admin' or 'student'
    wallet_public_key VARCHAR(255), -- for students
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Credentials Table
```sql
CREATE TABLE credentials (
    id UUID PRIMARY KEY,
    student_id UUID REFERENCES users(id),
    credential_identifier VARCHAR(255) UNIQUE NOT NULL,
    subject VARCHAR(255) NOT NULL,
    topic VARCHAR(255) NOT NULL,
    assessment_score DECIMAL(5,2) NOT NULL,
    assessment_date DATE NOT NULL,
    passing_threshold DECIMAL(5,2) NOT NULL,
    status VARCHAR(20) NOT NULL, -- 'pending', 'issued', 'failed'
    blockchain_tx_hash VARCHAR(255),
    credential_hash VARCHAR(255),
    credential_json JSONB,
    issued_at TIMESTAMP,
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Credential Metadata Table
```sql
CREATE TABLE credential_metadata (
    id UUID PRIMARY KEY,
    credential_id UUID REFERENCES credentials(id),
    metadata_key VARCHAR(255) NOT NULL,
    metadata_value TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

## 5. User Workflows

### 5.1 Admin Workflow

#### Step 1: Login
1. Admin navigates to login page
2. Enters username and password
3. System authenticates and redirects to admin dashboard

#### Step 2: Enable Credential Creation
1. Admin clicks "Create New Credential" button
2. Admin fills out credential form:
   - Student (dropdown/search)
   - Course/Subject Name (text input)
   - Topic (text input)
   - Assessment Score (numeric input)
   - Assessment Date (date picker)
   - Passing Threshold (numeric input)
   - Additional Metadata (optional key-value pairs)
3. Admin submits form
4. System validates input
5. System creates credential record with status "pending"
6. Admin sees confirmation message

#### Step 3: View Credential Status
1. Admin can view all credentials in a dashboard table
2. Filter by student, status, subject, date range
3. View credential details and blockchain transaction status

### 5.2 Student Workflow

#### Step 1: Login
1. Student navigates to login page
2. Enters username and password
3. System authenticates and redirects to student dashboard

#### Step 2: Wallet Setup (One-time)
1. Student sees prompt/guide: "Set up your Blockcerts Wallet"
2. System displays step-by-step instructions:
   ```
   Setting Up Your Blockcerts Wallet

   1. Download the Blockcerts Wallet app:
      - iOS: [App Store Link]
      - Android: [Google Play Link]
      - Web: https://wallet.blockcerts.org

   2. Create a new wallet and securely save your recovery phrase

   3. Open your wallet and navigate to Settings

   4. Copy your Public Key/Address

   5. Return here and paste your public key below
   ```
3. Student enters wallet public key in input field
4. System validates format and saves to database
5. Student sees confirmation: "Wallet connected successfully"

#### Step 3: View Available Credentials
1. Student dashboard shows:
   - Credentials pending issuance (status: "pending", requires public key if not set)
   - Issued credentials (status: "issued")
2. Each credential displays:
   - Subject and Topic
   - Assessment Score
   - Assessment Date
   - Status badge

#### Step 4: Claim Credential
1. Student clicks on a pending credential (wallet key must be set)
2. Student reviews credential details
3. Student clicks "Issue Credential to My Wallet"
4. System triggers backend blockchain issuance process
5. Status updates to "Processing..."
6. Upon completion:
   - Status updates to "Issued"
   - Blockchain transaction hash displayed
   - Credential JSON available

#### Step 5: View and Verify Credential
After successful issuance, student sees:

**In-App View:**
- Credential details (subject, topic, score, date, credential ID)
- Credential hash
- Blockchain transaction hash with link to block explorer
- QR code representation of credential

**Download & Verify Options:**
- "Download Credential (JSON)" button
- "Verify with Blockcerts" button → opens Universal Verifier with credential pre-loaded
- "Import to Wallet" instructions:
  ```
  Importing Your Credential to Blockcerts Wallet

  1. Download the credential JSON file above

  2. Open your Blockcerts Wallet

  3. Tap "Add Credential" or "Import"

  4. Select the downloaded JSON file

  5. Your credential is now stored in your wallet!

  6. You can verify and share it anytime from your wallet
  ```

## 6. Credential Structure

### 6.1 Standard Micro-Credential Information
Following Blockcerts and Open Badges standards:

```json
{
  "@context": [
    "https://www.w3.org/2018/credentials/v1",
    "https://w3id.org/blockcerts/v3"
  ],
  "id": "urn:uuid:{credential_identifier}",
  "type": ["VerifiableCredential", "BlockcertsCredential"],
  "issuer": {
    "id": "https://keepreading.org/issuer/profile.json",
    "type": "Profile",
    "name": "Keep Reading",
    "url": "https://keepreading.org",
    "email": "credentials@keepreading.org",
    "image": "https://keepreading.org/logo.png"
  },
  "issuanceDate": "{ISO 8601 timestamp}",
  "credentialSubject": {
    "id": "did:example:{student_public_key}",
    "name": "{student_full_name}",
    "achievement": {
      "type": "Achievement",
      "name": "{subject} - {topic}",
      "description": "Micro-credential for demonstrating proficiency in {topic}",
      "criteria": {
        "narrative": "Achieved passing score on in-person assessment"
      },
      "resultDescription": {
        "type": "ResultDescription",
        "name": "Assessment Score",
        "value": "{assessment_score}"
      }
    }
  },
  "metadata": {
    "assessmentDate": "{assessment_date}",
    "subject": "{subject}",
    "topic": "{topic}",
    "credentialId": "{credential_identifier}"
  },
  "proof": {
    "type": "MerkleProof2019",
    "created": "{ISO 8601 timestamp}",
    "proofValue": "{merkle_proof}",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "{issuer_public_key}"
  }
}
```

### 6.2 Metadata Storage
Additional metadata stored separately in SQLite:
- Internal notes
- Course materials references
- Instructor/assessor information
- Any sensitive information not suitable for blockchain

## 7. Backend API Specification

### 7.1 Authentication Endpoints

#### POST /api/auth/login
Request:
```json
{
  "username": "string",
  "password": "string"
}
```
Response:
```json
{
  "access_token": "string",
  "token_type": "bearer",
  "user": {
    "id": "uuid",
    "username": "string",
    "email": "string",
    "role": "string"
  }
}
```

#### POST /api/auth/logout
Headers: `Authorization: Bearer {token}`
Response: `204 No Content`

### 7.2 Student Endpoints

#### GET /api/student/profile
Headers: `Authorization: Bearer {token}`
Response:
```json
{
  "id": "uuid",
  "username": "string",
  "email": "string",
  "full_name": "string",
  "wallet_public_key": "string|null"
}
```

#### PUT /api/student/wallet
Headers: `Authorization: Bearer {token}`
Request:
```json
{
  "wallet_public_key": "string"
}
```
Response:
```json
{
  "success": true,
  "wallet_public_key": "string"
}
```

#### GET /api/student/credentials
Headers: `Authorization: Bearer {token}`
Response:
```json
{
  "credentials": [
    {
      "id": "uuid",
      "credential_identifier": "string",
      "subject": "string",
      "topic": "string",
      "assessment_score": "decimal",
      "assessment_date": "date",
      "status": "string",
      "blockchain_tx_hash": "string|null",
      "credential_hash": "string|null",
      "issued_at": "timestamp|null"
    }
  ]
}
```

#### GET /api/student/credentials/{id}
Headers: `Authorization: Bearer {token}`
Response:
```json
{
  "id": "uuid",
  "credential_identifier": "string",
  "subject": "string",
  "topic": "string",
  "assessment_score": "decimal",
  "assessment_date": "date",
  "status": "string",
  "blockchain_tx_hash": "string|null",
  "credential_hash": "string|null",
  "credential_json": "object|null",
  "issued_at": "timestamp|null"
}
```

#### POST /api/student/credentials/{id}/issue
Headers: `Authorization: Bearer {token}`
Response:
```json
{
  "success": true,
  "credential_id": "uuid",
  "status": "processing",
  "message": "Credential issuance initiated"
}
```

#### GET /api/student/credentials/{id}/download
Headers: `Authorization: Bearer {token}`
Response: JSON file download

### 7.3 Admin Endpoints

#### GET /api/admin/students
Headers: `Authorization: Bearer {token}`
Query params: `?search=string&limit=int&offset=int`
Response:
```json
{
  "students": [
    {
      "id": "uuid",
      "username": "string",
      "email": "string",
      "full_name": "string",
      "wallet_public_key": "string|null"
    }
  ],
  "total": "integer"
}
```

#### GET /api/admin/credentials
Headers: `Authorization: Bearer {token}`
Query params: `?student_id=uuid&status=string&subject=string&from_date=date&to_date=date&limit=int&offset=int`
Response:
```json
{
  "credentials": [
    {
      "id": "uuid",
      "student": {
        "id": "uuid",
        "full_name": "string",
        "email": "string"
      },
      "credential_identifier": "string",
      "subject": "string",
      "topic": "string",
      "assessment_score": "decimal",
      "assessment_date": "date",
      "status": "string",
      "blockchain_tx_hash": "string|null",
      "issued_at": "timestamp|null",
      "created_at": "timestamp"
    }
  ],
  "total": "integer"
}
```

#### POST /api/admin/credentials
Headers: `Authorization: Bearer {token}`
Request:
```json
{
  "student_id": "uuid",
  "subject": "string",
  "topic": "string",
  "assessment_score": "decimal",
  "assessment_date": "date",
  "passing_threshold": "decimal",
  "metadata": {
    "key": "value"
  }
}
```
Response:
```json
{
  "success": true,
  "credential_id": "uuid",
  "credential_identifier": "string",
  "status": "pending"
}
```

#### GET /api/admin/credentials/{id}
Headers: `Authorization: Bearer {token}`
Response:
```json
{
  "id": "uuid",
  "student": {
    "id": "uuid",
    "full_name": "string",
    "email": "string",
    "wallet_public_key": "string|null"
  },
  "credential_identifier": "string",
  "subject": "string",
  "topic": "string",
  "assessment_score": "decimal",
  "assessment_date": "date",
  "passing_threshold": "decimal",
  "status": "string",
  "blockchain_tx_hash": "string|null",
  "credential_hash": "string|null",
  "credential_json": "object|null",
  "metadata": [
    {
      "key": "string",
      "value": "string"
    }
  ],
  "issued_at": "timestamp|null",
  "created_at": "timestamp"
}
```

## 8. Blockchain Integration

### 8.1 Blockcerts Implementation

#### Tools Required
- **cert-tools**: Generate unsigned certificates
- **cert-issuer**: Sign and issue certificates to Ethereum blockchain

#### Configuration
```python
# issuer_config.py
ISSUER_CONFIG = {
    "issuing_address": "{ethereum_address}",
    "chain": "ethereum_sepolia",
    "node_url": "https://sepolia.infura.io/v3/{project_id}",
    "gas_price": 20,
    "gas_limit": 25000,
    "revocation_list": "https://keepreading.org/revocations.json"
}
```

#### Issuance Process Flow
1. Admin creates credential record (status: pending)
2. Student provides wallet public key
3. Student triggers issuance
4. Backend validates:
   - Student has wallet public key
   - Credential status is pending
   - Assessment score meets threshold
5. Backend generates unsigned certificate using cert-tools
6. Backend signs and anchors certificate using cert-issuer:
   - Creates Merkle tree
   - Anchors Merkle root to Ethereum Sepolia
   - Generates proof for certificate
7. Backend updates database:
   - credential_json: Complete Blockcerts JSON
   - blockchain_tx_hash: Ethereum transaction hash
   - credential_hash: SHA-256 hash of credential
   - status: issued
   - issued_at: timestamp
8. Frontend updates to show issued credential

### 8.2 Ethereum Sepolia Testnet

#### Network Details
- Network Name: Sepolia
- RPC URL: https://sepolia.infura.io/v3/{project_id}
- Chain ID: 11155111
- Currency Symbol: SepoliaETH
- Block Explorer: https://sepolia.etherscan.io

#### Faucets for Test ETH
- https://sepoliafaucet.com/
- https://sepolia-faucet.pk910.de/

#### Transaction Monitoring
- Link credentials to Etherscan for transparency
- Display transaction hash with clickable link to block explorer

## 9. Frontend UI Specifications

### 9.1 Admin Dashboard Pages

#### Login Page
- Simple centered form
- Fields: Username, Password
- "Login" button
- Keep Reading logo

#### Admin Dashboard (Home)
- Header: "Keep Reading - Admin Portal"
- Navigation: Dashboard, Credentials, Students, Logout
- Statistics cards:
  - Total Credentials Issued
  - Pending Credentials
  - Total Students
  - Recent Activity
- Quick actions:
  - "Create New Credential" button

#### Credentials List Page
- Table with columns:
  - Student Name
  - Subject
  - Topic
  - Score
  - Assessment Date
  - Status (badge)
  - Actions (View Details)
- Filters: Student, Status, Subject, Date Range
- Search bar
- Pagination

#### Create Credential Form Page
- Form fields:
  - Student (searchable dropdown)
  - Subject (text input)
  - Topic (text input)
  - Assessment Score (number input)
  - Assessment Date (date picker)
  - Passing Threshold (number input)
  - Metadata (dynamic key-value pairs)
- "Create Credential" button
- "Cancel" button

#### Credential Detail Page
- Credential information display
- Student information
- Status timeline
- Blockchain transaction link (if issued)
- Metadata display

### 9.2 Student Dashboard Pages

#### Login Page
- Same as admin login, different branding

#### Student Dashboard (Home)
- Header: "Keep Reading - My Credentials"
- Navigation: Dashboard, My Credentials, Profile, Logout
- Statistics cards:
  - Total Credentials Earned
  - Average Score
  - Recent Achievements
- Wallet status indicator
- List of recent credentials

#### Wallet Setup Page
- Step-by-step instructions (as detailed in workflow)
- Public key input field with validation
- "Connect Wallet" button
- Help text and links

#### Credentials List Page
- Card layout showing credentials
- Each card displays:
  - Subject badge
  - Topic
  - Score with visual indicator
  - Date earned
  - Status badge
  - "View Details" button

#### Credential Detail Page
- Full credential information
- Credential hash display
- Blockchain transaction link
- QR code
- Action buttons:
  - "Download JSON"
  - "Verify with Blockcerts"
  - "Import Instructions" (expandable)
- Visual certificate representation

#### Profile Page
- User information
- Wallet public key (masked, with copy button)
- "Update Wallet" option
- Account settings

### 9.3 UI/UX Guidelines
- Clean, modern design
- Responsive (mobile-friendly)
- Accessible (WCAG 2.1 AA)
- Loading states for async operations
- Error handling with user-friendly messages
- Success confirmations
- Keep Reading brand colors and logo

## 10. Security Considerations

### 10.1 Authentication & Authorization
- JWT-based authentication
- Role-based access control (RBAC)
- Password hashing (bcrypt or Argon2)
- Token expiration and refresh strategy
- HTTPS only in production

### 10.2 Data Protection
- Environment variables for secrets
- Database connection encryption
- Input validation and sanitization
- SQL injection prevention (use ORMs)
- XSS protection

### 10.3 Blockchain Security
- Private key management (secure storage, never exposed)
- Transaction validation
- Gas limit protection
- Nonce management for concurrent transactions

### 10.4 API Security
- Rate limiting
- CORS configuration
- Request size limits
- Authentication on all protected endpoints

## 11. Testing Strategy

### 11.1 Unit Tests
- Backend business logic
- API endpoint handlers
- Database models
- Blockcerts integration functions

### 11.2 Integration Tests
- API endpoint flows
- Database operations
- Blockchain interaction (testnet)

### 11.3 E2E Tests
- Admin credential creation flow
- Student credential claiming flow
- Wallet setup flow
- Verification flow

### 11.4 Manual Testing Scenarios
1. Admin creates credential for student without wallet → should work, status pending
2. Student sets up wallet → should save public key
3. Student claims credential → should issue to blockchain
4. Student downloads and verifies credential → should verify successfully
5. Admin views all credentials → should see accurate list
6. Student views credential in app → should show hash and details

## 12. Deployment & Infrastructure (PoC)

### 12.1 Development Environment
- Local SQLite database
- Local Ethereum Sepolia node connection (via Infura/Alchemy)
- Environment variables file (.env)

### 12.2 PoC Deployment (Optional)
- Frontend: Vercel/Netlify
- Backend: Heroku/Railway/Render
- Database: Heroku Postgres/Supabase
- Environment: Ethereum Sepolia Testnet

### 12.3 Environment Variables
```
# Database
DATABASE_URL=SQLite://user:password@localhost:5432/keepreading

# Auth
JWT_SECRET=your-secret-key
JWT_EXPIRATION=3600

# Ethereum
ETHEREUM_NETWORK=sepolia
INFURA_PROJECT_ID=your-project-id
ISSUER_PRIVATE_KEY=your-private-key
ISSUER_ADDRESS=your-address

# Blockcerts
REVOCATION_LIST_URL=https://keepreading.org/revocations.json

# App
FRONTEND_URL=http://localhost:3000
BACKEND_URL=http://localhost:8000
```

## 13. Future Enhancements (Post-PoC)

### 13.1 Notifications
- Email notifications when credentials are ready
- In-app notifications
- SMS notifications (optional)

### 13.2 Enhanced Wallet Support
- Support for multiple wallet types
- Web3 wallet integration (MetaMask, etc.)
- Mobile wallet deep linking

### 13.3 Advanced Verification
- Custom embedded verifier in platform
- Bulk verification
- Employer/institution verification portal

### 13.4 Credential Management
- Credential revocation
- Credential expiration
- Credential updates/amendments

### 13.5 Analytics & Reporting
- Credential issuance analytics
- Student achievement analytics
- Custom reports for administrators

### 13.6 Automation
- Automated credential issuance based on LMS integration
- Automated score import from assessment platforms
- Batch credential creation

### 13.7 Branding & Customization
- Custom certificate templates
- White-label capabilities
- Custom verification pages

## 14. Success Metrics for PoC

### 14.1 Technical Success Criteria
- ✅ Admin can create credential records
- ✅ Student can set up wallet (provide public key)
- ✅ Student can claim credential
- ✅ Credential successfully anchored on Ethereum Sepolia
- ✅ Credential verifies on Blockcerts Universal Verifier
- ✅ Student can view credential and hash in app
- ✅ Student can download credential JSON
- ✅ Transaction appears on Sepolia block explorer

### 14.2 User Experience Criteria
- ✅ Intuitive UI for both admin and student
- ✅ Clear instructions for wallet setup
- ✅ Responsive design works on mobile and desktop
- ✅ Error messages are helpful and actionable
- ✅ End-to-end flow takes less than 5 minutes

### 14.3 Documentation Criteria
- ✅ Technical setup documentation
- ✅ User guides for admin and student
- ✅ API documentation
- ✅ Deployment guide

## 15. Development Timeline (Estimate)

### Phase 1: Setup & Infrastructure (Week 1)
- Project initialization (Next.js + FastAPI)
- Database schema creation
- Authentication system
- Development environment setup

### Phase 2: Admin Portal (Week 2)
- Admin UI development
- Credential creation form
- Credentials list and filtering
- Student management

### Phase 3: Student Portal (Week 2-3)
- Student UI development
- Wallet setup flow
- Credentials list and detail views
- Profile management

### Phase 4: Blockchain Integration (Week 3-4)
- Blockcerts setup and configuration
- Credential issuance backend logic
- Ethereum Sepolia integration
- Transaction monitoring

### Phase 5: Testing & Refinement (Week 4-5)
- Unit and integration testing
- E2E testing
- Bug fixes
- UI/UX improvements

### Phase 6: Documentation & Deployment (Week 5)
- User documentation
- Technical documentation
- PoC deployment
- Demo preparation

## 16. Glossary

- **Blockcerts**: Open standard for blockchain-based credentials
- **Micro-credential**: Certification for specific skills or knowledge areas
- **Wallet**: Digital storage for blockchain credentials and keys
- **Public Key**: Cryptographic identifier for credential recipient
- **Credential Hash**: Unique fingerprint of credential data
- **Merkle Proof**: Cryptographic proof linking credential to blockchain
- **Sepolia**: Ethereum test network for development
- **DID**: Decentralized Identifier
- **Verifiable Credential**: Tamper-evident credential with cryptographic proof

## 17. References

- [Blockcerts Documentation](https://www.blockcerts.org/)
- [Blockcerts FAQ](https://www.blockcerts.org/guide/faq.html)
- [Blockcerts Quick Start](https://www.blockcerts.org/guide/quick-start.html)
- [Ethereum Sepolia Testnet](https://sepolia.dev/)
- [W3C Verifiable Credentials](https://www.w3.org/TR/vc-data-model/)
- [Open Badges Specification](https://www.imsglobal.org/spec/ob/v3p0/)

---

**Document Version:** 1.0
**Last Updated:** 2025-10-07
**Author:** Keep Reading Team
**Status:** Draft - PoC Specification
