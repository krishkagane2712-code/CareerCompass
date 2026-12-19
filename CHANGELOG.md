# Changelog

## FINAL v1.4 - Post-Login Scroll Position Resolution & Viewport Anchor Hardening
- **Root Cause Identification & Text Caret Isolation**:
  - Traced complete login sequence: `LoginPanel` $\to$ `AuthService.login()` $\to$ `MainFrame.enterApp()` $\to$ `AppShell` $\to$ Role Dashboard $\to$ `JScrollPane` layout.
  - Identified that Swing's internal text carets (`DefaultCaret$1.run` / `FlatCaret.adjustVisibility`) in multi-line display paragraphs (`Ui.para`) were calling `scrollRectToVisible(Rectangle)` asynchronously on the EDT as cards were laid out, dragging the viewport down to `y=420`, `y=484`, `y=548`, `y=594`.
  - Discovered that initial calls to `Ui.scrollToTop()` were executing before asynchronous layout and worker completion, leaving the viewport vulnerable to subsequent downward caret visibility adjustments.
- **Display Caret Auto-Scroll Suppression**:
  - Configured `Ui.para(String text, Font font, Color color, int width)` with a custom `DefaultCaret` whose `adjustVisibility(Rectangle)` method is a strict no-op with `updatePolicy` set to `NEVER_UPDATE`.
  - Completely neutralized involuntary downward scroll movements triggered by static multi-line text components across heroes, descriptions, and feature cards.
- **Hardened Viewport Anchor in `ScrollablePanel.wrap`**:
  - Upgraded `ScrollablePanel.wrap(JComponent content)` to install a specialized `JViewport` subclass that overrides `scrollRectToVisible(Rectangle contentRect)` to ignore internal focus/caret downward leaps while leaving full user scrollability (mouse wheel, scrollbar thumb, keyboard navigation) intact.
  - Overrode `ScrollablePanel.scrollRectToVisible(Rectangle aRect)` to prevent automatic child scroll propagation during component tree layout.
  - Standardized scroll wrapping across all workspace panels (`MentorDashboardPanel`, `AdminDashboardPanel`, `MenteeManagementPanel`, `MentorFeedbackPanel`, `MentorProgressTrackingPanel`, `AdminUserManagementPanel`, `AdminCareerManagementPanel`, `AdminCourseManagementPanel`, `AdminInternshipManagementPanel`) to use `ScrollablePanel.wrap(...)`.
- **Post-Layout & Asynchronous Hydration Scroll Reset**:
  - Enhanced `Ui.scrollToTop(Component comp)` to execute immediately if on EDT and also schedule a reset via `SwingUtilities.invokeLater` to guarantee top-alignment after all pending layout passes complete.
  - Added post-layout `Ui.scrollToTop` invocations in `MainFrame.showCard()`, `MainFrame.enterApp()`, `AppShell.navigate()`, and `DashboardPanel.refreshData().done()`.
- **Automated Regression Suite (`PostLoginScrollPositionTest`)**:
  - Created automated regression suite `PostLoginScrollPositionTest` testing post-login viewport coordinates across all three roles:
    - `testStudentLoginScrollPosition()`: Verifies student dashboard opens strictly at vertical position 0.
    - `testMentorLoginScrollPosition()`: Verifies mentor overview opens strictly at vertical position 0.
    - `testAdminLoginScrollPosition()`: Verifies admin dashboard opens strictly at vertical position 0.
    - `testWorkspaceNavigationScrollPosition()`: Verifies workspace transitions (Dashboard $\to$ Profile $\to$ Dashboard) preserve scroll position at 0.
  - Test suite expanded to **91 automated tests** across 18 test classes:
    - **Live MySQL mode**: **91 passed, 0 failures, 0 errors, 0 skipped** (100% pass rate).
    - **Offline/Sandboxed mode**: **90 passed, 1 skipped gracefully** (`MySqlIntegrationTest`), 0 failures, 0 errors.

