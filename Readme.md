# IMCS E-Sign Backend Python - Comprehensive Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Modules and Functionality](#modules-and-functionality)
4. [Database Schema and Mappings](#database-schema-and-mappings)
5. [Validations](#validations)
6. [Interconnections Between Modules](#interconnections-between-modules)
7. [API Endpoints](#api-endpoints)
8. [User Roles and Permissions](#user-roles-and-permissions)
9. [Workflows](#workflows)
10. [Security Features](#security-features)
11. [Deployment and Configuration](#deployment-and-configuration)

## Project Overview

The IMCS E-Sign Backend is a Django-based REST API application that provides electronic signature functionality for multi-tenant organizations. The system supports document template creation, document generation, sequential signing workflows, and comprehensive user management across different company databases.

### Key Features
- **Multi-tenancy**: Separate databases for each company
- **User Management**: Multiple user types (Product Admin, Company Admin, End Users, Candidates)
- **Document Management**: Template-based document creation with customizable fields
- **Sequential Signing**: Ordered signature workflow with email notifications
- **Role-Based Access Control**: Granular permissions system
- **JWT Authentication**: Secure token-based authentication
- **Real-time Notifications**: Email notifications for signing requests and completions

## Architecture

### Technology Stack
- **Framework**: Django 4.x with Django REST Framework (DRF)
- **Database**: PostgreSQL with multi-tenant database routing
- **Authentication**: JWT (JSON Web Tokens)
- **API Documentation**: Swagger/OpenAPI via DRF-YASG
- **WebSockets**: Django Channels for real-time features
- **Email**: SMTP integration for notifications
- **File Storage**: Base64 encoded file storage in database

### Application Structure
```
imcs_e-sign_backend_python/
├── imcs_backend/          # Main Django project
│   ├── settings.py       # Project configuration
│   ├── urls.py          # Main URL routing
│   └── wsgi.py          # WSGI configuration
├── e_sign_app/           # Main application
│   ├── models.py        # Database models
│   ├── serializers.py   # DRF serializers
│   ├── views.py         # API views and viewsets
│   ├── permissions.py   # Custom permissions
│   ├── authentication.py # JWT authentication
│   ├── middleware.py    # Tenant middleware
│   ├── db_router.py     # Database routing
│   ├── utils.py         # Utility functions
│   ├── signals.py       # Django signals
│   ├── exceptions.py    # Custom exception handlers
│   ├── urls.py          # App URL routing
│   └── migrations/      # Database migrations
├── media/               # File storage directory
├── requirements.txt     # Python dependencies
└── manage.py           # Django management script
```

## Modules and Functionality

### 1. Authentication Module (`authentication.py`, `views.py`)
**Purpose**: Handles JWT-based authentication for different user types.

**Functionality**:
- Custom JWT authentication class supporting multiple user types
- Token generation with user type and company code encoding
- Database switching based on company code in token
- Token expiration and validation

**Key Methods**:
- `authenticate()`: Validates JWT tokens and switches databases
- `get_user()`: Retrieves user instances from appropriate databases

### 2. User Management Module (`models.py`, `views.py`)
**Purpose**: Manages different types of users in the system.

**User Types**:
1. **CustomUser (Product Admin)**: System-level administrators
2. **CompanyAdmin**: Company-specific administrators
3. **User (End User)**: Regular company employees with roles
4. **Candidate**: External users for document signing

**Functionality**:
- User registration and authentication
- Password reset functionality
- User activation/deactivation
- Hierarchical relationships (reporting managers)

### 3. Company Management Module (`models.py`, `views.py`)
**Purpose**: Handles multi-tenant company setup and management.

**Functionality**:
- Company registration with automatic database creation
- Company address management
- Company code generation (unique alphanumeric identifier)
- Database isolation per company

### 4. Role and Permission Module (`models.py`, `permissions.py`)
**Purpose**: Implements role-based access control.

**Functionality**:
- Role creation with JSON-based permissions
- Permission inheritance and hierarchy
- User-role assignments
- Object-level permissions

### 5. Template Management Module (`models.py`, `views.py`)
**Purpose**: Manages document templates with customizable fields.

**Functionality**:
- Template upload (PDF/DOC/DOCX) with base64 encoding
- Field definition (signature, date, text, initials)
- Template status management (active/inactive)
- Template ownership and sharing

### 6. Document Management Module (`models.py`, `views.py`)
**Purpose**: Handles document creation and signing workflows.

**Functionality**:
- Document generation from templates
- Signer assignment and ordering
- Sequential signing workflow
- Document status tracking (pending, signed, completed)

### 7. Email Notification Module (`utils.py`)
**Purpose**: Sends automated emails for various events.

**Functionality**:
- Welcome emails for new users
- Signing request notifications
- Sequential signing emails
- Completion notifications
- Password reset emails

### 8. Database Routing Module (`db_router.py`, `middleware.py`)
**Purpose**: Implements multi-tenancy through database routing.

**Functionality**:
- Dynamic database creation for new companies
- Request-based database switching
- Tenant middleware for automatic database selection

## Database Schema and Mappings

### Core Tables

#### 1. CustomUser (product_admin)
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | AutoField | Primary key | Auto-generated |
| email | EmailField | Unique email | Required, unique |
| is_productadmin | BooleanField | Product admin flag | Default: False |
| reset_token | CharField | Password reset token | Optional |
| reset_token_expiry | DateTimeField | Token expiration | Optional |

#### 2. Company
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | AutoField | Primary key | Auto-generated |
| name | CharField | Company name | Required, max 255 |
| registration_number | CharField | Legal registration | Required, unique |
| contact_number | CharField | Contact phone | Required, max 20 |
| email | EmailField | Company email | Required, unique |
| company_code | CharField | Unique identifier | Required, unique, alphanumeric |
| db_name | CharField | Database name | Auto-generated |
| address_id | OneToOneField | Company address | Optional |

#### 3. CompanyAddress
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | AutoField | Primary key | Auto-generated |
| address_line_1 | CharField | Street address | Required |
| address_line_2 | CharField | Additional address | Optional |
| city | CharField | City | Required |
| state | CharField | State/Province | Required |
| country | CharField | Country | Required |
| zip_code | CharField | Postal code | Required |

#### 4. Role
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | AutoField | Primary key | Auto-generated |
| name | CharField | Role name | Required, unique per company |
| description | TextField | Role description | Optional |
| permissions | JSONField | Permission structure | Required |
| status | CharField | Active/Inactive | Required |
| priority | IntegerField | Authority level | Required, default 0 |
| company | ForeignKey | Associated company | Required |

#### 5. CompanyAdmin
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | AutoField | Primary key | Auto-generated |
| first_name | CharField | First name | Required |
| last_name | CharField | Last name | Required |
| email | EmailField | Email address | Required, unique |
| active | BooleanField | Account status | Default: True |
| is_admin | BooleanField | Admin flag | Default: False |
| company | OneToOneField | Associated company | Optional |

#### 6. User (End User)
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | AutoField | Primary key | Auto-generated |
| first_name | CharField | First name | Required |
| last_name | CharField | Last name | Required |
| email | EmailField | Email address | Required, unique |
| phone_number | CharField | Phone number | Optional |
| active | BooleanField | Account status | Default: True |
| is_user | BooleanField | User flag | Default: True |
| subordinators | BooleanField | Has subordinates | Default: False |
| company | ForeignKey | Associated company | Optional |
| roles | ManyToManyField | User roles | Optional |
| reporting_person | ForeignKey | Manager | Optional, self-referential |

#### 7. Candidate
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | AutoField | Primary key | Auto-generated |
| first_name | CharField | First name | Required |
| last_name | CharField | Last name | Required |
| email | EmailField | Email address | Required, unique |
| active | BooleanField | Account status | Default: True |
| company | ForeignKey | Associated company | Optional |
| roles | ManyToManyField | User roles | Optional |
| created_by | ForeignKey | Creator (User) | Required |

#### 8. Template
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | AutoField | Primary key | Auto-generated |
| name | CharField | Template name | Required |
| file | TextField | Base64 encoded file | Required |
| status | CharField | Active/Inactive | Required |
| created_by | ForeignKey | Creator (User) | Optional |
| company | ForeignKey | Associated company | Optional |

#### 9. TemplateField
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | AutoField | Primary key | Auto-generated |
| template | ForeignKey | Associated template | Required |
| role | CharField | Signer role | Required |
| field_type | CharField | Field type | Required |
| page | IntegerField | Page number | Required |

#### 10. Documents
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | AutoField | Primary key | Auto-generated |
| template_id | ForeignKey | Source template | Required |
| created_by | ForeignKey | Creator (User) | Required |
| company | ForeignKey | Associated company | Optional |
| status | CharField | Document status | Required |
| current_signer_order | IntegerField | Current signer | Default: 1 |

#### 11. DocumentSigners
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | AutoField | Primary key | Auto-generated |
| document_id | ForeignKey | Associated document | Required |
| role | CharField | Signer role | Required |
| name | CharField | Signer name | Required |
| email | EmailField | Signer email | Required |
| signer_order | IntegerField | Signing order | Required |
| sign | TextField | Signature data | Optional |
| signed_at | DateTimeField | Signing timestamp | Optional |
| status | CharField | Signing status | Required |
| declined | BooleanField | Decline flag | Default: False |

## Validations

### Model-Level Validations

#### CustomUser
- Email uniqueness
- Only one product admin allowed
- Password validation (Django built-in)

#### Company
- Registration number uniqueness
- Company code: alphanumeric only, max 10 characters
- Email uniqueness
- Database name auto-generation

#### Role
- Name uniqueness per company
- Permissions must be valid JSON dictionary
- Priority must be non-negative integer

#### User (End User)
- Email uniqueness
- Reporting person cannot be self
- No circular reporting relationships
- Phone number format validation

#### Template
- File must be valid base64
- File size limit: 10MB
- Supported formats: PDF, DOC, DOCX
- Name cannot be empty

#### Documents
- Template must exist and be active
- Creator must be CompanyUser
- Signers must have valid emails

### Serializer Validations

#### LoginSerializer
- Email format validation
- Company code required for non-product-admin users

#### CompanySerializer
- Admin data validation
- Address fields validation
- Company code format validation

#### User Serializers
- Password confirmation matching
- Email uniqueness across user types
- Role assignments validation

#### Template Serializers
- File type validation
- Base64 decoding validation
- Field uniqueness per template/page/role/type

## Interconnections Between Modules

### User Hierarchy and Relationships
```
Product Admin
├── Manages Company Admins
├── Manages Companies
└── Manages Global Settings

Company Admin
├── Manages Company Users
├── Manages Roles
├── Manages Templates
└── Manages Candidates

Company User
├── Creates Documents
├── Signs Documents
├── Manages Subordinates
└── Has Roles and Permissions

Candidate
└── Signs Assigned Documents
```

### Document Workflow Chain
```
Template Creation → Document Generation → Signer Assignment → Sequential Signing → Completion
     ↓                    ↓                      ↓                      ↓              ↓
  TemplateField       Documents            DocumentSigners        Signals        Email
  (Field Types)       (Status Tracking)    (Order Management)   (Notifications) (Completion)
```

### Database Relationships
```
Company (1) ──── (1) CompanyAddress
   │
   ├── (M) Role
   │     └── (M) User (through user_roles)
   │     └── (M) Candidate (through candidate_roles)
   │
   ├── (M) User
   │     └── (1) User.reporting_person (self-referential)
   │     └── (M) User.subordinates (reverse relationship)
   │
   ├── (M) Candidate
   │
   ├── (M) Template
   │     └── (M) TemplateField
   │     └── (M) Documents
   │
   └── (M) Documents
         └── (M) DocumentSigners
```

### Permission Flow
```
User → Roles → Permissions → Views → Database Access
   ↓      ↓         ↓         ↓         ↓
Login  Assignment  JSON     Check    Router
Token  (M2M)     Structure  Logic   Switching
```

## API Endpoints

### Authentication Endpoints
- `POST /login/` - User authentication
- `POST /password-reset-request/` - Request password reset
- `POST /password-reset-confirm/` - Confirm password reset
- `POST /change-password/` - Change password

### User Management Endpoints
- `GET/POST /users/` - List/Create end users
- `GET/PUT/DELETE /users/{id}/` - User CRUD operations
- `GET /users/active/` - Active users
- `GET /users/inactive/` - Inactive users
- `GET /users/{id}/subordinates/` - User subordinates

### Company Management Endpoints
- `GET/POST /companies/` - List/Create companies
- `GET/PUT/DELETE /companies/{id}/` - Company CRUD

### Role Management Endpoints
- `GET/POST /roles/?company_code={code}` - List/Create roles
- `GET/PUT/DELETE /roles/{id}/?company_code={code}` - Role CRUD
- `GET /roles/active/?company_code={code}` - Active roles
- `GET /roles/inactive/?company_code={code}` - Inactive roles

### Template Management Endpoints
- `GET/POST /templates/` - List/Create templates
- `GET/PUT/DELETE /templates/{id}/` - Template CRUD
- `GET /templates/{id}/download/` - Download template

### Document Management Endpoints
- `GET/POST /document/` - List/Create documents
- `GET/PUT/DELETE /document/{id}/` - Document CRUD
- `POST /document/{id}/sign/` - Sign document
- `GET /document/{id}/next_signer/` - Get next signer

### Signer Management Endpoints
- `GET /document-signers/` - List pending signatures
- `GET/PUT /document-signers/{id}/` - Signer operations

## User Roles and Permissions

### Permission Classes
1. **IsAuthenticated** - Basic authentication check
2. **IsProductAdmin** - Product administrator access
3. **IsProductAdminOrCompanyAdmin** - Admin-level access
4. **IsEndUser** - End user access
5. **IsEndUserOrCandidate** - User or candidate access
6. **IsDocumentCreatorOrSigner** - Document access control
7. **IsTemplateOwner** - Template ownership control
8. **DocumentSignerPermission** - Signer-specific access

### Role-Based Permissions Structure
```json
{
  "permissions": {
    "users": ["create", "read", "update", "delete"],
    "documents": ["create", "read", "sign"],
    "templates": ["create", "read"],
    "roles": ["read"]
  }
}
```

## Workflows

### 1. Company Onboarding Workflow
1. Product Admin creates company with admin details
2. System creates separate PostgreSQL database
3. System runs migrations on new database
4. Company Admin account created in both databases
5. Welcome email sent to Company Admin

### 2. User Management Workflow
1. Company Admin creates roles with permissions
2. Company Admin creates end users and assigns roles
3. System sends welcome emails with credentials
4. Users can reset passwords if needed
5. Hierarchical relationships established

### 3. Document Creation and Signing Workflow
1. Company User uploads template with fields
2. Company User creates document from template
3. System assigns signers with order
4. Email sent to first signer
5. Signers sign in sequence
6. After each signature, next signer notified
7. When all signed, document marked complete
8. Completion email sent to creator

### 4. Authentication Workflow
1. User provides email, password, company_code
2. System determines user type and database
3. JWT token generated with user info
4. Subsequent requests include token
5. Middleware switches database based on token

## Security Features

### Authentication & Authorization
- JWT token-based authentication
- Token expiration (7 days default)
- Role-based access control
- Object-level permissions
- Password hashing with Django's PBKDF2

### Data Security
- Multi-tenant database isolation
- Base64 file encoding for storage
- Input validation and sanitization
- SQL injection prevention via ORM
- XSS protection via DRF

### Network Security
- CORS configuration for allowed origins
- HTTPS enforcement in production
- Rate limiting capabilities
- Secure headers middleware

## Deployment and Configuration

### Environment Variables
```bash
POSTGRES_DB=your_db_name
POSTGRES_USER=your_db_user
POSTGRES_PASSWORD=your_db_password
POSTGRES_HOST=localhost
POSTGRES_PORT=5432

JWT_SECRET=your_jwt_secret
JWT_ALGORITHM=HS256
JWT_EXPIRATION_DELTA=604800

EMAIL_HOST=smtp-mail.outlook.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your_email@outlook.com
EMAIL_HOST_PASSWORD=your_email_password
DEFAULT_FROM_EMAIL=your_email@outlook.com
```

### Database Configuration
- PostgreSQL as primary database
- Dynamic database creation for tenants
- Connection pooling via Django's connection management

### File Upload Configuration
- Maximum file size: 10MB
- Supported formats: PDF, DOC, DOCX
- Base64 encoding for database storage
- File validation on upload

### Email Configuration
- SMTP integration with Outlook
- TLS encryption
- Template-based email content
- Error handling for failed sends

---

**Document Version**: 1.0
**Last Updated**: January 2025
**Prepared By**: Development Team
**Approved By**: Management
