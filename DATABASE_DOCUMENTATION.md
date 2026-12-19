# CareerCompass — Relational Database Architecture & MySQL 8 Documentation

This document provides a comprehensive technical reference for the relational database schema, Third Normal Form (3NF) normalization, JDBC persistence layer, data integrity rules, and automated migration engine of **CareerCompass**.

---

## 1. Architectural Overview

CareerCompass utilizes an enterprise-grade relational database architecture implemented on **MySQL 8.0+** using the **InnoDB** storage engine with `utf8mb4` character encoding. The system is designed to provide complete referential integrity, strong normalization, zero SQL injection vulnerability, and cold-restart persistence.

```mermaid
erDiagram
    users ||--o| student_profiles : "1 to 1"
    users ||--o| mentor_profiles : "1 to 1"
    users ||--o| admin_profiles : "1 to 1"
    users ||--o{ audit_logs : "actor"
    users ||--o{ mentor_mentee_assignments : "mentor / mentee"
    student_profiles ||--o{ student_skills : "has"
    student_profiles ||--o{ student_interests : "has"
    skills ||--o{ student_skills : "referenced by"
    interests ||--o{ student_interests : "referenced by"
    career_pathways ||--o{ career_required_skills : "requires"
    career_pathways ||--o{ career_interests : "aligns with"
    skills ||--o{ career_required_skills : "referenced by"
    interests ||--o{ career_interests : "referenced by"
    courses ||--o{ course_skills : "teaches"
    skills ||--o{ course_skills : "referenced by"
    users ||--o{ enrollments : "student enrolls"
    courses ||--o{ enrollments : "course enrolled"
    internships ||--o{ internship_required_skills : "demands"
    skills ||--o{ internship_required_skills : "referenced by"
    users ||--o{ internship_applications : "student applies"
    internships ||--o{ internship_applications : "internship target"
    users ||--o{ feedback : "mentor gives / student receives"
    feedback ||--o{ feedback_action_items : "contains"
    users ||--o{ development_plans : "mentor creates / student owns"
    development_plans ||--o{ development_plan_milestones : "contains"
```

---

## 2. Relational Schema Specification (23 Tables)

The database schema is partitioned into 10 logical modules comprising **23 normalized relational tables**:

### Module 1: Schema Governance (1 Table)
- **`schema_version`**: Tracks applied migration scripts.
  - `version` (INT, PRIMARY KEY): Incremental version number (1, 2, ...).
  - `script_name` (VARCHAR(150), NOT NULL): Migration filename.
  - `applied_at` (TIMESTAMP): Execution timestamp.

### Module 2: Core User & Role Hierarchy (4 Tables)
- **`users`**: Master user authentication and identity table.
  - `id` (INT AUTO_INCREMENT, PRIMARY KEY): Unique surrogate user identifier.
  - `full_name` (VARCHAR(120), NOT NULL): User's legal name.
  - `email` (VARCHAR(120) UNIQUE, NOT NULL): Normalized lowercase email address.
  - `role` (ENUM('STUDENT', 'MENTOR', 'ADMIN'), NOT NULL): Authorization role.
  - `password_hash` (CHAR(64), NOT NULL): PBKDF2-HMAC-SHA256 hex digest.
  - `password_salt` (CHAR(32), NOT NULL): Cryptographically secure 16-byte random hex salt.
  - `active` (BOOLEAN DEFAULT TRUE): Account status flag.
  - `avatar_path` (VARCHAR(255)): Relative classpath or filesystem path to avatar image.
- **`student_profiles`**: 1-to-1 extension table for student-specific attributes.
  - `user_id` (INT PRIMARY KEY, FK $\to$ `users.id` ON DELETE CASCADE): Parent user ID.
  - `branch` (VARCHAR(100), NOT NULL): Degree specialization.
  - `year` (INT NOT NULL DEFAULT 1): Year of study (1 to 4).
  - `cgpa` (DECIMAL(4, 2) NOT NULL DEFAULT 0.00): Cumulative grade point average (0.00 to 10.00).
  - `career_preference` (VARCHAR(100)): Student's chosen target career pathway.
