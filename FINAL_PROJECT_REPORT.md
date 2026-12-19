# CareerCompass — Final Project Report
## A One-Stop Personalized Career & Education Advisory Desktop System

**Academic Project Report**  
**Technology:** Java 21 · Swing · FlatLaf · MySQL 8 · JDBC · Maven · JUnit 5  
**Submission Version:** Final v1.0  

---

## Abstract

Higher education students frequently struggle to transition from academic coursework to professional careers due to fragmented advisement systems, lack of visibility into requisite industry competencies, and opaque qualification criteria for internships. **CareerCompass** is an enterprise-grade desktop software application designed and implemented in **Java 21** using **Swing**, **FlatLaf**, and **MySQL 8**. It serves as an integrated, intelligent advisory ecosystem connecting Students, Faculty Mentors, and Academic Administrators.

The application features a normalized 23-table relational database architecture, deterministic multi-criteria career recommendations (60% Skill Match, 25% Career Interest, 15% Academic CGPA), quantitative skill gap diagnostics against 70-point industry benchmarks, course and competency advancement tracking, a finite-state internship application machine, cohort mentorship management with formative evaluation and milestone roadmaps, and full system telemetry governance for administrators. Built strictly according to fundamental Object-Oriented Programming (OOP) principles and proven design patterns (DAO, Abstract Factory, Singleton, MVC), CareerCompass delivers dual-mode persistence (MySQL 8 JDBC with automatic offline in-memory fallback), PBKDF2 cryptographic security, and a bespoke editorial visual design system bundled with 39 offline assets.

---

## 1. Introduction & Problem Statement

### 1.1 Introduction
In modern engineering and undergraduate programs, students are confronted with an expanding array of career specializations (e.g., Machine Learning Engineering, Cloud Architecture, Full-Stack Development, Cybersecurity Analysis). Navigating these paths requires continuous competency tracking, personalized curricular recommendations, and faculty mentorship. Traditional educational enterprise portals often focus merely on administrative marks recording, leaving students without actionable career guidance and faculty mentors without cohort intelligence tools.

### 1.2 Problem Statement
Existing academic and career advisory systems suffer from significant architectural and practical deficiencies:
1. **Disjointed Competency Tracking**: Students lack an objective mechanism to evaluate their current skills against verified industry job descriptions.
2. **Generic Recommendations**: Course and pathway suggestions are frequently arbitrary or based on static lists rather than algorithmic evaluations of student skills, interests, and academic performance.
3. **Absence of Formative Mentorship Tools**: Faculty mentors lack unified dashboards to monitor mentee trajectories, record structured feedback notes, and author milestone roadmaps.
4. **Poor Architectural Rigor**: Educational software prototypes often rely on hardcoded data, poor database normalization, insecure authentication, or fragile web wrappers.

### 1.3 Project Vision
CareerCompass resolves these challenges by providing a comprehensive, secure, high-performance desktop software solution that bridges students, mentors, and administrators through a unified, data-driven career advisory pipeline.

---

## 2. Project Objectives

1. **Object-Oriented Design**: Demonstrate genuine, rigorous application of core OOP principles—encapsulation, inheritance, abstraction, compile-time/runtime polymorphism, composition, aggregation, association, and custom exception handling.
2. **Relational Database Normalization**: Model and implement a 23-table relational database schema in MySQL 8 adhering strictly to Third Normal Form (3NF) with referential integrity and cascading rules.
3. **Data Access Object (DAO) Pattern**: Decouple domain services from SQL storage through 12 segregated DAO interfaces, paired with both production JDBC and standalone in-memory implementations.
4. **Deterministic Recommendation Engine**: Implement an explainable 60/25/15 algorithmic scoring formula that calculates career suitability based on student profile data without arbitrary bias.
5. **Role-Based Access Control (RBAC)**: Enforce strict authorization boundaries separating Student, Mentor, and Admin workspaces at both the UI and service layers.
6. **Cryptographic Security**: Implement industry-standard PBKDF2 password hashing (65,536 iterations, 16-byte cryptographically secure random salt) with constant-time equality verification.
7. **Production Desktop UX**: Deliver a bespoke visual design system (Deep Forest Green, Warm Ivory, Muted Sage, Bronze accents) using FlatLaf and 39 bundled offline Unsplash assets.
8. **Automated Verification**: Achieve 100% automated test suite pass rate across unit, service, controller, DAO, navigation, and live persistence integration tests.

---

## 3. System Architecture & High-Level Design

CareerCompass is structured as a layered desktop application adhering to the **Model-View-Controller (MVC)** architectural pattern:

