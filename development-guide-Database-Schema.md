# 🗄️ Database Schema - Bengkel Koding Web V2

## 📊 Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ ENROLLMENT : enrolls
    USER ||--o{ SUBMISSION : submits
    USER ||--o{ ATTENDANCE : attends
    USER ||--o{ ACTIVITY_LOG : logs
    USER }o--|| ROLE : has

    COURSE ||--o{ CLASS : contains
    COURSE ||--o{ ENROLLMENT : has
    COURSE }o--|| CATEGORY : belongs_to

    CLASS ||--o{ SESSION : has
    CLASS ||--o{ ATTENDANCE : tracks
    CLASS }o--|| USER : taught_by
    CLASS }o--|| USER : assisted_by

    SESSION ||--o{ ASSIGNMENT : contains
    SESSION ||--o{ EXAM : contains

    ASSIGNMENT ||--o{ SUBMISSION : has
    EXAM ||--o{ EXAM_RESULT : has

    LEARNING_PATH ||--o{ LEARNING_PATH_ITEM : contains
    LEARNING_PATH ||--o{ TOKEN : has
    LEARNING_PATH_ITEM }o--|| COURSE : references

    USER ||--o{ CERTIFICATE : earns
    COURSE ||--o{ CERTIFICATE : issues

    USER {
        int id PK
        string email UK
        string name
        string nim_nidn
        string role
        string avatar
        datetime created_at
        datetime updated_at
    }

    ROLE {
        int id PK
        string name UK
        string description
    }

    COURSE {
        int id PK
        string title
        string slug UK
        text description
        string thumbnail
        int category_id FK
        int instructor_id FK
        string level
        int duration
        boolean is_published
        datetime created_at
        datetime updated_at
    }

    CATEGORY {
        int id PK
        string name UK
        string slug UK
        text description
    }

    CLASS {
        int id PK
        string name
        int course_id FK
        int instructor_id FK
        int assistant_id FK
        date start_date
        date end_date
        string status
        int max_students
        datetime created_at
        datetime updated_at
    }

    SESSION {
        int id PK
        int class_id FK
        string title
        int session_number
        text description
        text content
        date session_date
        time start_time
        time end_time
        string meeting_link
        datetime created_at
        datetime updated_at
    }

    ENROLLMENT {
        int id PK
        int user_id FK
        int course_id FK
        int class_id FK
        string status
        float progress
        datetime enrolled_at
        datetime completed_at
    }

    ASSIGNMENT {
        int id PK
        int session_id FK
        string title
        text description
        text instruction
        datetime deadline
        int max_score
        string type
        boolean is_published
        datetime created_at
        datetime updated_at
    }

    SUBMISSION {
        int id PK
        int assignment_id FK
        int student_id FK
        text content
        string file_url
        float score
        text feedback
        datetime submitted_at
        datetime graded_at
        int graded_by FK
    }

    EXAM {
        int id PK
        int session_id FK
        string title
        text description
        datetime start_time
        datetime end_time
        int duration
        int max_score
        boolean is_published
    }

    EXAM_RESULT {
        int id PK
        int exam_id FK
        int student_id FK
        float score
        text answers
        datetime started_at
        datetime submitted_at
    }

    ATTENDANCE {
        int id PK
        int class_id FK
        int session_id FK
        int student_id FK
        string status
        datetime check_in_time
        string qr_code
        string notes
        datetime created_at
    }

    LEARNING_PATH {
        int id PK
        string title
        string slug UK
        text description
        string thumbnail
        int level
        int estimated_duration
        boolean is_published
        datetime created_at
        datetime updated_at
    }

    LEARNING_PATH_ITEM {
        int id PK
        int learning_path_id FK
        int course_id FK
        int sequence
        boolean is_required
        datetime created_at
    }

    TOKEN {
        int id PK
        string code UK
        int learning_path_id FK
        int max_usage
        int used_count
        datetime valid_from
        datetime valid_until
        boolean is_active
        datetime created_at
    }

    CERTIFICATE {
        int id PK
        int user_id FK
        int course_id FK
        string certificate_number UK
        string certificate_url
        datetime issued_at
        datetime verified_at
    }

    ACTIVITY_LOG {
        int id PK
        int user_id FK
        string action
        string entity_type
        int entity_id
        text description
        string ip_address
        datetime created_at
    }
```

---

## 📋 Table Descriptions

### 👤 User Management

#### **USER**

Primary user table storing all user types (student, asisten, dosen, admin, superadmin).

**Key Fields**:

- `id`: Primary key
- `email`: Unique identifier for login
- `nim_nidn`: Student/Staff ID number
- `role`: User role (enum: student, asisten, dosen, admin, superadmin)
- `avatar`: Profile picture URL

**Relationships**:

- One user can enroll in many courses
- One user can submit many assignments
- One user can earn many certificates
- One user (instructor) can teach many classes

---

#### **ROLE**

Role definition and permissions.

**Key Fields**:

- `id`: Primary key
- `name`: Role name (student, asisten, dosen, admin, superadmin)
- `description`: Role description

---

### 📚 Course Management

#### **COURSE**

Core table for course information.

**Key Fields**:

- `id`: Primary key
- `title`: Course title
- `slug`: URL-friendly identifier
- `category_id`: Foreign key to CATEGORY
- `instructor_id`: Foreign key to USER (instructor)
- `level`: Difficulty level (beginner, intermediate, advanced)
- `is_published`: Publication status

**Relationships**:

- Belongs to one category
- Has one instructor
- Has many classes
- Has many enrollments
- Part of many learning paths

---

#### **CATEGORY**

Course categorization.

**Key Fields**:

- `id`: Primary key
- `name`: Category name (Web Development, Mobile, etc.)
- `slug`: URL-friendly identifier

---

#### **CLASS**

Specific class instances of courses.

**Key Fields**:

- `id`: Primary key
- `course_id`: Foreign key to COURSE
- `instructor_id`: Foreign key to USER (lecturer)
- `assistant_id`: Foreign key to USER (assistant)
- `start_date`, `end_date`: Class duration
- `status`: Class status (active, completed, cancelled)
- `max_students`: Maximum enrollment capacity

**Relationships**:

- Belongs to one course
- Has one instructor and one assistant
- Has many sessions
- Has many enrollments

---

### 📖 Session & Content

#### **SESSION**

Individual class meetings/sessions.

**Key Fields**:

- `id`: Primary key
- `class_id`: Foreign key to CLASS
- `session_number`: Sequential session number
- `session_date`: Scheduled date
- `start_time`, `end_time`: Session duration
- `meeting_link`: Online meeting URL
- `content`: Session material (Markdown)

**Relationships**:

- Belongs to one class
- Has many assignments
- Has many exams
- Tracked by attendance records

---

### ✍️ Assignment & Submission

#### **ASSIGNMENT**

Homework and project assignments.

**Key Fields**:

- `id`: Primary key
- `session_id`: Foreign key to SESSION
- `type`: Assignment type (homework, project, quiz)
- `deadline`: Submission deadline
- `max_score`: Maximum achievable score

**Relationships**:

- Belongs to one session
- Has many submissions

---

#### **SUBMISSION**

Student assignment submissions.

**Key Fields**:

- `id`: Primary key
- `assignment_id`: Foreign key to ASSIGNMENT
- `student_id`: Foreign key to USER
- `file_url`: Uploaded file location
- `score`: Given score
- `feedback`: Instructor feedback
- `graded_by`: Foreign key to USER (grader)

**Relationships**:

- Belongs to one assignment
- Belongs to one student
- Graded by one instructor/assistant

---

### 📝 Exam & Results

#### **EXAM**

Examinations/quizzes.

**Key Fields**:

- `id`: Primary key
- `session_id`: Foreign key to SESSION
- `start_time`, `end_time`: Exam availability window
- `duration`: Time limit in minutes

**Relationships**:

- Belongs to one session
- Has many exam results

---

#### **EXAM_RESULT**

Student exam results.

**Key Fields**:

- `id`: Primary key
- `exam_id`: Foreign key to EXAM
- `student_id`: Foreign key to USER
- `answers`: JSON/Text of student answers
- `score`: Final score

---

### 📋 Enrollment & Progress

#### **ENROLLMENT**

Student course/class enrollment tracking.

**Key Fields**:

- `id`: Primary key
- `user_id`: Foreign key to USER
- `course_id`: Foreign key to COURSE
- `class_id`: Foreign key to CLASS
- `status`: Enrollment status (active, completed, dropped)
- `progress`: Completion percentage (0-100)

**Relationships**:

- Belongs to one user
- Belongs to one course
- Belongs to one class

---

### 📅 Attendance

#### **ATTENDANCE**

Attendance/presence tracking.

**Key Fields**:

- `id`: Primary key
- `class_id`: Foreign key to CLASS
- `session_id`: Foreign key to SESSION
- `student_id`: Foreign key to USER
- `status`: Attendance status (present, absent, late, excused)
- `check_in_time`: Actual check-in time
- `qr_code`: QR code for verification

**Relationships**:

- Belongs to one class
- Belongs to one session
- Belongs to one student

---

### 🛤️ Learning Path

#### **LEARNING_PATH**

Curated learning journey.

**Key Fields**:

- `id`: Primary key
- `title`: Learning path title
- `slug`: URL-friendly identifier
- `level`: Difficulty level
- `estimated_duration`: Total estimated hours

**Relationships**:

- Has many learning path items
- Has many access tokens

---

#### **LEARNING_PATH_ITEM**

Courses within a learning path.

**Key Fields**:

- `id`: Primary key
- `learning_path_id`: Foreign key to LEARNING_PATH
- `course_id`: Foreign key to COURSE
- `sequence`: Order in the path
- `is_required`: Whether course is mandatory

---

#### **TOKEN**

Access tokens for learning paths.

**Key Fields**:

- `id`: Primary key
- `code`: Unique token code
- `learning_path_id`: Foreign key to LEARNING_PATH
- `max_usage`: Maximum number of redemptions
- `used_count`: Current usage count
- `valid_from`, `valid_until`: Token validity period

---

### 🎓 Certificate

#### **CERTIFICATE**

Digital certificates for course completion.

**Key Fields**:

- `id`: Primary key
- `user_id`: Foreign key to USER
- `course_id`: Foreign key to COURSE
- `certificate_number`: Unique certificate number
- `certificate_url`: PDF/Image URL
- `issued_at`: Issue date

**Relationships**:

- Belongs to one user
- Belongs to one course

---

### 📊 Activity Logs

#### **ACTIVITY_LOG**

User activity tracking for audit trail.

**Key Fields**:

- `id`: Primary key
- `user_id`: Foreign key to USER
- `action`: Action type (create, update, delete, view)
- `entity_type`: Entity affected (course, class, assignment)
- `entity_id`: ID of affected entity
- `ip_address`: User's IP address

---

## 🔑 Key Indexes

```sql
-- Performance indexes
CREATE INDEX idx_user_email ON USER(email);
CREATE INDEX idx_user_role ON USER(role);
CREATE INDEX idx_course_slug ON COURSE(slug);
CREATE INDEX idx_enrollment_user ON ENROLLMENT(user_id);
CREATE INDEX idx_submission_student ON SUBMISSION(student_id);
CREATE INDEX idx_attendance_student ON ATTENDANCE(student_id);
CREATE INDEX idx_certificate_number ON CERTIFICATE(certificate_number);
```

---

## 🔒 Data Integrity Rules

### Constraints

1. **UNIQUE**: email, slug, certificate_number
2. **NOT NULL**: All primary keys, user email, course title
3. **CHECK**:
   - `enrollment.progress` BETWEEN 0 AND 100
   - `assignment.max_score` > 0
   - `token.used_count` <= `token.max_usage`

### Cascading

- **ON DELETE CASCADE**: Submissions when Assignment deleted
- **ON DELETE RESTRICT**: Classes when Course has active enrollments
- **ON UPDATE CASCADE**: All foreign key updates

---

## 📈 Common Queries

### Get Student Progress

```sql
SELECT
  u.name,
  c.title,
  e.progress,
  e.status
FROM ENROLLMENT e
JOIN USER u ON e.user_id = u.id
JOIN COURSE c ON e.course_id = c.id
WHERE u.id = ?;
```

### Get Class Attendance Rate

```sql
SELECT
  c.name,
  COUNT(CASE WHEN a.status = 'present' THEN 1 END) * 100.0 / COUNT(*) as attendance_rate
FROM ATTENDANCE a
JOIN CLASS c ON a.class_id = c.id
WHERE c.id = ?
GROUP BY c.id;
```

---

[← Back: Technical Architectures](getting-started-Technical-Architectures.md) | [Next: Coding Standards →](development-guide-Django-HTMX-Coding-Standards.md)