- **`mentor_profiles`**: 1-to-1 extension table for mentor-specific attributes.
  - `user_id` (INT PRIMARY KEY, FK $\to$ `users.id` ON DELETE CASCADE): Parent user ID.
  - `expertise` (VARCHAR(150), NOT NULL): Professional specialization.
  - `years_of_experience` (INT NOT NULL DEFAULT 0): Verified industry experience.
- **`admin_profiles`**: 1-to-1 extension table for administrator metadata.
  - `user_id` (INT PRIMARY KEY, FK $\to$ `users.id` ON DELETE CASCADE): Parent user ID.
  - `department` (VARCHAR(100), NOT NULL): Administrative unit.

### Module 3: Master Taxonomy & Normalization (2 Tables)
- **`skills`**: Normalized dictionary of technical and professional skills.
  - `id` (INT AUTO_INCREMENT, PRIMARY KEY): Unique skill ID.
  - `name` (VARCHAR(100) UNIQUE, NOT NULL): Skill name (e.g., "Python", "SQL").
  - `category` (VARCHAR(50) NOT NULL): Domain category.
- **`interests`**: Normalized dictionary of career interests and domain tags.
  - `id` (INT AUTO_INCREMENT, PRIMARY KEY): Unique interest ID.
  - `name` (VARCHAR(100) UNIQUE, NOT NULL): Interest keyword.

### Module 4: Student Skills & Interests (2 Tables)
- **`student_skills`**: Associative table modeling student competency levels in 3NF.
  - `student_id` (INT, FK $\to$ `users.id` ON DELETE CASCADE).
  - `skill_id` (INT, FK $\to$ `skills.id` ON DELETE CASCADE).
  - `proficiency` (INT NOT NULL DEFAULT 0): Skill rating (0 to 100).
  - `PRIMARY KEY (student_id, skill_id)`.
- **`student_interests`**: Associative table linking students with domain interests.
  - `student_id` (INT, FK $\to$ `users.id` ON DELETE CASCADE).
  - `interest_id` (INT, FK $\to$ `interests.id` ON DELETE CASCADE).
  - `PRIMARY KEY (student_id, interest_id)`.

### Module 5: Career Pathways & Alignment (3 Tables)
- **`career_pathways`**: Comprehensive catalog of occupational pathways.
  - `id` (VARCHAR(50), PRIMARY KEY): Canonical pathway code (e.g., "C01", "C02").
  - `title` (VARCHAR(100), NOT NULL): Occupational title.
  - `category` (VARCHAR(50), NOT NULL): High-level domain.
  - `industry` (VARCHAR(100), NOT NULL): Target industry sector.
  - `description` (TEXT, NOT NULL): Comprehensive job description.
  - `salary_range` (VARCHAR(50), NOT NULL): Industry compensation bracket.
  - `demand` (VARCHAR(50), NOT NULL): Market outlook (`VERY_HIGH`, `HIGH`, `STEADY`).
  - `education` (VARCHAR(200), NOT NULL): Recommended degree prerequisites.
  - `min_cgpa` (DECIMAL(4, 2) NOT NULL DEFAULT 0.00): Minimum academic threshold.
- **`career_required_skills`**: Associative table mapping skills required by each career.
  - `career_id` (VARCHAR(50), FK $\to$ `career_pathways.id` ON DELETE CASCADE).
  - `skill_id` (INT, FK $\to$ `skills.id` ON DELETE CASCADE).
  - `PRIMARY KEY (career_id, skill_id)`.
- **`career_interests`**: Associative table mapping keyword affinities to careers.
  - `career_id` (VARCHAR(50), FK $\to$ `career_pathways.id` ON DELETE CASCADE).
  - `interest_id` (INT, FK $\to$ `interests.id` ON DELETE CASCADE).
  - `PRIMARY KEY (career_id, interest_id)`.