```mermaid
flowchart TD
    subgraph UI_Layer ["Presentation Layer (Swing / FlatLaf)"]
        LP[LandingPagePanel]
        AUTH[LoginPanel / RegisterPanel]
        SW[Student Workspace: 7 Screens]
        MW[Mentor Workspace: 4 Screens]
        AW[Admin Workspace: 5 Screens]
    end

    subgraph Controller_Layer ["Controller Layer (Action Handling)"]
        SC[StudentController]
        MC[MentorController]
        AC[AdminController]
    end

    subgraph Service_Layer ["Service Layer (Business Logic)"]
        AuthSvc[AuthService]
        RecSvc[RecommendationService]
        GapSvc[SkillGapService]
        CrsSvc[CourseService]
        IntSvc[InternshipService]
        MntSvc[MentorService]
        AdmSvc[AdminService]
    end

    subgraph DAO_Layer ["Data Access Layer (DAO Pattern)"]
        DF[DaoFactory: Mode Switcher]
        JDBC[12 JDBC DAOs (PreparedStatement)]
        MEM[12 In-Memory DAOs (InMemoryDataStore)]
    end

    subgraph Storage_Layer ["Persistence Layer"]
        DB[(MySQL 8 Database: 23 Tables)]
        RAM[(In-Memory RAM Store)]
    end

    UI_Layer --> Controller_Layer
    Controller_Layer --> Service_Layer
    Service_Layer --> DAO_Layer
    DF --> JDBC
    DF --> MEM
    JDBC --> DB
    MEM --> RAM
```

### Architectural Highlights
- **Presentation Layer**: Swing graphical user interface with FlatLaf styling, responsive card transitions via `MainFrame` and `AppShell`, and asynchronous scroll-to-top viewport positioning via `Ui.scrollToTop()`.
- **Controller Layer**: Decouples UI panels from domain services, sanitizes view inputs, and invokes domain methods.
- **Service Layer**: Implements core business logic, algorithmic scoring, gap analysis, state transitions, and RBAC authorization barriers.
- **DAO & Persistence Layer**: Abstract Factory (`DaoFactory`) dynamically detects MySQL 8 availability at startup, wiring JDBC DAOs when connected, or falling back seamlessly to In-Memory DAOs for offline zero-dependency operation.

---

## 4. Module Descriptions

### 4.1 Public Landing Page & Onboarding
- **Public Entry Point**: Displays before authentication, communicating system capabilities through editorial typography, an astrolabe constellation hero canvas, a 3-stage visual guide ("Discover yourself", "Find your direction", "Build your future"), and capability feature cards.
- **Direct Onboarding**: Primary and secondary call-to-actions route users directly to Sign In or Account Registration.

### 4.2 Authentication & Security
- **Role-Based Authentication**: Supports Student, Mentor, and Admin credentials.
- **Password Security**: Validates complexity (minimum 8 characters, uppercase, lowercase, digit, special character) and hashes passwords using PBKDF2-HMAC-SHA256 with unique 16-byte salts.
- **Governance**: Prevents duplicate email registrations and bars deactivated accounts from authentication.
- **Session Management**: Thread-safe `SessionManager` coordinates user state throughout the application lifecycle.

### 4.3 Student Workspace (7 Interactive Modules)
1. **Dashboard**: High-level overview displaying student readiness gauge, target career trajectory, active milestones, and recent academic activity.
2. **Profile Management**: Profile editor for academic details (Branch, Year, CGPA, target career), interest keywords, and skill proficiency ratings.
3. **Career Exploration**: Searchable catalog of occupational pathways with industry salary ranges, market demand, educational prerequisites, and a 3-way career comparison matrix.
4. **Skill Gap Analysis**: Compares student proficiencies against target career requirements (70-point benchmark), categorizes gap severity (*Satisfied*, *Moderate Gap*, *Critical Gap*), and suggests remedial courses.
5. **Personalized Recommendations**: Deterministic 60/25/15 algorithmic scoring (Skill Fit: 60%, Academic CGPA: 25%, Career Interest: 15%) providing quantitative fit percentages and qualitative reasoning.
6. **Course Management**: Curriculum and online course catalog with progress tracking. Completing a course (100% progress) awards a +15 point boost to taught competencies.
7. **Internship Management**: Real-time multi-factor eligibility verification (minimum CGPA threshold + $\ge 50\%$ skill match), prerequisite validation, duplicate application blocking, and state machine lifecycle tracking.

### 4.4 Mentor Workspace (4 Modules)
1. **Mentor Dashboard**: Overview banner, 4 cohort metric cards (Assigned Mentees, Average Readiness, Critical Gaps, Monthly Reviews), mentee spotlight, and recent activity log.
2. **Mentee Management**: Roster of assigned students with branch/semester filters and a "View Full Dossier" dialog displaying complete student academic background, readiness scores, and skill gaps. Enforces cohort security barriers.
3. **Formative Guidance & Plans**: Evaluation authoring console allowing mentors to submit qualitative notes, 1-5 star ratings, actionable next steps, and custom milestone roadmaps with progress tracking.
4. **Progress Tracking**: Cohort trajectory matrix table with readiness scores, critical gap indicators, and course completion summaries.

