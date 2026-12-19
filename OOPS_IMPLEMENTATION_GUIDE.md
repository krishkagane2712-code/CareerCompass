# OOPS Implementation Guide (Milestone 4)

## 1. Encapsulation
- `model/Person.java`: Encapsulates user identity (`id`, `fullName`, `email`, `active`, `avatarPath`) with validated mutators throwing `ValidationException`.
- `model/Student.java`: Private `year` (1–4), `cgpa` (0–10), `skills` map; internal state exposed immutably via `Collections.unmodifiableList()`.
- `model/Mentor.java`: Private `expertise`, `yearsOfExperience` (0–60), and aggregated `mentees` list.
- `model/Feedback.java`: Encapsulates formative guidance (`id`, `mentorEmail`, `studentEmail`, `category`, `rating` [1–5], `comments` [min 5 chars], `actionItems`, `date`).
- `model/DevelopmentPlan.java`: Encapsulates career roadmaps (`id`, `studentEmail`, `mentorEmail`, `title`, `targetCareer`, `targetDeadline`, `milestones`, `progress` [0–100], `status`).
- `model/Course.java` & `model/Internship.java`: Encapsulate educational and workplace parameters with invariant checking.
- `model/SkillGapItem.java`: Encapsulates mathematical deficit vectors (`gap = Math.max(0, target - current)`), severity categorization, and remedial course linkage.
- `dao/*Record.java`: Immutable Java records (`UserRecord`, `CourseEnrollmentRecord`, `InternshipApplicationRecord`, `AuditLogRecord`) encapsulating database table rows.

## 2. Inheritance
- `Person` (abstract base class) $\rightarrow$ `Student`, `Mentor`, `Admin`.
- Swing UI Inheritance: All workspace modules inherit from `JPanel`:
  - **Student**: `DashboardPanel`, `ProfilePanel`, `CareerExplorationPanel`, `SkillGapPanel`, `RecommendationsPanel`, `CoursesPanel`, `InternshipsPanel`.
  - **Mentor**: `MentorDashboardPanel`, `MenteeManagementPanel`, `MentorFeedbackPanel`, `MentorProgressTrackingPanel`.
  - **Admin**: `AdminDashboardPanel`, `AdminUserManagementPanel`, `AdminCareerManagementPanel`, `AdminCourseManagementPanel`, `AdminInternshipManagementPanel`.
- Custom components: `PButton` extends `JButton`, `Avatar` extends `JComponent`, `UnderlineField` extends `JTextField`.

## 3. Abstraction & Interfaces (SOLID Interface Segregation)
- `Person` defines abstract contracts: `getRole()`, `getDashboardTitle()`, `getNavigation()`, `getPermissions()`, `getSubtitle()`. Subclasses must provide role-specific implementations.
- `interfaces/Searchable`: Declares `boolean matches(String query)`. Implemented by `Career`, `Course`, and `Internship` for unified search querying across dissimilar entity models.
- **DAO Interfaces (12 Segregated Contracts)**:
  - `UserDAO`, `StudentDAO`, `MentorDAO`, `CareerDAO`, `SkillDAO`, `CourseDAO`, `EnrollmentDAO`, `InternshipDAO`, `InternshipApplicationDAO`, `FeedbackDAO`, `DevelopmentPlanDAO`, `AuditLogDAO`.
  - Enforces Interface Segregation Principle (clients only depend on methods they need).
- Service Abstraction:
  - `AuthService`, `CareerService`, `CourseService`, `InternshipService`, `MentorService`, `AdminService` depend entirely on DAO interfaces rather than concrete database classes.
  - `DatabaseMigrationService` abstracts versioned SQL migration execution and schema validation.
  - `ConnectionFactory` abstracts JDBC driver loading, pooling, and health checking.
  - `ImageUtil` abstracts image loading, caching, cover-scaling, circular clipping, and procedural vector fallback generation.
- Exception Abstraction: `UnauthorizedAccessException` and `ValidationException` provide specialized runtime exception semantics.

## 4. Factory Pattern & Dependency Inversion (SOLID 'D')
- **Abstract Factory Pattern (`DaoFactory`)**:
  - Encapsulates dynamic instantiation of the DAO family.
  - If MySQL 8 is reachable, provisions `Jdbc*DAO` instances (`JdbcUserDAO`, `JdbcCareerDAO`, etc.).
  - If MySQL 8 is offline or untethered, provisions `InMemory*DAO` instances (`InMemoryUserDAO`, `InMemoryCareerDAO`, etc.) backed by `InMemoryDataStore`.
  - Guarantees seamless transition between live relational database persistence and offline standalone demo mode without altering a single line of service or UI code.

## 5. Runtime Polymorphism
- **DAO Runtime Polymorphism**: Calling `daoFactory.getUserDAO().findByEmail(...)` dispatches dynamically to either `JdbcUserDAO` (executing SQL prepared statement over TCP) or `InMemoryUserDAO` (querying concurrent collections in memory).
- **Role-Driven Navigation Polymorphism**: `AppShell` queries `person.getNavigation()` and polymorphically binds active navigation items to 16 specialized workspace panels.
- **Unified Search Dispatch**: Polymorphic collections of `Searchable` entities evaluate user queries via dynamic method dispatch.
- **Polymorphic Avatars**: `Avatar.paintComponent(Graphics)` polymorphically renders either image-backed circular avatars or branded initials based on asset availability.
- **Comparator Polymorphism**: Multi-criteria career recommendation sorting (Match %, Salary Potential, Demand, Alphabetical) dynamically supplies alternative `Comparator<Match>` instances.