## FINAL v1.3 - EDT Refresh Safety Patch & Snapshot Rollback
- **Asynchronous Cross-Panel Refreshes (`SwingWorker` + Generation Token)**:
  - Upgraded `DashboardPanel.refreshData()`, `RecommendationsPanel.refreshData()`, and `SkillGapPanel.refreshData()` to execute expensive calculations and database queries (`CareerService.getAllCareers()`, `engine.recommend()`, `gapService.analyze()`) exclusively in background `SwingWorker` threads.
  - Implemented `AtomicLong refreshVersion` generation tokens in each panel to safely discard obsolete or superseded refresh results when users navigate away or trigger subsequent refreshes.
  - In-flight workers are cleanly cancelled (`activeWorker.cancel(true)`) upon arrival of new refresh requests, eliminating duplicate concurrent tasks and race conditions.
  - Maintained instant initial UI layout via in-memory default models, ensuring no blank screens or test assertion failures while asynchronously hydrating with live database records.
- **Strict Profile Save Snapshot & Rollback Safety**:
  - Refactored `ProfilePanel.save()` to construct and validate a decoupled `Student snapshot` probe without touching the shared `student` model in memory.
  - Database persistence via `studentController.updateProfile(snapshot)` executes against the snapshot in a background worker.
  - Changes are applied to the active in-memory `Student` object exclusively on the EDT inside `done()` upon verified persistence success.
  - If database persistence fails or throws an exception, the shared `Student` model remains 100% pristine and unmodified, with UI fields cleanly rolling back to the original values.
- **Instantaneous Filter Switching in Skill Gap Analysis**:
  - Decoupled `SkillGapPanel.renderCards()` from redundant re-analysis: `gapService.analyze()` runs once during asynchronous refresh, storing results in `currentGaps`.
  - Switching between filter tabs ("All Skills", "Gaps Only", "Critical Gaps", "On Track") executes in <1ms without service or database invocations.
- **Expanded Automated Test Suite**:
  - Added dedicated test cases in `StudentProfilePersistenceTest`:
    - `testProfileSaveRollbackOnPersistenceFailure()`: Proves the shared `Student` instance is untouched when a persistence failure occurs.
    - `testRapidConcurrentRefreshSafety()`: Fired 20 rapid successive refresh calls across `DashboardPanel`, `RecommendationsPanel`, and `SkillGapPanel` to prove thread safety, worker cancellation, and zero EDT freeze.
  - Test suite expanded to **87 automated tests** across 17 test classes:
    - **Live MySQL mode**: **87 passed, 0 failures, 0 errors, 0 skipped** (100% pass rate).
    - **Offline/Sandboxed mode**: **86 passed, 1 skipped gracefully** (`MySqlIntegrationTest`), 0 failures, 0 errors.

## FINAL v1.2 - Swing EDT Freeze Resolution, Asynchronous Worker & Performance Sprint
- **Swing EDT Freeze Elimination (`SwingWorker` Non-blocking Persistence)**:
  - Migrated `ProfilePanel` database operations (`addSkill`, `editSkill`, `deleteSkill`, and `save`) from the Swing Event Dispatch Thread (EDT) to background `SwingWorker` threads.
  - Implemented `AtomicBoolean isSubmitting` re-entrancy locks, disabling submission buttons with visual feedback ("Adding...", "Saving...", "Deleting...") and setting wait cursor (`Cursor.WAIT_CURSOR`) to prevent duplicate rapid clicks.
  - Established safe data consistency contract: EDT validates inputs $\to$ Background worker executes persistence $\to$ In-memory `Student` model mutates only upon verified persistence $\to$ EDT refreshes UI.
  - Preserved rollback safety: if database persistence fails, in-memory student data remains intact and actionable error messages are displayed.
- **Granular Skill Persistence & Query Decoupling**:
  - Injected `DaoFactory` into `StudentController` to perform direct, single-query skill operations via `SkillDAO.setStudentSkill()` and `SkillDAO.deleteStudentSkill()`.
  - Eliminated full-profile table rewrites (`student_profiles`, `users`, `student_interests`) during simple skill additions or deletions.
- **Non-blocking Navigation & Scoped Panel Invalidation**:
  - Refactored `AppShell.navigate(NavDestination)` to switch cards immediately on the EDT without blocking on background queries.
  - Upgraded `AppShell.notifyDataChanged(NavDestination... destinations)` to support scoped panel invalidation, selectively refreshing only affected views (`PROFILE`, `SKILL_GAP`, `RECOMMENDATIONS`, `DASHBOARD`).
  - Added thread-safe double-checked locking cache in `CareerService` with automatic invalidation on administrative CRUD operations.
  - Optimized `SkillGapService.analyze(...)` to query `CourseService.getAllCourses()` once per analysis rather than repeatedly inside the required-skills loop.