### 4.5 Admin Workspace (5 Modules)
1. **Admin Dashboard & Telemetry**: Platform metrics grid (Total Users, Active Pathways, Published Courses, Active Internships, System Health), quick-action navigation hub, and chronological system audit log.
2. **User Directory & Governance**: Administrative user management with role filters, user provisioning dialog, metadata editing, account activation/deactivation, and deletion with self-lockout protection.
3. **Career Pathway Management**: Administrative pathway catalog with thumbnail integration, category filters, create/edit pathway dialogs, and deletion with real-time student recommendation engine synchronization.
4. **Course Catalog Management**: Course management console with provider thumbnails, domain filters, create/edit course dialogs, and course deletion.
5. **Internship Opening Management**: Internship console with workplace thumbnails, work arrangement filters, create/edit internship dialogs, and opening deletion.

---

## 5. Technology Stack

| Component | Technology | Rationale |
|---|---|---|
| **Programming Language** | Java 21 (LTS) | Modern language features: Records, Pattern Matching for switch, Text Blocks, Virtual Thread compatibility |
| **GUI Framework** | Java Swing + FlatLaf 3.5.4 | Lightweight native desktop rendering with polished, professional typography and dark/light system adaptation |
| **Relational Database** | MySQL 8.0+ | Enterprise-grade ACID compliance, InnoDB engine, utf8mb4 encoding, referential integrity |
| **Persistence Protocol** | JDBC (MySQL Connector/J 8.3.0) | Direct, high-performance database connectivity using parameterized PreparedStatements (100% SQL injection safe) |
| **Cryptography** | PBKDF2WithHmacSHA256 | Federal-grade password hashing with 65,536 iterations, 16-byte salt, and constant-time equality verification |
| **Build Automation** | Apache Maven 3.9+ | Standardized dependency management, automated surefire test execution, and uber-JAR shading |
| **Testing Framework** | JUnit 5 (Jupiter) | Declarative testing framework for unit tests, parameterization, and integration tests |

---

## 6. Object-Oriented Programming (OOP) Implementation

The system rigorously demonstrates all fundamental OOP concepts:

1. **Encapsulation**: Strict private field encapsulation with invariant protection in getters/setters (`Student.setCgpa()` validates $0.0 \le \text{cgpa} \le 10.0$; `Student.setYear()` validates $1 \le \text{year} \le 4$; defensive copying via `Collections.unmodifiableList()`).
2. **Inheritance**: Abstract base class `Person` extended by `Student`, `Mentor`, and `Admin`, reusing identity fields (`id`, `fullName`, `email`, `active`, `avatarPath`) and constructor chaining via `super()`.
3. **Abstraction**: Pure contract definitions in `Person` (`getRole()`, `getDashboardTitle()`, `getNavigation()`, `getPermissions()`), `Searchable` interface (`matches(String)`), and 12 segregated DAO interfaces.
4. **Polymorphism**:
   - **Runtime Polymorphism**: `AppShell` and `Sidebar` dynamically invoke `person.getNavigation()` and `person.getPermissions()` at runtime; `Searchable.matches()` executes specialized search logic for `Career`, `Course`, and `Internship`.
   - **Compile-Time Polymorphism**: Method overloading in `Student.addSkill(...)`, `InternshipService.updateStatus(...)`, and constructor chaining across models.
5. **Composition**: `Student` composes `Skill` instances (`Map<String, Skill> skills`). If a student profile is deleted, their skill proficiencies cease to exist. Similarly, `Feedback` composes action items.
6. **Aggregation**: `Mentor` aggregates `Student` mentees (`List<Student> mentees`). Students exist independently in the academic ecosystem even without an assigned mentor.
7. **Association**: `Feedback` and `DevelopmentPlan` associate independent `Mentor` and `Student` entities via foreign keys.
8. **Exception Handling**: Layered domain exception hierarchy extending `RuntimeException` (`CareerCompassException` $\to$ `ValidationException`, `AuthenticationException`, `UnauthorizedAccessException`) paired with `try-with-resources` resource cleanup.

---

## 7. Relational Database Design & Normalization