## 6. Method Overloading & Overriding (Compile-time vs Runtime Polymorphism)
- **Method Overloading (Compile-Time)**:
  - `SkillGapService.analyze(Student, Career)` vs `SkillGapService.analyzeGaps(Student, String)` vs `analyzeGaps(Student)`.
  - `SkillGapService.calculateOverallReadiness(Student, Career)` vs `calculateReadinessScore(Student, String)` vs `calculateReadinessScore(Student)`.
  - `Student.addSkill(Skill)`, `addSkill(String,int)`, `addSkill(String)`.
  - `AdminService.deleteUser(Person, Person)` vs `AdminService.deleteUser(Person, String)`.
  - `Hashing.verify(String, String, String)` supporting both PBKDF2 and legacy SHA-256 fallback.
- **Method Overriding (Runtime)**:
  - Subclasses of `Person` override `getRole()`, `getDashboardTitle()`, `getNavigation()`, `getPermissions()`, and `getSubtitle()`.
  - `matches(String)` overridden by `Career`, `Course`, and `Internship`.
  - `equals(Object)` and `hashCode()` overridden across all entity models (`Person`, `Career`, `Course`, `Internship`, `Feedback`).
  - Custom UI classes override `paintComponent(Graphics)` for antialiased rendering.

## 7. Composition, Aggregation, and Association
- **Composition (Strong Ownership)**:
  - `Student` owns its `Skill` instances (`skills` map lives and dies with the student).
  - `Feedback` owns its `actionItems` collection.
  - `DevelopmentPlan` owns its `milestones` collection.
- **Aggregation (Independent Lifecycles)**:
  - `Mentor` aggregates `Student` mentees in `mentees` list (students exist independently of mentors).
  - `CareerService`, `CourseService`, and `InternshipService` maintain catalogs whose items exist independently of enrollments or applications.
- **Association (Interaction & Collaboration)**:
  - `Feedback` associates `Mentor` and `Student` with timestamped evaluations and ratings.
  - `DevelopmentPlan` associates `Mentor` and `Student` with milestone roadmaps.
  - `SkillGapService` associates `Student` with `Career` requirements and remedial `Course` options.
  - `CourseService` syncs with `Student`: reaching 100% completion boosts student competency proficiency (+15 pts).

## 8. Security & Cryptographic Architecture
- **PBKDF2 Password Hashing**: Implements `PBKDF2WithHmacSHA256` with 65,536 iterations and 16-byte cryptographically secure random salt. Constant-time byte array comparison prevents timing side-channel attacks.
- **Mentee Boundary Enforcement**: `MentorService.verifyMenteeAccess(Mentor, Student)` rejects access to unassigned students with `UnauthorizedAccessException`.
- **Administrative Authority Enforcement**: `AdminService.verifyAdmin(Person)` rejects non-admin callers attempting management mutations.
- **Self-Destruction Safeguards**: Administrators cannot deactivate or delete their own active account.
- **Deactivated Account Enforcement**: Inactive accounts are strictly barred from login in `AuthService`.
- **Input Validation & SQL Injection Prevention**: 100% of JDBC DAO queries utilize `PreparedStatement` with parameterized placeholders (`?`), completely preventing SQL injection.

## 9. Four-Member Task Mapping (Milestone 4)
1. **Member 1 (Database Schema, Normalization & Versioned Migrations)**:
   - 23 normalized tables, `V1__init_schema.sql`, `V2__seed_demo_data.sql`, `DatabaseMigrationService`, `docs/DATABASE_SCHEMA.md`.
2. **Member 2 (JDBC Connection Factory, Configuration & PBKDF2 Security)**:
   - `DatabaseConfig`, `ConnectionFactory`, `utils.Hashing`, `db.properties.example`, `DatabaseConfigTest`, `HashingTest`.
3. **Member 3 (DAO Layer Architecture & Factory Pattern)**:
   - 12 DAO interfaces, 12 `Jdbc*DAO` implementations, 12 `InMemory*DAO` implementations, `DaoFactory`, `DaoTest`.
4. **Member 4 (Service Layer Integration, Scroll Position Bugfix & Documentation)**:
   - Service refactoring (`AuthService`, `CareerService`, `CourseService`, `InternshipService`, `MentorService`, `AdminService`), Global Viewport Scroll Reset fix (`Ui.scrollToTop()`), `docs/DATABASE_SETUP.md`, `README.md`.

## 10. Viva Questions & Defense Answers
- **Q: How does CareerCompass achieve zero-downtime offline fallback when MySQL is disconnected?**
  - *A*: Through the Abstract Factory pattern (`DaoFactory`). At runtime, `DaoFactory` queries `ConnectionFactory.isAvailable()`. If the MySQL socket cannot be reached or credentials fail, it provisions `InMemory*DAO` instances backed by `InMemoryDataStore`. All 12 services interact exclusively with the DAO interfaces, so no application layer code ever crashes or changes behavior.
- **Q: How are passwords protected in the database?**
  - *A*: Passwords are never stored in plaintext. They are salted with a 16-byte random salt generated via `SecureRandom` and hashed using `PBKDF2WithHmacSHA256` with 65,536 iterations (NIST standard). Passwords are verified using constant-time `MessageDigest.isEqual` to prevent timing attacks.
- **Q: How does the application prevent SQL injection vulnerabilities?**
  - *A*: Every single database operation across all 12 `Jdbc*DAO` implementations uses parameterized `PreparedStatement` calls. Raw user inputs are never concatenated directly into SQL query strings.
- **Q: How was the historical viewport scroll position bug resolved?**
  - *A*: Historically, card navigation in Swing retained viewport scroll offsets from previously viewed cards or auto-focused bottom elements. We centralized navigation transitions through `Ui.scrollToTop(Component)`, which traverses container hierarchies to locate `JScrollPane` viewports and dispatches an asynchronous `SwingUtilities.invokeLater` reset of vertical scroll values to 0, ensuring every destination opens cleanly from the top.