- **Image Performance & Classpath Asset Verification**:
  - Enhanced `ImageUtil` with thread-safe `ConcurrentHashMap` icon caching (`ICON_CACHE`), reducing card re-rendering delays from ~100ms of bicubic scaling down to <1ms.
  - Verified all 39 runtime image assets exist across all 7 directories and load cleanly via classpath in both IDE and standalone uber-JAR execution.
- **Expanded Automated Test Suite**:
  - Added 4 new test cases to `StudentProfilePersistenceTest` (`testPreventDuplicateSkill`, `testRollbackOnDatabaseFailure`, `testMultipleRapidClicksThreadSafety`, `testImageCachingPerformance`).
  - Test suite expanded to **85 automated tests** across 17 test classes:
    - **Live MySQL mode**: **85 passed, 0 failures, 0 errors, 0 skipped** (100% pass rate).
    - **Offline/Sandboxed mode**: **84 passed, 1 skipped gracefully** (`MySqlIntegrationTest`), 0 failures, 0 errors.

## FINAL v1.1 - Functional Audit & Persistence / Skill Management Sprint
- **Student Profile Persistence & Controller Integration**:
  - Connected `ProfilePanel` to `StudentController.updateProfile()` and `AuthService.updateUser()`, resolving in-memory-only mutations.
  - Enforced strict validation across all profile fields before persisting (Full name, Branch, Year of study 1–4, CGPA 0.0–10.0, Career preference, Interests).
  - Updated `JdbcStudentDAO.saveProfile(Student)` to perform full bidirectional synchronization of `student_skills`: deleted skills are cleanly removed via `SkillDAO.deleteStudentSkill`, and current skills are upserted.
  - Ensured user ID synchronization in `AuthService.updateUser()` so both `users` and `student_profiles` tables persist reliably across logout and application restarts.
- **Interactive Student Skill Management**:
  - Transformed `ProfilePanel` right rail into a fully functional skill management suite.
  - Added "+ Add skill" modal dialog with non-empty validation, duplicate skill prevention, and interactive 0–100% proficiency slider with real-time `SkillLevel` preview.
  - Added per-skill "Edit" modal dialog to calibrate verified proficiency levels.
  - Added per-skill "Delete" control with confirmation dialog, cleanly removing skills from both memory and MySQL.
  - Added `Student.removeSkill(String)`, `Student.updateSkill(String, int)`, `Student.hasSkill(String)` with case-insensitive name resolution.
  - Added convenience delegations `StudentController.addSkill()`, `updateSkill()`, and `deleteSkill()`.
- **Dynamic Cross-Tab Refresh Mechanism (`Refreshable`)**:
  - Created `Refreshable` interface in `com.careercompass.ui`.
  - Implemented `Refreshable` on `ProfilePanel`, `DashboardPanel`, `SkillGapPanel`, `RecommendationsPanel`, `CoursesPanel`, `InternshipsPanel`, `MenteeManagementPanel`, and `MentorFeedbackPanel`.
  - Wired `AppShell.navigate(NavDestination)` to invoke `refreshData()` on destination panels, ensuring data is never stale on revisit.
  - Added `AppShell.notifyDataChanged()` called immediately on profile/skill updates, propagating changes to cached tabs in real time.
- **Role Navigation Cleanup**:
  - Removed redundant `MENTOR_REQUESTS` mapping in `AppShell.java`, aligning navigation cleanly with the 4 implemented mentor workspaces (Dashboard, Assigned Mentees, Guidance & Plans, Progress Tracking).
- **Test Suite Expansion**:
  - Added `StudentProfilePersistenceTest` covering model skill CRUD, controller persistence, DAO skill synchronization, and the `Refreshable` UI contract.
  - Test suite expanded to **81 automated test cases** across **17 test classes**: 81 passed with live MySQL 8, 80 passed / 1 skipped in offline sandbox, 0 failures, 0 errors.

## M4 v1.0 - MySQL 8 Database Integration & Complete Data Persistence
- **Normalized Relational Schema (`docs/DATABASE_SCHEMA.md`)**:
  - Designed and implemented 23 normalized tables in Third Normal Form (3NF) targeting MySQL 8 (InnoDB, utf8mb4 charset, utf8mb4_unicode_ci collation).
  - Explicit foreign keys with cascading deletes (`ON DELETE CASCADE`), unique constraints, and optimized indexes.
  - Multi-valued attributes (skills, keywords, action items, milestones) modeled strictly via relational join tables rather than CSV/JSON columns.