### Module 6: Course Management & Progress Tracking (3 Tables)
- **`courses`**: Catalog of curriculum and online remedial course offerings.
  - `id` (VARCHAR(50), PRIMARY KEY): Course code (e.g., "CRS-101").
  - `title` (VARCHAR(150), NOT NULL): Course title.
  - `provider` (VARCHAR(100), NOT NULL): Institution/platform.
  - `category` (VARCHAR(50), NOT NULL): Knowledge domain.
  - `difficulty` (VARCHAR(50), NOT NULL): Difficulty level (`BEGINNER`, `INTERMEDIATE`, `ADVANCED`).
  - `duration_hours` (INT NOT NULL DEFAULT 0): Estimated workload.
  - `description` (TEXT, NOT NULL): Detailed syllabus overview.
- **`course_skills`**: Associative table mapping skills taught by courses.
  - `course_id` (VARCHAR(50), FK $\to$ `courses.id` ON DELETE CASCADE).
  - `skill_id` (INT, FK $\to$ `skills.id` ON DELETE CASCADE).
  - `PRIMARY KEY (course_id, skill_id)`.
- **`enrollments`**: Student course registration and completion tracking.
  - `id` (INT AUTO_INCREMENT, PRIMARY KEY): Unique enrollment transaction ID.
  - `student_id` (INT, FK $\to$ `users.id` ON DELETE CASCADE).
  - `course_id` (VARCHAR(50), FK $\to$ `courses.id` ON DELETE CASCADE).
  - `progress` (INT NOT NULL DEFAULT 0): Progress percentage (0 to 100).
  - `completed` (BOOLEAN DEFAULT FALSE): Completion flag.
  - `UNIQUE KEY uk_student_course (student_id, course_id)`.

### Module 7: Internship Opportunities & Applications (3 Tables)
- **`internships`**: Catalog of verified industrial internship listings.
  - `id` (VARCHAR(50), PRIMARY KEY): Internship code (e.g., "INT-201").
  - `company` (VARCHAR(100), NOT NULL): Hiring organization.
  - `role` (VARCHAR(100), NOT NULL): Job position title.
  - `location` (VARCHAR(100), NOT NULL): Geographic location.
  - `work_type` (VARCHAR(50), NOT NULL): Arrangement (`REMOTE`, `HYBRID`, `ON_SITE`).
  - `stipend` (VARCHAR(50), NOT NULL): Monthly compensation.
  - `deadline` (VARCHAR(50), NOT NULL): Application closing date.
  - `min_cgpa` (DECIMAL(4, 2) NOT NULL DEFAULT 0.00): Minimum CGPA threshold.
  - `description` (TEXT, NOT NULL): Job description.
- **`internship_required_skills`**: Associative table mapping skills required by internships.
  - `internship_id` (VARCHAR(50), FK $\to$ `internships.id` ON DELETE CASCADE).
  - `skill_id` (INT, FK $\to$ `skills.id` ON DELETE CASCADE).
  - `PRIMARY KEY (internship_id, skill_id)`.
- **`internship_applications`**: Student internship application state tracking.
  - `id` (INT AUTO_INCREMENT, PRIMARY KEY): Unique application ID.
  - `student_id` (INT, FK $\to$ `users.id` ON DELETE CASCADE).
  - `internship_id` (VARCHAR(50), FK $\to$ `internships.id` ON DELETE CASCADE).
  - `status` (VARCHAR(50) NOT NULL DEFAULT 'APPLIED'): State machine status.
  - `UNIQUE KEY uk_student_internship (student_id, internship_id)`.

### Module 8: Mentorship & Cohort Governance (1 Table)
- **`mentor_mentee_assignments`**: Maps assigned relationships between mentors and students.
  - `mentor_id` (INT, FK $\to$ `users.id` ON DELETE CASCADE).
  - `student_id` (INT, FK $\to$ `users.id` ON DELETE CASCADE).
  - `assigned_at` (TIMESTAMP DEFAULT CURRENT_TIMESTAMP).
  - `PRIMARY KEY (mentor_id, student_id)`.

