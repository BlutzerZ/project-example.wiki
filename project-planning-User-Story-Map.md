# 👥 User Story Map - Bengkel Koding Web V2

## 🎯 Overview

User Story Map menggambarkan journey dan interaksi user dengan sistem dari berbagai perspektif role. Setiap user story mengikuti format: **"As a [role], I want to [action], so that [benefit]"**

---

## 🎓 Student Journey

### 1. Onboarding & Registration

```mermaid
graph LR
    A[Visit Website] --> B[View Homepage]
    B --> C[Browse Courses]
    C --> D[Register Account]
    D --> E[Verify Email]
    E --> F[Login]
    F --> G[Complete Profile]
```

#### User Stories

**US-S01**: Registration

> As a **student**, I want to **register an account using my email or Google**, so that I can **access the learning platform**.

**Acceptance Criteria**:

- ✅ Form validation (email format, password strength)
- ✅ Email verification sent
- ✅ Google OAuth integration
- ✅ reCAPTCHA protection

**US-S02**: Profile Setup

> As a **student**, I want to **complete my profile with NIM and personal info**, so that I can **be properly identified in the system**.

---

### 2. Course Discovery & Enrollment

```mermaid
graph TD
    A[Dashboard] --> B{Browse}
    B -->|View All| C[Course Catalog]
    B -->|Search| D[Search Results]
    B -->|Category| E[Filtered Courses]

    C --> F[Course Detail]
    D --> F
    E --> F

    F --> G{Enroll}
    G -->|Free| H[Enrolled]
    G -->|Token Required| I[Enter Token]
    I --> H
```

#### User Stories

**US-S03**: Browse Courses

> As a **student**, I want to **browse available courses by category**, so that I can **find courses that match my interest**.

**US-S04**: View Course Details

> As a **student**, I want to **view detailed course information (syllabus, instructor, duration)**, so that I can **decide whether to enroll**.

**US-S05**: Enroll in Course

> As a **student**, I want to **enroll in a course**, so that I can **start learning**.

**US-S06**: Learning Path Access

> As a **student**, I want to **activate a learning path using a token**, so that I can **access a structured learning journey**.

---

### 3. Learning Experience

```mermaid
graph TD
    A[My Courses] --> B[Select Course]
    B --> C[View Sessions]
    C --> D[Access Material]
    D --> E[Study Content]
    E --> F{Next Action}

    F -->|Assignment| G[Complete Assignment]
    F -->|Exam| H[Take Exam]
    F -->|Next Session| C

    G --> I[Submit Work]
    H --> J[Submit Answers]
```

#### User Stories

**US-S07**: Access Learning Materials

> As a **student**, I want to **access session materials (text, video, code examples)**, so that I can **learn at my own pace**.

**US-S08**: Complete Assignments

> As a **student**, I want to **submit assignments before the deadline**, so that I can **be evaluated on my understanding**.

**US-S09**: Take Exams

> As a **student**, I want to **take online exams within the time limit**, so that I can **demonstrate my knowledge**.

**US-S10**: Track Progress

> As a **student**, I want to **see my learning progress and grades**, so that I can **monitor my improvement**.

---

### 4. Attendance & Engagement

#### User Stories

**US-S11**: Mark Attendance

> As a **student**, I want to **scan QR code to mark my attendance**, so that my **presence is recorded**.

**US-S12**: View Attendance History

> As a **student**, I want to **view my attendance history**, so that I can **ensure I meet minimum attendance requirements**.

---

### 5. Completion & Certification

#### User Stories

**US-S13**: Earn Certificate

> As a **student**, I want to **receive a digital certificate upon course completion**, so that I can **validate my learning achievement**.

**US-S14**: Verify Certificate

> As a **student**, I want to **share and verify my certificate online**, so that **others can confirm its authenticity**.

---

## 👨‍🏫 Asisten (Teaching Assistant) Journey

### 1. Class Management

```mermaid
graph TD
    A[Login] --> B[Asisten Dashboard]
    B --> C[View Assigned Classes]
    C --> D{Select Class}

    D --> E[View Students]
    D --> F[Manage Sessions]
    D --> G[Review Submissions]
```