- **Idempotent Automated SQL Migrations (`src/main/resources/db/migration/`)**:
  - `V1__init_schema.sql`: Full DDL script creating all 23 tables, constraints, indexes, and `schema_version`.
  - `V2__seed_demo_data.sql`: Comprehensive seed script populating 7 pre-hashed accounts, 9 career pathways, 12 courses, 8 internships, and relational linkages.
  - Built `DatabaseMigrationService` executing migration scripts in deterministic version order and tracking applied states in `schema_version`.
- **Cryptographic Security & Password Hashing (`com.careercompass.utils.Hashing`)**:
  - Implemented `PBKDF2WithHmacSHA256` with 65,536 iterations and cryptographically random 16-byte salts.
  - Constant-time verification using `MessageDigest.isEqual` protecting against timing side-channel attacks.
  - Backwards-compatible fallback verifying legacy SHA-256 hashes seamlessly.
  - Login rejection for deactivated user accounts in `AuthService`.
- **Data Access Object (DAO) Pattern & Decoupled Architecture (`com.careercompass.dao`)**:
  - Defined 12 interface contracts: `UserDAO`, `StudentDAO`, `MentorDAO`, `CareerDAO`, `SkillDAO`, `CourseDAO`, `EnrollmentDAO`, `InternshipDAO`, `InternshipApplicationDAO`, `FeedbackDAO`, `DevelopmentPlanDAO`, `AuditLogDAO`.
  - Implemented 12 production JDBC DAOs (`com.careercompass.dao.jdbc`) with 100% parameterized `PreparedStatement` queries.
  - Implemented 12 high-fidelity in-memory DAOs (`com.careercompass.dao.memory`) sharing `InMemoryDataStore` for standalone offline demo capability.
  - Abstract Factory Pattern: `DaoFactory` inspects MySQL reachability via `ConnectionFactory.isAvailable()` and dynamically provisions JDBC or In-Memory DAOs.
- **Secure Connection Management (`com.careercompass.config`)**:
  - `DatabaseConfig`: Multi-tiered credential resolution (Environment Variables > `db.properties` > defaults). Zero hardcoded passwords.
  - `ConnectionFactory`: Thread-safe JDBC connection manager with driver loading, validation timeouts, and diagnostic logging.
  - Template provided in `db.properties.example`.
- **Global Viewport Scroll Position Bug Fix (Phase 12.5)**:
  - Fixed persistent Swing issue where card navigation retained viewport scroll offsets from previously viewed screens or auto-focused bottom elements.
  - Created `Ui.scrollToTop(Component)` to traverse component hierarchies, locate any `JScrollPane` viewports, and reset vertical scrollbar values to 0 asynchronously via `SwingUtilities.invokeLater`.
  - Integrated into `MainFrame.showCard(String)`, `AppShell.navigate(NavDestination)`, and `ScrollablePanel.wrap(JComponent)`.
  - Set `setFocusable(false)` on landing page footer links to prevent auto-scrolling to bottom on view load.
- **Testing & Quality Assurance**:
  - Added `DatabaseConfigTest` (2 tests), `HashingTest` (3 tests), `DaoTest` (7 tests), and `MySqlIntegrationTest` (1 test with graceful offline assumption).
  - Test suite expanded from 59 to **72 automated tests** across 15 test classes: 71 passed, 1 skipped cleanly, 0 failures, 0 errors.
- **Documentation**:
  - Created `docs/DATABASE_SCHEMA.md` with complete Mermaid ER diagram and table specifications.
  - Created `docs/DATABASE_SETUP.md` with installation commands, configuration guide, demo credentials, and troubleshooting.
  - Updated `OOPS_IMPLEMENTATION_GUIDE.md`, `ARCHITECTURE.md`, `PROJECT_STATUS.md`, and `README.md`.


## M3 v1.0 - Mentor & Admin Workspaces + Visual Experience Upgrade
- **Visual Research & Offline Asset Bundling**:
  - Researched, curated, and bundled 34 high-resolution photographs under the Unsplash License into `src/main/resources/assets/images/` across `hero/`, `careers/` (9 images for all 9 career pathways), `mentorship/` (3 images), `courses/` (6 images), `internships/` (8 images), and `avatars/` (7 portraits).
  - Documented complete asset attribution, file paths, origins, and licensing in `docs/ASSETS.md`.
  - Built `ImageUtil` with bicubic scaling, aspect-ratio preservation, cover-crop, rounded border painting, and circular avatar clipping with initials fallback.
  - Enhanced existing UI components with imagery: `LandingPagePanel` (hero backdrop), `CareerExplorationPanel` (editorial career banners), `CoursesPanel` (course thumbnails), `InternshipsPanel` (workplace thumbnails), and `Sidebar` / `Avatar` (circular user portraits).
