
# 🔐 HashGuard – Secure File Integrity & Access Management System

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Flask](https://img.shields.io/badge/Flask-3.x-green)
![Turso](https://img.shields.io/badge/Database-Turso-purple)
![Vercel Blob](https://img.shields.io/badge/Storage-Vercel%20Blob-black)
![Encryption](https://img.shields.io/badge/Encryption-AES--256--GCM-red)
![Deployment](https://img.shields.io/badge/Deployment-Vercel-black)

**HashGuard** is a secure, cloud-based file integrity and access management platform developed using Python and Flask. It provides encrypted file storage, SHA-256 integrity verification, permission-based file sharing, secure authentication, and comprehensive audit monitoring.

The system integrates **Turso (libSQL)** for persistent cloud database management and **Vercel Blob** for private cloud file storage. Uploaded files are encrypted using AES-256-GCM before storage, while SHA-256 hashing ensures file integrity and tamper detection.

🌐 **Live Application:** [https://hash-guard-psi.vercel.app](https://hash-guard-psi.vercel.app)

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Application Workflow](#-application-workflow)
- [Installation and Setup](#-installation-and-setup)
- [Environment Configuration](#-environment-configuration)
- [Database Architecture](#-database-architecture)
- [Cloud Storage Architecture](#-cloud-storage-architecture)
- [Security Implementation](#-security-implementation)
- [Project Structure](#-project-structure)
- [Usage Guide](#-usage-guide)
- [Deployment](#-deployment)
- [Future Enhancements](#-future-enhancements)
- [Contributors](#-contributors)

---

## 🚀 Project Overview

HashGuard is a cloud-based secure file management system designed to protect digital documents against unauthorized access, accidental modification, and data tampering.

It combines secure authentication, encrypted cloud storage, file integrity monitoring, and granular access control into a unified platform.

The application allows users to:

- Register and authenticate using CAPTCHA and email OTP verification.
- Upload files encrypted with AES-256-GCM.
- Download and decrypt authorized files.
- Verify file integrity using SHA-256 hashing.
- Detect duplicate and potentially modified files.
- Share files through an approval-based access request system.
- Assign READ_ONLY and READ_WRITE permissions.
- Monitor activities through centralized audit logs.
- Receive notifications for important file and access-related activities.

HashGuard uses a serverless deployment architecture with Vercel, Turso, and Vercel Blob.

---

## ✨ Key Features

### 1. Authentication and Account Security

- **CAPTCHA-protected registration and login:** Server-generated CAPTCHA images help prevent automated login attempts.
- **Email OTP verification:** Six-digit OTP authentication for registration, login, and password recovery.
- **Account lockout:** Automatic 15-minute account lockout after five consecutive failed login attempts.
- **Password security:** Password hashing using Werkzeug security utilities.
- **Security question recovery:** SHA-256 hashed security answers for account recovery.
- **Session management:** Automatic session expiration after inactivity.

### 2. Secure File Management

- **Encrypted file uploads:** Files are encrypted using AES-256-GCM before being stored in cloud storage.
- **Secure downloads:** Authorized users can retrieve and decrypt stored files.
- **File replacement:** Users with appropriate permissions can replace existing file contents.
- **Soft deletion:** Deleted files are marked in the database while preserving their audit history.
- **File validation:** Extension-based allowlist and denylist validation.
- **Randomized filenames:** Stored filenames are generated to avoid exposing original filenames.
- **Duplicate detection:** File comparison using SHA-256 and normalized content hashing.

### 3. File Integrity Monitoring

- **SHA-256 hashing:** Generates cryptographic hashes for uploaded file contents.
- **Integrity verification:** Recalculates hashes after retrieving and decrypting stored files.
- **Tamper detection:** Identifies differences between original and retrieved file contents.
- **File status monitoring:** Maintains file states such as ACTIVE, MODIFIED, and DELETED.
- **Integrity notifications:** Generates notifications when file integrity issues are detected.

### 4. Access Control and File Sharing

- **READ_ONLY permissions:** Allows authorized users to view, download, and verify files.
- **READ_WRITE permissions:** Allows authorized users to replace file contents.
- **Access requests:** Users can request access to files owned by other users.
- **Owner approval:** File owners can approve or reject access requests.
- **Permission revocation:** Owners can revoke previously granted permissions.
- **Permission validation:** Access is checked before protected file operations.

### 5. Audit Logging and Notifications

- Centralized system-wide audit logs.
- File-specific activity history.
- Login activity monitoring.
- IP address and user-agent logging.
- Notifications for access requests and permission changes.
- Tamper-related notifications.
- Searchable audit records and activity monitoring.

### 6. File Comparison

- Upload a local file for comparison against repository files.
- Compare files using SHA-256 and normalized content hashes.
- Identify matching file contents and potential duplicates.

---

## 🏗️ System Architecture

HashGuard follows a layered architecture with separate authentication, file processing, database, and cloud storage components.

```text
                   USER
                    |
                    v
          FRONTEND INTERFACE
        HTML / CSS / JavaScript
              Bootstrap 5
                    |
                    v
           FLASK APPLICATION
                 app.py
                    |
          ---------------------
          |                   |
          v                   v
    AUTHENTICATION        FILE ROUTES
     Flask-Mail           file_routes.py
     CAPTCHA                    |
     Email OTP                   v
                          FILE SERVICE LAYER
                           file_service.py
                                  |
                       ---------------------
                       |                   |
                       v                   v
                TURSO DATABASE       VERCEL BLOB
                 (libSQL)          (Private Storage)
                       |                   |
                       v                   v
                 User Records,       Encrypted Files
                 File Metadata,      AES-256-GCM
                 Permissions,
                 Audit Logs,
                 Notifications
```

### Key Architectural Components

| Layer | Responsibility |
|---|---|
| Frontend | User interface, file management, and dashboard |
| Flask Application | Authentication, routing, and business workflows |
| File Routes | Upload, download, replacement, and access operations |
| File Service | Encryption, hashing, integrity verification, and file processing |
| Turso Database | Persistent application data and metadata |
| Vercel Blob | Private storage of encrypted file contents |
| Flask-Mail | Email OTP delivery |
| Vercel | Application deployment and hosting |

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask 3.x |
| Frontend | HTML5, CSS3, JavaScript |
| CSS Framework | Bootstrap 5.3.3 |
| Database | Turso (libSQL) |
| Database Driver | turso_serverless |
| Cloud File Storage | Vercel Blob |
| Encryption | AES-256-GCM |
| Integrity Verification | SHA-256 |
| Password Hashing | Werkzeug |
| Email Service | Flask-Mail, SMTP |
| CAPTCHA Generation | Pillow |
| Environment Management | python-dotenv |
| Deployment | Vercel |
| Version Control | Git and GitHub |

---

## 🔄 Application Workflow

### Phase 1: User Authentication

1. User registers through the signup interface.
2. CAPTCHA verification is performed.
3. Registration details are stored in the pending registration workflow.
4. An OTP is sent to the registered email address.
5. The user verifies the OTP to activate the account.
6. Login requires credential verification and email OTP authentication.

### Phase 2: Secure File Upload

1. User selects a file for upload.
2. The file extension and other validation rules are checked.
3. SHA-256 and content hashes are generated.
4. The file is encrypted using AES-256-GCM.
5. The encrypted file is uploaded to private Vercel Blob storage.
6. File metadata and integrity information are stored in Turso.
7. An audit record is generated.

### Phase 3: Secure File Retrieval

1. The authenticated user requests a file.
2. Access permissions are checked.
3. The encrypted file is retrieved from Vercel Blob.
4. The file is decrypted using the configured AES encryption key.
5. The original file is delivered to the authorized user.

### Phase 4: Integrity Verification

1. The encrypted file is retrieved from cloud storage.
2. The file is decrypted.
3. SHA-256 is recalculated.
4. The calculated hash is compared with the stored hash.
5. The integrity status is updated.
6. Relevant audit records and notifications are generated.

### Phase 5: Access Management

1. A user requests access to another user's file.
2. The file owner receives a notification.
3. The owner approves or rejects the request.
4. Approved permissions are stored in the database.
5. Authorized file operations are controlled through permission checks.

---

## 💻 Installation and Setup

### Prerequisites

- Python 3.9 or above
- pip
- Git
- A Turso database
- A Vercel Blob store
- An SMTP account for email OTP functionality

### 1. Clone the Repository

```bash
git clone https://github.com/ChhaviAmbasta/HashGuard.git
cd HashGuard
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```powershell
venv\Scripts\activate
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file using the provided environment template:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Add your configuration values to the `.env` file.

Refer to the Environment Configuration section.

### 5. Run the Application

After configuring the required database, cloud storage, encryption, and email credentials:

```bash
python app.py
```

Open the application in your browser:

```text
http://localhost:5000
```

**Important:** The application uses Turso for database operations and Vercel Blob for file storage. Local development therefore requires valid cloud service credentials. Do not run legacy SQLite initialization or migration scripts against the production Turso database.

---

## ⚙️ Environment Configuration

HashGuard uses environment variables to manage application credentials, encryption keys, database access, and cloud storage configuration.

| Variable | Required | Description |
|---|---|---|
| `HASHGUARD_SECRET_KEY` | Yes | Flask session signing key |
| `AES_ENCRYPTION_KEY` | Yes | Base64-encoded 32-byte AES-256 encryption key |
| `TURSO_DATABASE_URL` | Yes | Turso database connection URL |
| `TURSO_AUTH_TOKEN` | Yes | Turso database authentication token |
| `BLOB_READ_WRITE_TOKEN` | Yes | Vercel Blob read/write access token |
| `MAIL_SERVER` | Yes | SMTP server hostname |
| `MAIL_PORT` | Yes | SMTP port |
| `MAIL_USE_TLS` | Yes | Enables SMTP TLS |
| `MAIL_USERNAME` | Yes | SMTP sender email address |
| `MAIL_PASSWORD` | Yes | SMTP app password or credential |
| `MAIL_DEFAULT_SENDER` | No | Optional sender address override |

### Generating Application Secrets

Generate a Flask secret key:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Generate a new AES-256 encryption key only when setting up a new independent environment:

```bash
python -c "import base64, os; print(base64.b64encode(os.urandom(32)).decode())"
```

**Security Notes:**

- Never commit `.env` files or actual credentials to GitHub.
- Never expose Turso or Vercel Blob tokens.
- Keep the AES encryption key safe and consistent with the key used to encrypt existing files.
- Changing the AES key without a proper migration will prevent existing encrypted files from being decrypted.
- Configure environment variables separately in Vercel for the required deployment environments.

---

## 🗄️ Database Architecture

HashGuard uses **Turso (libSQL)** as its persistent cloud database.

Turso provides the database infrastructure required to store application records independently of the temporary filesystem of the serverless application runtime.

### Database Entities

#### Authentication

- `users` – Registered user accounts and authentication information.
- `pending_registrations` – Registration details awaiting OTP verification.
- `otp_verification` – OTP records and verification status.
- `login_audit` – Login success and failure records.

#### Files and Storage

- `files` – File metadata, ownership, stored filenames, hashes, and file status.
- `file_audit_logs` – File-specific activity history.

#### Access Control

- `access_requests` – File access requests and their approval status.
- `file_permissions` – Granted file permissions.

#### Monitoring

- `audit_logs` – Consolidated application activity records.
- `notifications` – User-specific notifications.

### Database Responsibilities

Turso stores:

- User and authentication records.
- File metadata and ownership.
- SHA-256 and content hashes.
- File permissions and access requests.
- OTP verification records.
- Audit logs and notifications.

**Note:** Actual file contents are stored separately in Vercel Blob. Turso stores the associated metadata and references.

---

## ☁️ Cloud Storage Architecture

HashGuard uses **Vercel Blob with private access** for encrypted file storage.

### Storage Workflow

1. A user uploads a file through the application.
2. The file is validated and hashed.
3. AES-256-GCM encryption is applied.
4. The encrypted content is uploaded to private Vercel Blob storage.
5. File metadata and integrity information are recorded in Turso.
6. Authorized download requests retrieve the encrypted content.
7. The application decrypts the content before delivering the original file.

### Cloud Infrastructure

| Service | Purpose |
|---|---|
| Vercel | Application hosting and deployment |
| Turso | Persistent cloud database |
| Vercel Blob | Private encrypted file storage |
| SMTP | Email OTP delivery |

---

## 🔒 Security Implementation

### Cryptographic Security

- AES-256-GCM authenticated encryption for file contents.
- Randomized encryption nonces.
- SHA-256 file integrity verification.
- Normalized content hashing for duplicate detection.
- Werkzeug password hashing.
- SHA-256 hashing of security question answers.

### Authentication Security

- CAPTCHA-based registration and login.
- Email-based OTP verification.
- OTP expiration and resend cooldown.
- Account lockout after repeated failed login attempts.
- Session expiration and logout handling.

### Application Security

- Parameterized SQL queries.
- File extension validation.
- Filename sanitization.
- Permission-based file access.
- Private cloud storage.
- Environment-based secret management.
- Audit logging for important application activities.
- Soft deletion to preserve file history.

---

## 📂 Project Structure

```text
HashGuard/
│
├── app.py
├── file_routes.py
├── file_service.py
├── requirements.txt
├── .env.example
├── .gitignore
│
├── create_db.py
├── migrate_db.py
├── schema.sql
│
├── database/
│
├── static/
│   ├── css/
│   │   └── style.css
│   │
│   └── js/
│       └── app.js
│
├── templates/
│   ├── partials/
│   ├── audit_logs.html
│   ├── compare_file.html
│   ├── dashboard.html
│   ├── file_details.html
│   ├── forgot_password.html
│   ├── forgot_password_reset.html
│   ├── login.html
│   ├── requests.html
│   ├── request_access.html
│   ├── signup.html
│   ├── upload.html
│   └── verify_otp.html
│
├── uploads/
│
└── utils/
    ├── __init__.py
    ├── encryption.py
    ├── file_hash.py
    └── file_validator.py
```

---

## 📖 Usage Guide

### 1. Account Registration

- Open the signup page.
- Enter the required registration details.
- Complete CAPTCHA verification.
- Verify the email OTP.
- Activate your account.

### 2. Login

- Enter your registered credentials.
- Complete CAPTCHA verification.
- Verify the login OTP.
- Access the dashboard.

### 3. File Upload

- Navigate to the upload page.
- Select an allowed file.
- The application validates, hashes, encrypts, and uploads the file.
- File metadata is stored in Turso.

### 4. File Download

- Select an authorized file.
- Click the download option.
- The application retrieves and decrypts the file.

### 5. Verify File Integrity

- Select the file verification option.
- HashGuard retrieves and decrypts the stored content.
- The SHA-256 hash is recalculated and compared.
- The integrity result is displayed.

### 6. Request File Access

- Open another user's file.
- Submit an access request.
- Select READ_ONLY or READ_WRITE.
- Wait for the file owner's approval.

### 7. Audit Monitoring

- Open the Audit Logs section.
- Review system-wide activity.
- Check file-specific activity through the file details page.

### 8. Password Recovery

- Navigate to the Forgot Password page.
- Enter the registered email.
- Complete the required verification process.
- Set a new password.

---

## 🌐 Deployment

HashGuard is deployed using Vercel with cloud-based database and storage services.

**Production Application:**

[https://hash-guard-psi.vercel.app](https://hash-guard-psi.vercel.app)

### Deployment Infrastructure

- **Hosting Platform:** Vercel
- **Application Framework:** Flask
- **Database:** Turso (libSQL)
- **File Storage:** Vercel Blob
- **Email Service:** SMTP using Flask-Mail
- **Source Control:** GitHub

### Deployment Configuration

1. Connect the GitHub repository to Vercel.
2. Configure the required environment variables.
3. Configure Turso database credentials.
4. Configure Vercel Blob storage credentials.
5. Configure email SMTP credentials.
6. Deploy the application.
7. Verify authentication, file operations, database connectivity, and email delivery.

---

## 🔮 Future Enhancements

Potential future improvements include:

- **File Versioning:** Maintain multiple historical versions of uploaded files.
- **Advanced Role-Based Access Control:** Introduce Admin, Editor, and Viewer roles.
- **Automated Integrity Monitoring:** Schedule periodic file verification.
- **Enhanced Threat Detection:** Identify suspicious file activity.
- **Advanced File Analytics:** Generate detailed file activity and security reports.
- **REST API Integration:** Provide secure APIs for external applications.
- **Expanded File Support:** Add content extraction for more document formats.
- **Multi-Factor Authentication:** Support authenticator applications.
- **Advanced Audit Export:** Export audit logs in CSV and JSON formats.
- **Storage Lifecycle Management:** Introduce retention and archival policies.

---

## 👩‍💻 Contributors

- **Chhavi Ambasta**
- **Shafaq Ahmed**
- **Khushi Singh**

### Project Focus

Cybersecurity | Secure File Management | Cloud Storage | Cryptography | Digital Forensics | File Integrity Monitoring

---

**HashGuard – Secure Your Files. Verify Their Integrity. Control Their Access.** 🔐