#### User Stories

**US-A01**: View Assigned Classes

> As an **asisten**, I want to **see all classes I'm assigned to**, so that I can **manage my responsibilities**.

**US-A02**: View Class Roster

> As an **asisten**, I want to **see the list of enrolled students**, so that I can **know who to assist**.

---

### 2. Grading & Feedback

#### User Stories

**US-A03**: Review Submissions

> As an **asisten**, I want to **review student assignment submissions**, so that I can **provide grades and feedback**.

**US-A04**: Grade Assignments

> As an **asisten**, I want to **assign scores to student work**, so that **students know their performance**.

**US-A05**: Provide Feedback

> As an **asisten**, I want to **write detailed feedback on submissions**, so that **students can improve**.

---

### 3. Attendance Management

#### User Stories

**US-A06**: Generate QR Code

> As an **asisten**, I want to **generate QR codes for attendance**, so that **students can easily check in**.

**US-A07**: Monitor Attendance

> As an **asisten**, I want to **see real-time attendance data**, so that I can **track student participation**.

**US-A08**: Mark Manual Attendance

> As an **asisten**, I want to **manually mark attendance for students**, so that I can **handle special cases**.

---

## 👨‍🎓 Dosen (Lecturer) Journey

### 1. Course Creation & Management

```mermaid
graph TD
    A[Dosen Dashboard] --> B[My Courses]
    B --> C{Action}

    C -->|Create| D[New Course]
    C -->|Edit| E[Update Course]
    C -->|Manage| F[Course Settings]

    D --> G[Add Syllabus]
    G --> H[Create Sessions]
    H --> I[Publish Course]
```

#### User Stories

**US-D01**: Create Course

> As a **dosen**, I want to **create a new course with title, description, and syllabus**, so that **students can enroll and learn**.

**US-D02**: Manage Sessions

> As a **dosen**, I want to **create and organize course sessions**, so that **learning content is structured**.

**US-D03**: Upload Materials

> As a **dosen**, I want to **upload learning materials (documents, videos, code)**, so that **students have resources to study**.

---

### 2. Class Administration

#### User Stories

**US-D04**: Create Class

> As a **dosen**, I want to **create a class for a specific semester**, so that **students can enroll in that period**.

**US-D05**: Assign Assistant

> As a **dosen**, I want to **assign an asisten to help manage the class**, so that **workload is distributed**.

**US-D06**: Set Class Schedule

> As a **dosen**, I want to **set meeting dates and times**, so that **students know when to attend**.

---

### 3. Assessment Creation

#### User Stories

**US-D07**: Create Assignments

> As a **dosen**, I want to **create assignments with instructions and deadlines**, so that **students can practice their skills**.

**US-D08**: Create Exams

> As a **dosen**, I want to **create online exams with time limits**, so that I can **assess student understanding**.

**US-D09**: Set Grading Criteria

> As a **dosen**, I want to **define grading rubrics**, so that **evaluation is consistent and fair**.

---

### 4. Student Monitoring

#### User Stories

**US-D10**: View Student Progress

> As a **dosen**, I want to **see individual student progress**, so that I can **identify who needs help**.

**US-D11**: Generate Reports

> As a **dosen**, I want to **generate class performance reports**, so that I can **analyze teaching effectiveness**.

**US-D12**: Issue Certificates

> As a **dosen**, I want to **approve and issue certificates to qualifying students**, so that they can **receive recognition**.

---

## ⚙️ Admin Journey

### 1. Content Management

```mermaid
graph TD
    A[Admin Dashboard] --> B{Manage}

    B --> C[Courses]
    B --> D[Learning Paths]
    B --> E[Categories]
    B --> F[FAQs]

    C --> G[CRUD Operations]
    D --> G
    E --> G
    F --> G
```

#### User Stories

**US-AD01**: Manage Courses

> As an **admin**, I want to **create, edit, and delete courses**, so that the **course catalog is up-to-date**.