### Module 9: Formative Guidance & Development Plans (3 Tables)
- **`feedback`**: Formal evaluation notes submitted by mentors for mentees.
  - `id` (VARCHAR(50), PRIMARY KEY): Canonical feedback ID (e.g., "FB-101").
  - `mentor_id` (INT, FK $\to$ `users.id` ON DELETE CASCADE).
  - `student_id` (INT, FK $\to$ `users.id` ON DELETE CASCADE).
  - `category` (VARCHAR(100), NOT NULL): Review category.
  - `rating` (INT NOT NULL): Numeric score (1 to 5 stars).
  - `comments` (TEXT, NOT NULL): Qualitative guidance text.
  - `created_at` (TIMESTAMP DEFAULT CURRENT_TIMESTAMP).
- **`feedback_action_items`**: Atomic actionable steps attached to feedback notes in 3NF.
  - `id` (INT AUTO_INCREMENT, PRIMARY KEY): Surrogate action item ID.
  - `feedback_id` (VARCHAR(50), FK $\to$ `feedback.id` ON DELETE CASCADE).
  - `item_order` (INT NOT NULL DEFAULT 1): Step sequence order.
  - `action_text` (VARCHAR(255), NOT NULL): Recommended action item.
- **`development_plans`**: Long-term career milestone plans formulated by mentors.
  - `id` (VARCHAR(50), PRIMARY KEY): Plan ID (e.g., "DEV-101").
  - `student_id` (INT, FK $\to$ `users.id` ON DELETE CASCADE).
  - `mentor_id` (INT, FK $\to$ `users.id` ON DELETE CASCADE).
  - `title` (VARCHAR(150), NOT NULL): Roadmap title.
  - `target_career` (VARCHAR(100), NOT NULL): Target role.
  - `target_deadline` (VARCHAR(50), NOT NULL): Completion target.
  - `progress` (INT NOT NULL DEFAULT 0): Milestone progress (0 to 100).
  - `status` (VARCHAR(50) NOT NULL DEFAULT 'IN_PROGRESS'): Plan status.
  - `created_at` (TIMESTAMP DEFAULT CURRENT_TIMESTAMP).
- **`development_plan_milestones`**: Sequential roadmap milestones in 3NF.
  - `id` (INT AUTO_INCREMENT, PRIMARY KEY): Surrogate milestone ID.
  - `plan_id` (VARCHAR(50), FK $\to$ `development_plans.id` ON DELETE CASCADE).
  - `milestone_order` (INT NOT NULL DEFAULT 1): Sequence order.
  - `milestone_text` (VARCHAR(255), NOT NULL): Milestone description.

### Module 10: Security Audit Logging (1 Table)
- **`audit_logs`**: Chronological security audit trail recording administrative and system actions.
  - `id` (INT AUTO_INCREMENT, PRIMARY KEY): Audit event sequence ID.
  - `actor_email` (VARCHAR(120), NOT NULL): User or system identity initiating action.
  - `action` (VARCHAR(100), NOT NULL): Event code (`CREATE_USER`, `DELETE_CAREER`, etc.).
  - `target_type` (VARCHAR(50), NOT NULL): Target entity type (`USER`, `CAREER`, `COURSE`, `INTERNSHIP`).
  - `target_id` (VARCHAR(100), NOT NULL): Key of target entity.
  - `details` (TEXT): Audit event payload and metadata.
  - `timestamp` (TIMESTAMP DEFAULT CURRENT_TIMESTAMP): Event occurrence time.

---

## 3. Database Normalization (3NF Justification)

The database strictly adheres to **Third Normal Form (3NF)**:

1. **First Normal Form (1NF)**:
   - Every column contains atomic (indivisible) values. Multivalued attributes (such as skills, keywords, action items, and milestones) are never stored as comma-separated text; they are normalized into separate child tables (`student_skills`, `course_skills`, `feedback_action_items`, `development_plan_milestones`).
   - Every table has a well-defined primary key.