The database architecture consists of **23 normalized tables** adhering strictly to **Third Normal Form (3NF)**:
- **No Repeating Groups (1NF)**: Multivalued attributes (skills, interests, action items, milestones) are separated into associative tables (`student_skills`, `career_required_skills`, `course_skills`, `internship_required_skills`, `feedback_action_items`, `development_plan_milestones`).
- **No Partial Dependencies (2NF)**: All non-key attributes depend fully on the complete primary key in composite associative tables.
- **No Transitive Dependencies (3NF)**: Attributes depend solely on primary keys; user profile extensions reference `users.id` via foreign keys with `ON DELETE CASCADE`.

### Automated Migration Engine
The application includes `DatabaseMigrationService`, an automated, idempotent migration engine:
- `V1__init_schema.sql`: Provisions 23 tables, primary keys, unique constraints, and foreign keys idempotently.
- `V2__seed_demo_data.sql`: Provisions reference skills, interests, careers, courses, internships, demo user accounts, and relationships.
- `schema_version`: Tracks applied scripts to prevent redundant execution.

---

## 8. Quality Assurance & Automated Testing

CareerCompass was validated through an automated test suite comprising **16 test classes** and **77 test cases**:

| Test Class | Category | Test Count | Live MySQL Result | Offline Fallback Result |
|---|---|---|---|---|
| `AdminServiceTest` | Service & Security | 9 | Passed | Passed |
| `MentorServiceTest` | Service & Security | 9 | Passed | Passed |
| `SkillGapServiceTest` | Service & Logic | 4 | Passed | Passed |
| `RecommendationServiceTest` | Algorithmic Scoring | 5 | Passed | Passed |
| `InternshipServiceTest` | State Machine & Eligibility | 13 | Passed | Passed |
| `DaoTest` | Data Access Object CRUD | 7 | Passed | Passed |
| `DatabaseConfigTest` | Configuration Resolution | 2 | Passed | Passed |
| `MySqlIntegrationTest` | Live Database Integration | 1 | Passed | Skipped (Graceful) |
| `EndToEndPersistenceTest` | Cross-Reboot Persistence | 1 | Passed | Passed |
| `HashingTest` | Cryptography & Verification | 3 | Passed | Passed |
| `PasswordValidatorTest` | Input Validation | 3 | Passed | Passed |
| `AuthServiceTest` | Authentication & Roles | 4 | Passed | Passed |
| `PersonPolymorphismTest` | OOP Polymorphism | 2 | Passed | Passed |
| `CourseServiceTest` | Service & Progress | 4 | Passed | Passed |
| `LandingPageTest` | UI & Branding | 6 | Passed | Passed |
| `AppShellNavigationTest` | UI & Scroll Reset | 4 | Passed | Passed |
| **Total** | | **77** | **77 Passed (100%)** | **76 Passed (100% of applicable)** |

---

## 9. Security & Reliability

1. **Password Cryptography**: PBKDF2WithHmacSHA256 with 65,536 iterations and unique 16-byte random salts. Hash verification uses `MessageDigest.isEqual` to prevent timing attacks.
2. **Credential Isolation**: Database credentials are read from `db.properties` or environment variables at runtime. Credentials are git-ignored and excluded from final distribution ZIPs.
3. **Role-Based Authorization**: Every service method enforces role checks (e.g. `AdminService.verifyAdmin()`, `MentorService.verifyMenteeAccess()`).
4. **SQL Injection Immunity**: 100% of database queries use parameterized `PreparedStatement`. No user inputs are concatenated into SQL strings.
5. **Offline Fallback Resilience**: If MySQL 8 is unreachable, `DaoFactory` transparently activates `InMemoryDataStore`, allowing full demonstration and testing without network dependencies.
6. **Scroll Position Stabilization**: `Ui.scrollToTop()` resets all `JScrollPane` viewports to (0, 0) upon card transitions, eliminating viewport bleeding.

---

## 10. Project Limitations & Future Scope

### Limitations
- Desktop Platform Target: Designed as a native Java desktop application (Windows, macOS, Linux); not a web or mobile browser application.
- Single Institution Scope: Currently models a single institution ecosystem rather than a multi-tenant university consortium.

### Future Scope
- Automated Resume Parsing: Integration with PDF/Docx text extractors to auto-populate student competencies from submitted resumes.
- Mentor Scheduling Integration: Calendar synchronization for scheduling live 1-on-1 advisement sessions.
- AI Advisory Agent: Integration with local LLM models (e.g., via ONNX runtime or Ollama) for conversational career counseling.

---

## 11. Conclusion

CareerCompass successfully fulfills all functional, architectural, and educational requirements of the college Object-Oriented Programming curriculum. By combining genuine OOP design principles, a normalized 23-table MySQL 8 relational schema, dual-mode persistence architecture, rigorous automated test verification (77/77 tests passed), and a premium editorial UI design, CareerCompass stands as a complete, stable, and demonstrable software project ready for academic evaluation, project demonstration, and viva voce examination.