**US-AD02**: Manage Learning Paths

> As an **admin**, I want to **create learning paths with multiple courses**, so that **students have structured learning journeys**.

**US-AD03**: Generate Tokens

> As an **admin**, I want to **generate access tokens for learning paths**, so that **enrollment can be controlled**.

**US-AD04**: Manage Categories

> As an **admin**, I want to **organize courses into categories**, so that **students can easily find relevant content**.

---

### 2. User Management

#### User Stories

**US-AD05**: View All Users

> As an **admin**, I want to **see all registered users**, so that I can **manage the user base**.

**US-AD06**: Manage User Roles

> As an **admin**, I want to **assign and change user roles**, so that **permissions are properly set**.

**US-AD07**: Handle Feedback

> As an **admin**, I want to **read and respond to user feedback**, so that I can **improve the platform**.

---

### 3. Analytics & Reporting

#### User Stories

**US-AD08**: View Analytics

> As an **admin**, I want to **see platform usage statistics**, so that I can **understand user behavior**.

**US-AD09**: Generate Reports

> As an **admin**, I want to **generate enrollment and completion reports**, so that I can **track platform success**.

---

## 🔐 Super Admin Journey

### 1. System Administration

#### User Stories

**US-SA01**: Full User Management

> As a **super admin**, I want to **create, edit, and delete any user account**, so that I can **maintain system integrity**.

**US-SA02**: System Configuration

> As a **super admin**, I want to **configure system settings and parameters**, so that the **platform operates optimally**.

**US-SA03**: Access Control

> As a **super admin**, I want to **manage role permissions**, so that **security is maintained**.

**US-SA04**: Audit Logs

> As a **super admin**, I want to **view activity logs of all users**, so that I can **monitor system usage and security**.

---

## 🔄 Common User Flows

### Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant A as Auth API
    participant D as Database

    U->>F: Enter credentials
    F->>A: POST /api/v1/auth/login
    A->>D: Validate credentials
    D-->>A: User data
    A-->>F: JWT token + role
    F->>F: Store in cookies
    F->>F: Redirect to dashboard
    F-->>U: Show dashboard
```

### Assignment Submission Flow

```mermaid
sequenceDiagram
    participant S as Student
    participant F as Frontend
    participant A as API
    participant D as Database

    S->>F: Upload assignment
    F->>A: POST /api/v1/submissions
    A->>D: Store submission
    D-->>A: Success
    A-->>F: Submission ID
    F-->>S: Success notification

    Note over S,D: Later...

    S->>F: Check grade
    F->>A: GET /api/v1/submissions/:id
    A->>D: Fetch submission with grade
    D-->>A: Submission data
    A-->>F: Grade + feedback
    F-->>S: Display grade
```

---

## 📊 Priority Matrix

| User Story                | Priority | Complexity | MVP |
| ------------------------- | -------- | ---------- | --- |
| US-S01: Registration      | High     | Medium     | ✅  |
| US-S03: Browse Courses    | High     | Low        | ✅  |
| US-S05: Enroll            | High     | Medium     | ✅  |
| US-S07: Access Materials  | High     | Medium     | ✅  |
| US-S08: Submit Assignment | High     | High       | ✅  |
| US-S11: QR Attendance     | Medium   | Medium     | ✅  |
| US-S13: Certificate       | Medium   | High       | ✅  |
| US-D01: Create Course     | High     | High       | ✅  |
| US-D07: Create Assignment | High     | High       | ✅  |
| US-A03: Review Submission | High     | Medium     | ✅  |
| US-AD02: Learning Path    | Medium   | High       | ✅  |

---

## ✅ Story Implementation Checklist

For each user story:

- [ ] Acceptance criteria defined
- [ ] UI/UX mockup created
- [ ] API endpoints designed
- [ ] Database schema updated
- [ ] Frontend components built
- [ ] Backend logic implemented
- [ ] Testing completed
- [ ] Documentation updated

---

[← Back: UI/UX Standards](development-guide-UI-UX-Standards.md) | [Next: Requirement Specification →](Requirement-Specification.md)