2. **Second Normal Form (2NF)**:
   - All non-key attributes are fully functionally dependent on the entire primary key. In associative tables with composite primary keys (`PRIMARY KEY (student_id, skill_id)`), attributes like `proficiency` depend on both `student_id` and `skill_id`.

3. **Third Normal Form (3NF)**:
   - There are no transitive dependencies: non-key attributes depend solely on the primary key, and not on other non-key attributes. For example, user contact information is stored only once in `users`, and role extension tables reference `users.id` without duplicating user names or email addresses.

---

## 4. Migration Engine & Automation

CareerCompass includes a lightweight, fully automated database migration runner implemented in `com.careercompass.service.DatabaseMigrationService`.

### Migration Strategy
- Migration scripts are placed on the classpath under `/db/migration/`:
  - `V1__init_schema.sql`: Creates all 23 database tables, indexes, constraints, and foreign keys idempotently using `CREATE TABLE IF NOT EXISTS`.
  - `V2__seed_demo_data.sql`: Seeds reference skills, interests, careers, courses, internships, demo user accounts, and relationships using `INSERT IGNORE INTO`.
- When the application starts:
  1. `DatabaseMigrationService.migrate()` establishes a connection to MySQL.
  2. It ensures the `schema_version` tracking table exists.
  3. It queries `schema_version` to check which script versions have already been executed.
  4. It applies unexecuted scripts in numerical order inside database transactions.
  5. It parses scripts character-by-character to correctly handle multiline statements, single quotes, escaped characters, and inline comments.
  6. Upon successful execution of each script, it commits the transaction and inserts a record into `schema_version`.

---

## 5. Security & Credential Protection

### A. Zero Credential Exposure
- MySQL connection credentials are **never hardcoded** in Java source code.
- Credentials are read at runtime by `com.careercompass.config.DatabaseConfig` using the following precedence:
  1. **System Environment Variables**: `CAREERCOMPASS_DB_URL`, `CAREERCOMPASS_DB_USER`, `CAREERCOMPASS_DB_PASSWORD`.
  2. **External Configuration File**: `CareerCompass/db.properties` (or `../db.properties`).
  3. **Classpath Default Settings**: Fallback defaults.
- `db.properties` is listed in `.gitignore` and is explicitly stripped when building submission ZIP archives (`CareerCompass_FINAL_v1.0.zip`).
- A clean template `db.properties.example` is provided for new developer setups.

### B. PBKDF2 Password Cryptography
- Passwords are never stored in plaintext or with legacy hash algorithms (MD5, SHA-1).
- The application uses `PBKDF2WithHmacSHA256`:
  - 65,536 hash iterations.
  - Unique 16-byte cryptographically secure random salt generated via `java.security.SecureRandom`.
  - Hash comparisons use `MessageDigest.isEqual` to prevent side-channel timing attacks.

---

## 6. How to Set Up and Verify MySQL 8 Locally

### Step 1: Create the Database
In MySQL Workbench or the MySQL Command-Line Client, execute:
```sql
CREATE DATABASE IF NOT EXISTS careercompass CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### Step 2: Configure Credentials
Create `CareerCompass/db.properties` (or set environment variables) with your MySQL credentials:
```properties
careercompass.db.url=jdbc:mysql://localhost:3306/careercompass?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC&characterEncoding=UTF-8&allowMultiQueries=true
careercompass.db.user=root
careercompass.db.password=YOUR_PASSWORD_HERE
```

### Step 3: Run the Application or Test Suite
Launch the application:
```powershell
mvn -f CareerCompass/pom.xml compile exec:java -Dexec.mainClass="com.careercompass.app.Main"
```
Or execute the automated test suite:
```powershell
mvn -f CareerCompass/pom.xml test
```
The migration engine automatically creates all 23 tables and provisions demo accounts seamlessly!