- **Mentor Workspace Modules (`com.careercompass.ui.mentor`)**:
  - `MentorDashboardPanel`: Editorial hero backdrop, 4 cohort metric cards (Assigned Mentees, Avg Readiness, Critical Gaps, Reviews This Month), mentee spotlight, and recent guidance activity.
  - `MenteeManagementPanel`: Searchable roster of assigned mentees with branch filter, and comprehensive "View Full Dossier" dialog displaying student academic background, target career, readiness score, skill gaps, course enrollments, and mentorship history.
  - `MentorFeedbackPanel`: Formative feedback editor with 1-5 star ratings, category tagging, qualitative feedback, action items, and development plan creation with interactive progress slider (0-100%).
  - `MentorProgressTrackingPanel`: Cohort readiness trajectory table, critical gap warnings, and quick-dossier access.
  - Implemented `MentorService` with cohort queries, feedback CRUD, development plan management, and cohort telemetry metrics.
  - Enforced `verifyMenteeAccess()` in `MentorService` preventing unauthorized cross-mentee access, throwing `UnauthorizedAccessException`.
- **Admin Workspace Modules (`com.careercompass.ui.admin`)**:
  - `AdminDashboardPanel`: Real-time platform telemetry metrics grid (Total Users, Active Pathways, Published Courses, Active Internships, System Health), quick-action navigation shortcuts, and system activity audit log.
  - `AdminUserManagementPanel`: User table with search and role filters (`ALL`, `STUDENT`, `MENTOR`, `ADMIN`), user provisioning dialog, profile editing dialog, active/deactivated status toggle, and user deletion.
  - `AdminCareerManagementPanel`: Career pathway catalog with thumbnails, category filter, create/edit career dialog, delete pathway, and real-time synchronization with student recommendations via `CareerService`.
  - `AdminCourseManagementPanel`: Course catalog with thumbnails, category/difficulty filters, create/edit course dialog, and delete course.
  - `AdminInternshipManagementPanel`: Internship catalog with workplace thumbnails, work type filter, create/edit opening dialog, and delete opening.
  - Implemented `AdminService` with role verification (`verifyAdmin()`), user provisioning, profile editing, active status toggle, self-deactivation/self-deletion protection, and catalog CRUD operations.
- **Service & Model Architecture**:
  - Implemented `CareerService` for centralized career pathway management and student recommendation synchronization.
  - Extended `Person` with `active` flag (deactivated user lifecycle protection) and `avatarPath`.
  - Created `Feedback` model with rating (1-5), category, comments, action items, and timestamp.
  - Created `DevelopmentPlan` model with milestone progress slider (0-100%) and status lifecycle.
  - Created `UnauthorizedAccessException` for service-level access control.
  - Updated `AuthService` with singleton pattern, deactivated user login rejection, and realistic mentee seeding.
- **AppShell Navigation**:
  - Replaced all placeholder panels with functional implementations across all roles. Zero `ComingSoonPanel` or `RoleHomePanel` remaining.
  - All 16 destinations across Student (7), Mentor (4), and Admin (5) are now 100% interactive.
- **Testing & Quality Assurance**:
  - Added `MentorServiceTest` (9 tests) covering mentee access control, feedback CRUD, development plans, cohort metrics, and unauthorized access rejection.
  - Added `AdminServiceTest` (9 tests) covering RBAC enforcement, user creation/duplicate email rejection, self-deactivation/deletion protection, career/course/internship CRUD, and platform telemetry.
  - Added `AppShellNavigationTest` (4 tests) verifying all 16 navigation destinations instantiate valid functional UI panels.
  - Test suite expanded from 39 to **59 automated tests**, with 0 failures, 0 errors, 0 skipped.
  - Captured reference screenshots for all new mentor and admin panels in `docs/screenshots/`.
- **OOP Documentation**:
  - Updated `OOPS_IMPLEMENTATION_GUIDE.md` detailing Encapsulation, Inheritance, Abstraction, Polymorphism (compile-time overloading and runtime dispatch), Composition, Aggregation, Association, Security, 4-member allocation, and oral defense Q&A.

