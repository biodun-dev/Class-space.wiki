
# Product Requirements Document (PRD)
**Product Name:** ClassSpace

## Objective
ClassSpace is a multi-tenant virtual learning platform designed for online schools and training organizations. The platform enables businesses to onboard students, manage cohorts, accept payments, and conduct structured virtual classes within customizable virtual environments. The platform integrates real-time video communication, whiteboarding, assignments, grading workflows, and strict role-based access control.

## Target Users
- Online Schools and Educational Organizations
- Independent Teachers and Instructors
- Students enrolled in structured online cohorts
- Platform Administrators

## User Roles and Access

| Role | Capabilities |
|---|---|
| Super Admin | Manage platform operations, onboard schools, configure available workspace templates, access global reports |
| School Admin | Manage cohorts, select classrooms, assign teachers and students, manage payments, view reports |
| Teacher | Manage assigned cohorts, create assignments, grade submissions, conduct virtual classes, manage whiteboards |
| Student | Join assigned cohorts, attend classes, submit assignments, access shared resources, interact with whiteboards when permitted |

## Key Modules and Features

### 1. School Onboarding and Tenant Management
- Schools register through a dedicated onboarding portal
- Each school is assigned a unique tenant ID
- Tenant ID governs all data access and operations for the school
- Schools can configure branding, cohort policies, and payment settings

### 2. Student Onboarding, Payment, and Credential Provisioning

**Phase 1: Pre-Enrollment Form**
- Students provide Full Name, Email Address, optional Phone Number, and select a desired cohort or course
- The system saves the record with status `pending_payment`

**Phase 2: Payment Processing**
- Payment handled through integrated gateways (Stripe, Paystack)
- Upon successful payment:
  - System generates a unique username and a secure temporary password
  - Student is marked active and linked to the correct tenant and cohort
  - Credentials securely hashed and stored

**Phase 3: Credential Dispatch and Welcome Email**
- Automated welcome email sent containing login credentials, class access link, and onboarding instructions

**Phase 4: First Login and Access**
- Students required to change password on first login (configurable)
- Access granted to cohort-specific classrooms, resources, and assignments

### 3. Cohort and Class Management
- School Admins create cohorts, assign teachers, and enroll students
- Each cohort is linked to a selected virtual classroom template
- Class sessions are scheduled with automated attendance logging
- Teachers can control classroom settings and access within the cohort

### 4. Virtual Classroom Workspace Management

**Workspace Catalog and Types**
- Super Admin defines the available virtual classroom types:
  - Lecture Room (one-to-many presentation)
  - Group Discussion Room (many-to-many with proximity-based chat)
  - Workshop Room (breakout group functionality)
  - Exam Room (restricted interaction with monitoring)

**Workspace Selection and Control**
- School Admin selects workspace type per cohort
- Teachers may customize classroom settings if permitted
- System supports predefined layouts with optional tenant branding

**Classroom Features**
- Real-time video/audio with WebRTC
- Dynamic layouts based on selected workspace
- Role-based access enforcement

### 5. Classroom Whiteboard and Shared Boards

**Whiteboard Capabilities**
- Collaborative whiteboard included in all virtual classrooms
- Real-time drawing, text, basic shapes, and annotation tools
- Role-based access:
  - Teachers can enable or disable student interaction
  - View-only or collaborative mode based on teacher’s discretion
- Teachers and students (when permitted) can use tools such as pen, eraser, highlighter, and shape drawing
- Whiteboard updates synced in real-time via Socket.IO

**Whiteboard Session Management**
- Teachers can save and export whiteboard sessions (e.g., as image or PDF)
- Saved whiteboards can be attached to class resources for post-session review
- Multi-page whiteboards supported within a single class session
- Board reset, clear, and undo features available

### 6. Payment and Subscription Management
- Configurable payment settings for cohorts or classes
- Supports payment gateways like Stripe and Paystack
- Payments linked to automatic student account creation and enrollment
- System handles invoicing, receipts, and renewals
- Payment failures, retries, and refund handling included

### 7. Role-Based Access Control (RBAC)
- Strict enforcement of access rights based on user roles and tenant ID
- RBAC applied at API and frontend interface level
- Role and access settings configurable by School Admin within tenant scope

### 8. Virtual Classroom and Real-Time Communication
- Browser-based interactive virtual environment
- Proximity-based video and audio supported via WebRTC
- Real-time position tracking and cohort-specific chat using Socket.IO
- Automatic attendance tracking on room entry and exit
- Teachers and admins control session start, moderation, and end

### 9. Assignments and Grading Workflow

| Step | Description |
|---|---|
| 1 | Teacher creates assignment linked to a cohort |
| 2 | Students submit assignments by the due date |
| 3 | Teacher reviews, provides feedback, and grades submissions |
| 4 | Final grade recorded and shared with the student |
| 5 | Assignment and grade locked after final grading |

- Teachers may permit resubmission before final grading
- Students receive notifications upon feedback and grading
- System tracks assignment status for each student and cohort

### 10. Resource Sharing and Class Materials
- Teachers can upload and share files within cohort groups
- Students can access and download permitted resources
- Resources linked to cohort access permissions

### 11. Reporting and Analytics
- Attendance tracking and exportable attendance reports
- Payment status reports and transaction history
- Assignment submission and grading reports
- School Admins access tenant-specific data analytics
- Super Admins access platform-wide reports and aggregated metrics

### 12. System Audit and Data Security
- Comprehensive audit logs for critical actions and user activities
- JWT authentication with embedded role claims
- Strict enforcement of tenant data isolation
- Secure password hashing and credential management
- Transactional email with delivery tracking and retry logic

### 13. Non-Functional Requirements
- Scalability to support concurrent sessions across multiple tenants
- Page load time under two seconds for core functionalities
- Real-time data sync latency under 500 milliseconds
- Compliance with security standards for authentication and data protection
- GDPR compliance for user data handling
- Automated system backups with tested disaster recovery processes

## Success Metrics
- School onboarding time under thirty minutes
- Payment-to-enrollment conversion rate of at least ninety percent
- RTC uptime at or above ninety-nine percent
- Whiteboard session sync success rate above ninety-eight percent
- Assignment submission compliance rate at or above eighty percent

## Business KPIs
- Active Monthly Users (MAU) monitored per tenant and globally
- Successful cohort creation and session completion rates
- Retention rates per school and platform churn rate
- Payment success rates and monthly revenue growth metrics