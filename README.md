# AetherEdu Cloud — Enterprise Education Management Platform

AetherEdu Cloud is a cloud-based enterprise education management platform designed with zero-trust principles, role-based access control (RBAC), and hardware-grade WebCrypto **AES-GCM 256-bit** field-level encryption (FLE) for sensitive student Personally Identifiable Information (PII).

---

## Key Features

### 1. Role-Based Dashboards & Access Control (RBAC)
Switch seamlessly between five distinct institutional personas to test permissions, data visibility, and audit logging:
- **System Administrator (`admin`)**: Full institutional oversight, enrollment metrics, cryptographic key status, financial health, and directory access.
- **Faculty / Teacher (`teacher`)**: Classroom attendance tracking, gradebook publishing, course rosters, and limited student record visibility.
- **Student (`student`)**: Personal academic performance, GPA tracking, attendance history, course schedule, and campus announcements.
- **Parent / Guardian (`parent`)**: Linked student progress monitoring, attendance alerts, and tuition fee invoice settlement.
- **Data Protection Officer (`dpo`)**: Zero-trust cryptographic vault oversight, live key rotation, FERPA/GDPR compliance verification, and tamper-evident SHA-256 HMAC audit log inspection.

### 2. Cryptographic Vault & Field-Level Encryption (AES-GCM 256-bit)
- **WebCrypto API Engine**: Uses native browser `window.crypto.subtle` (`AES-GCM`, 256-bit keys, 96-bit unique IVs, and 128-bit authentication tags) to encrypt and decrypt sensitive student fields (`nationalId`, `medicalNotes`, `emergencyContact`, `disciplinaryRecord`).
- **Authorized On-Demand Decryption**: Sensitive student PII remains encrypted at rest in state (`ciphertext`, `iv`, `tag`, `keyId`) and can only be decrypted in-memory by authorized roles (`admin`, `dpo`), generating an immutable audit log entry on every access.
- **Live Master Key Rotation**: Rotate the active master encryption key (`key_aes256_v3_primary` → `v4`, etc.) and automatically re-encrypt all active student PII envelopes across the platform.
- **Interactive Cipher Sandbox**: Test real-time AES-GCM-256 encryption and authentication tag verification inside the Security Vault Modal.

### 3. Core Institutional Modules
- **Student Directory**: Search, filter, enroll new students with automatic client-side field encryption, and inspect raw ciphertext envelopes vs. decrypted PII payloads.
- **Attendance Tracker**: Daily and course-level attendance registration (`present`, `absent`, `late`, `excused`) with real-time attendance rate calculations.
- **Academic Gradebook**: Manage courses, publish graded assessments (`Exam`, `Quiz`, `Lab`, `Project`, `Assignment`), and track student GPA distributions.
- **Tuition & Fee Management**: Track term invoices, scholarships, pending balances, and process payments (`Stripe Cloud Pay`, `ACH Wire`, `Direct Debit`, `Campus Card`).
- **Announcements Hub**: Broadcast role-targeted institutional alerts and campus updates with priority levels (`normal`, `urgent`).
- **Django / PostgreSQL Reference Blueprint**: Includes a full backend architectural reference modal detailing production Django ORM models, custom `EncryptedTextField` implementations, KMS envelope encryption, and PostgreSQL Row-Level Security (RLS) policies.

---

## Tech Stack

- **Frontend**: React 19, TypeScript, Tailwind CSS v4
- **Icons & UI**: Lucide React
- **Cryptography**: Native Browser WebCrypto API (`AES-GCM-256` & `SHA-256` digests)
- **Build Tool**: Vite 8

---

## Project Structure

```text
├── index.html                  # Application entry HTML & typography imports
├── metadata.json               # Application metadata & capabilities
├── package.json                # Dependencies and scripts
├── src/
│   ├── App.tsx                 # Root layout, navigation controller, and modal host
│   ├── main.tsx                # React DOM mount point
│   ├── index.css               # Tailwind CSS v4 imports and custom scrollbars
│   ├── context/
│   │   ├── AuthContext.tsx     # Role switching & RBAC permission evaluation
│   │   └── SchoolDataContext.tsx # Central state for students, grades, attendance, fees & audit logs
│   ├── crypto/
│   │   └── encryptionVault.ts  # WebCrypto AES-GCM-256 engine, key rotation & SHA-256 audit signing
│   ├── mockData/
│   │   └── initialData.ts      # Seeded institutional records & pre-encrypted student envelopes
│   ├── types/
│   │   └── index.ts            # TypeScript interfaces for entities, RBAC, and EncryptedField envelopes
│   └── components/
│       ├── academics/          # GradebookView.tsx
│       ├── attendance/         # AttendanceTracker.tsx
│       ├── communication/      # AnnouncementsHub.tsx
│       ├── dashboards/         # Admin, Teacher, Student, Parent, and DPO dashboards
│       ├── finance/            # FeeManagement.tsx
│       ├── navigation/         # TopBar.tsx & Sidebar.tsx
│       ├── security/           # SecurityVaultModal.tsx & DjangoArchitectureModal.tsx
│       └── students/           # StudentDirectory.tsx, StudentDetailModal.tsx, AddStudentModal.tsx
├── tsconfig.json
└── vite.config.ts
```

---

## Getting Started

### Prerequisites
- **Node.js** (v18+ recommended)
- **npm**

### Installation & Local Development

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server (runs on port 3000):**
   ```bash
   npm run dev
   ```

3. **Type-check the codebase:**
   ```bash
   npm run lint
   ```

4. **Build for production:**
   ```bash
   npm run build
   ```

---

## Compliance & Security Standards Modeled
- **NIST SP 800-38D**: AES-GCM 256-bit authenticated encryption with 96-bit initialization vectors (IV) and 128-bit integrity tags.
- **FERPA & GDPR**: Purpose-bound PII decryption, role-based access enforcement, data minimization, and cryptographically signed audit trails.