## M2 v1.1 - Verification & Service Hardening
- **InternshipService Hardening**:
  - Added strict null validation for student and internship entities in `apply()` and `updateStatus()`.
  - Enforced eligibility check in `apply()` via `evaluateEligibility()`, preventing ineligible applications and providing descriptive feedback.
  - Enforced duplicate application prevention when status is not `NOT_APPLIED`.
  - Implemented state machine transition validation in `updateStatus()`, allowing canonical transitions (`NOT_APPLIED` -> `APPLIED` -> `SHORTLISTED` / `INTERVIEWING` -> `OFFERED` -> `CLOSED`, plus withdrawal) and rejecting invalid leaps or transitions from terminal `CLOSED` state.
  - Handled `ValidationException` gracefully in `InternshipsPanel` with user toasts and disabled button state for ineligible applicants.
  - Added 8 new JUnit tests in `InternshipServiceTest` (13 tests total) verifying all boundary conditions, eligibility enforcement, duplicate rejection, and state transitions.
- **LandingPagePanel Consolidation**:
  - Removed duplicate 12-line subclass alias `com.careercompass.ui.landing.LandingPagePanel`, consolidating around the canonical `com.careercompass.ui.LandingPagePanel` used by `MainFrame`.
- **Role Navigation Clarification**:
  - Audited `AppShell` and `RoleHomePanel` to clearly demarcate completed student features from pending Milestone 3 mentor and admin dashboards.
- **README & Status Updates**:
  - Updated `README.md`, `PROJECT_STATUS.md`, and test suite to reflect 39 passing tests (0 failures, 0 errors).

## M2 v1.0 - Core Advisory & Opportunity Modules
- **Skill Gap Analysis Module**:
  - Added `GapSeverity` enum (`SATISFIED`, `MODERATE_GAP`, `CRITICAL_GAP`) and `SkillGapItem` model.
  - Implemented `SkillGapService` calculating quantitative competency deficits against benchmark target (70 pts).
  - Built `SkillGapPanel` featuring target career selector, summary metrics, dual-indicator `SkillBar`, severity filtering, and direct remedial course linkages.
- **Personalized Recommendations Module**:
  - Enriched `RecommendationService.Match` with granular score accessors (`skillScore`, `interestScore`, `academicScore`).
  - Added multi-criteria sorting to `RecommendationService` (Match %, Salary potential, Industry demand, Alphabetical).
  - Built `RecommendationsPanel` featuring search, category tabs, sort dropdown, score component breakdown bars, fit reasons, gap tags, and target trajectory pinning.
- **Course Management Module**:
  - Promoted `Course` to full entity implementing `Searchable` with category, difficulty, duration, skills taught, and progress.
  - Implemented `CourseService` with 12 curated courses, search queries, enrollment tracking, and dynamic skill proficiency boost upon course completion (+15 pts).
  - Built `CoursesPanel` featuring catalog search, category/difficulty filters, enrolled course tabs, interactive progress advancement (+25%, complete), and course dropping.
- **Internship Management Module**:
  - Promoted `Internship` to full entity implementing `Searchable` with `WorkType`, stipend, deadline, required skills, and min CGPA.
  - Added `EligibilityResult` and `InternshipService` with multi-factor eligibility verification (CGPA + 50% skill match) and application lifecycle management (`NOT_APPLIED` -> `APPLIED` -> `INTERVIEWING` -> `OFFERED`).
  - Built `InternshipsPanel` featuring search, arrangement filters, status filters, eligibility tags, application submission, and status simulation.
- **Navigation & Integration**:
  - Updated `AppShell` so all 7 student navigation items load functional interactive panels with zero `ComingSoonPanel` fallbacks.
  - Expanded test suite to 31 automated JUnit 5 tests covering all services, models, and navigation.
  - Rendered reference screenshots in `docs/screenshots/` (`skill_gap.png`, `recommendations.png`, `courses.png`, `internships.png`).

## M1 v1.1 - Public Landing Page
- Added `LandingPagePanel` as the public entrance prior to authentication with 6 structured sections (NavBar, Hero, How It Works, Features, Desktop Product Preview, Footer).
- Integrated with `MainFrame` with bidirectional navigation and added `LandingPageTest`.

## M1 v1
- Initial project, design system, auth, shell, student dashboard, profile, career exploration, mock data, recommendation scoring, tests, docs.
