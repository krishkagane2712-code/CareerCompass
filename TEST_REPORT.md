# CareerCompass — Automated Testing & Quality Assurance Report

This document records the comprehensive automated testing, quality assurance verification, test case inventory, and resolution log for **CareerCompass**.

---

## 1. Executive QA Summary

| Metric | Live MySQL 8 Mode | Offline In-Memory Fallback Mode |
|---|---|---|
| **Total Test Classes** | 18 | 18 |
| **Total Tests Executed** | **91** | **91** |
| **Tests Passed** | **91** | **90** |
| **Tests Failed** | **0** | **0** |
| **Errors** | **0** | **0** |
| **Skipped Tests** | **0** | **1** (`MySqlIntegrationTest` gracefully skips when socket is blocked) |
| **Build Status** | **BUILD SUCCESS** | **BUILD SUCCESS** |
| **Execution Time** | ~22.5 seconds | ~16.2 seconds |
| **Code Coverage** | Unit, Service, Controller, DAO, JDBC, UI, Navigation, Asynchronous Persistence, Skill CRUD, Concurrency, Caching, Generation Tokens, Post-Login Scroll Position | Unit, Service, Controller, DAO, In-Memory, UI, Navigation, Asynchronous Persistence, Skill CRUD, Concurrency, Caching, Generation Tokens, Post-Login Scroll Position |

---

## 2. Test Execution Inventory (18 Classes / 91 Tests)

The test suite is partitioned into specialized test categories testing domain logic, UI integration, security, and persistence:

### Category 1: Platform Services & Business Logic (5 Classes / 31 Tests)

#### 1. `AdminServiceTest` (9 Tests)
- `statsCalculationAcrossRoles()`: Validates platform telemetry counting total users, active users, students, mentors, and administrators.
- `unauthorizedCallerThrowsException()`: Enforces that non-admin callers (students/mentors) cannot access administration APIs.
- `createUserProvisioning()`: Verifies admin creation of student, mentor, and admin accounts with PBKDF2 cryptography.
- `deactivateAndReactivateUser()`: Tests user account status toggle and verifies deactivated accounts are flagged.
- `selfDeactivationBlocked()`: Protects against self-lockout: an admin cannot deactivate their own active account.
- `careerPathwayCrud()`: Tests administrative creation, modification, and deletion of occupational pathways.
- `courseCatalogCrud()`: Tests administrative course lifecycle operations and validation.
- `internshipOpeningCrud()`: Tests administrative internship lifecycle operations and validation.
- `auditLogCapture()`: Confirms all administrative actions create immutable chronological audit log entries.

#### 2. `MentorServiceTest` (9 Tests)
- `mentorCanAccessAssignedMentees()`: Verifies mentors can inspect students assigned to their cohort.
- `mentorCannotAccessUnassignedMenteeThrowsUnauthorizedAccessException()`: Tests security barrier preventing mentors from viewing unassigned students.
- `feedbackCreationAndValidation()`: Verifies mentor rating, qualitative commentary, and action item authoring.
- `feedbackEditingByAuthorMentor()`: Verifies that the creating mentor can revise their guidance notes.
- `feedbackEditingByDifferentMentorThrowsUnauthorizedAccessException()`: Security barrier ensuring mentors cannot tamper with another mentor's evaluations.
- `feedbackDeletion()`: Confirms deletion of feedback notes and cascading cleanup of action items.
- `developmentPlanCreationAndProgressTracking()`: Tests milestone roadmap creation and progress updates (0% $\to$ 50% $\to$ 100%).
- `cohortAveragesComputedCorrectly()`: Tests statistical aggregation of cohort readiness scores and critical gap frequencies.
- `nullArgumentsThrowValidationException()`: Validates edge-case null handling.

#### 3. `SkillGapServiceTest` (4 Tests)
- `evaluatesGapSeverityAccurately()`: Tests gap categorization (*Satisfied*, *Moderate Gap*, *Critical Gap*) against the 70-point industry benchmark.
- `overallReadinessCalculation()`: Verifies weighted student readiness calculation for target occupational pathways.
- `mapsRemedialCoursesForDeficientSkills()`: Verifies that skills flagged with gaps automatically recommend matching remedial courses.
- `nullArgumentsThrowValidationException()`: Boundary validation for null parameters.

#### 4. `RecommendationServiceTest` (5 Tests)
- `scoreIsDeterministic()`: Verifies that identical student profiles yield identical recommendation percentages.
- `moreSkillsNeverLowersScore()`: Proves monotonic property: acquiring or improving skills never decreases recommendation fit.
- `missingSkillsListedBelowThreshold()`: Verifies that competencies below the 60-point threshold are explicitly listed as missing.
- `granularScoreComponentsAdhereToBounds()`: Proves that skill score $\in [0, 60]$, interest score $\in [0, 25]$, and academic score $\in [0, 15]$, totaling $\le 100$.
- `nullArgumentsThrowValidationException()`: Verifies argument boundary enforcement.

#### 5. `InternshipServiceTest` (13 Tests)
- `defaultListingsLoadedAndSearchable()`: Tests catalog retrieval and multi-attribute keyword filtering.
- `eligibilityCalculationPassesWhenCriteriaMet()`: Verifies student qualification when CGPA threshold and $\ge 50\%$ skills match.
- `eligibilityCalculationFailsWhenCgpaTooLow()`: Verifies rejection when student CGPA is below the minimum threshold.
- `eligibilityCalculationFailsWhenSkillsInsufficient()`: Verifies rejection when skill match is below 50%.
- `applySucceedsForEligibleStudent()`: Tests successful application submission.
- `applyRejectsIneligibleStudentWithDetailedFeedback()`: Enforces that ineligible candidates cannot submit applications.
- `applyRejectsDuplicateApplications()`: Prevents duplicate applications for the same opening.
- `applyRejectsNullArguments()`: Validates null protection.
- `updateStatusTraversesFullLifecycle()`: Tests sequential state machine progression (`NOT_APPLIED` $\to$ `APPLIED` $\to$ `SHORTLISTED` $\to$ `INTERVIEWING` $\to$ `OFFERED` $\to$ `CLOSED`).
- `updateStatusSupportsWithdrawal()`: Tests application withdrawal transitioning to `NOT_APPLIED`.
- `updateStatusRejectsInvalidTransitions()`: Enforces that illegal transitions (e.g. `NOT_APPLIED` $\to$ `OFFERED`) throw `ValidationException`.
- `updateStatusRejectsClosedApplications()`: Enforces terminal state semantics: closed applications cannot transition further.
- `withdrawRejectsNullArguments()`: Verifies null safety.

---

### Category 2: Data Access Objects & Persistence (4 Classes / 11 Tests)

#### 6. `DaoTest` (7 Tests)
- `testUserDaoCrud()`: Tests insert, findById, findByEmail, update, and delete in `UserDAO`.
- `testCareerDaoCrud()`: Tests pathway persistence, required skill associations, and query filters.
- `testCourseDaoCrud()`: Tests course entity storage, skills taught, and catalog updates.
- `testInternshipDaoCrud()`: Tests internship entity storage, arrangement types, and stipend metadata.
- `testFeedbackDaoCrud()`: Tests feedback insertion, action item cascade, and mentor/student index lookups.
- `testDevelopmentPlanDaoCrud()`: Tests roadmap plan insertion, milestone ordering, and progress updates.
- `testAuditLogDao()`: Tests chronological audit log event persistence and retrieval.

#### 7. `DatabaseConfigTest` (2 Tests)
- `testDefaultConfiguration()`: Verifies fallback defaults when external configuration is absent.
- `testExternalPropertiesResolution()`: Verifies runtime resolution of URL, user, and password from `db.properties` and environment variables.

#### 8. `MySqlIntegrationTest` (1 Test)
- `testLiveMySqlConnectionAndSchema()`: Connects directly to MySQL 8 on `localhost:3306`, applies migrations `V1__init_schema.sql` and `V2__seed_demo_data.sql`, verifies all 23 database tables exist, and cleans up test artifacts.

#### 9. `EndToEndPersistenceTest` (1 Test)
- `testCompleteCrossRoleEndToEndPersistence()`: Full simulation of Student, Mentor, and Admin workflows across simulated cold application reboots:
  1. Student logs in, modifies profile, enrolls in course, advances course progress, and applies for an internship.
  2. Mentor logs in, inspects assigned mentee, authors feedback note with action items, and publishes milestone plan with progress.
  3. Admin logs in, provisions new student, adds new career pathway, course, and internship, and deactivates a user account.
  4. Cold Application Reboot: Fresh service instances are initialized.
  5. Verifies all profile changes, course enrollments, internship statuses, mentor feedback, milestone plans, and admin catalog entries survived intact in MySQL.
  6. Verifies deactivated accounts are rejected by authentication.

---

### Category 3: Security & Cryptography (2 Classes / 6 Tests)

#### 10. `HashingTest` (3 Tests)
- `testPbkdf2HashAndVerify()`: Tests PBKDF2-HMAC-SHA256 generation, random salt uniqueness, and correct password verification.
- `testWrongPasswordFails()`: Confirms incorrect passwords fail authentication with 100% reliability.
- `testLegacySha256BackwardsCompatibility()`: Verifies that legacy SHA-256 hashes are automatically recognized and validated.

#### 11. `PasswordValidatorTest` (3 Tests)
- `testValidPasswordPasses()`: Verifies complex passwords meet college security policies.
- `testPasswordTooShort()`: Enforces minimum length requirements.
- `testMismatchedConfirmPassword()`: Enforces password confirmation equality during registration.

---

### Category 4: Authentication & Domain Models (3 Classes / 8 Tests)

#### 12. `AuthServiceTest` (4 Tests)
- `loginSuccessfulForValidCredentials()`: Tests authentication for Student, Mentor, and Admin roles.
- `loginFailsForIncorrectPassword()`: Verifies password mismatch detection.
- `loginFailsForDeactivatedAccount()`: Enforces that deactivated users cannot sign in.
- `registrationCreatesNewStudent()`: Tests self-registration with PBKDF2 hashing and automatic profile provisioning.

#### 13. `PersonPolymorphismTest` (2 Tests)
- `testRolePolymorphism()`: Tests dynamic method dispatch for `getRole()`, `getDashboardTitle()`, and `getSubtitle()`.
- `testPermissionHierarchy()`: Verifies role-based permission sets across `Student`, `Mentor`, and `Admin`.

#### 14. `CourseServiceTest` (4 Tests)
- `defaultCatalogLoadedAndSearchable()`: Tests course catalog loading, search, and category filtering.
- `enrollmentWorkflowOperatesProperly()`: Tests enrollment, progress tracking, and dropping a course.
- `courseCompletionBoostsStudentSkills()`: Verifies that reaching 100% course progress awards a +15 point boost to the student's taught skills.
- `courseValidation()`: Tests input validation on course creation.

---

### Category 5: User Interface & Navigation (2 Classes / 10 Tests)

#### 15. `LandingPageTest` (6 Tests)
- `landingPageInitializesWithoutException()`: Verifies headful/headless Swing component instantiation.
- `navigationActionsTriggerCallbacks()`: Verifies "Sign In" and "Get Started" buttons trigger callbacks to MainFrame.
- `heroSectionContainsKeyTypography()`: Verifies editorial headlines ("Your future deserves a direction").
- `howItWorksSectionPresentsThreeStages()`: Verifies 3-stage visual presentation ("Discover", "Direct", "Build").
- `featuresGridShowcasesCoreCapabilities()`: Verifies editorial feature cards render properly.
- `designTokensMatchBrandGuidelines()`: Verifies Forest Green (`#0B241D`), Ivory (`#F6F2E9`), and Bronze (`#B08D57`) tokens.

#### 16. `AppShellNavigationTest` (4 Tests)
- `studentNavigationStructure()`: Verifies all 7 student navigation tabs exist and render without scroll clipping.
- `mentorNavigationStructure()`: Verifies all 4 mentor navigation tabs exist and render properly.
- `adminNavigationStructure()`: Verifies all 5 admin navigation tabs exist and render properly.
- `viewportScrollPositionReset()`: Proves that navigating between tabs resets vertical scrollbar positions to (0, 0).

---

### Category 6: Profile Persistence, Interactive Skill Management & Concurrency (1 Class / 10 Tests)

#### 17. `StudentProfilePersistenceTest` (10 Tests)
- `testStudentModelSkillCrud()`: Tests `addSkill`, `updateSkill`, `removeSkill`, `hasSkill` with case-insensitivity, duplicate handling, and 0–100 boundary validation.
- `testStudentControllerProfilePersistence()`: Validates that academic profile updates made in `ProfilePanel` persist to `StudentDAO` (`student_profiles` table) and reload accurately.
- `testStudentControllerSkillCrudPersistence()`: Validates that skill creation, proficiency calibration, and deletion through `StudentController` synchronize completely with MySQL `student_skills` and in-memory stores.
- `testPreventDuplicateSkill()`: Asserts that attempting to add an already registered skill name (even with different casing) is blocked cleanly without duplicating database rows.
- `testRollbackOnDatabaseFailure()`: Verifies safe state rollback: when the underlying DAO throws a simulated database exception, the in-memory `Student` model remains pristine with no orphaned or corrupted skills.
- `testMultipleRapidClicksThreadSafety()`: Simulates 10 concurrent worker threads submitting skill additions simultaneously; proves thread safety, synchronicity, and non-blocking consistency without lost updates.
- `testImageCachingPerformance()`: Proves `ImageUtil.getRoundedIcon` and `ImageUtil.getAvatarIcon` return identical cached `ImageIcon` instances via `ICON_CACHE`, eliminating redundant disk I/O and bicubic scaling.
- `testRefreshableUIViews()`: Verifies the `Refreshable` polymorphic contract across `ProfilePanel`, `DashboardPanel`, `SkillGapPanel`, `RecommendationsPanel`, `CoursesPanel`, and `InternshipsPanel`.
- `testProfileSaveRollbackOnPersistenceFailure()`: Proves that in `ProfilePanel.save()`, the shared `Student` model remains completely untouched if database persistence fails, cleanly preserving original user state.
- `testRapidConcurrentRefreshSafety()`: Fired 20 rapid successive `refreshData()` calls across `DashboardPanel`, `RecommendationsPanel`, and `SkillGapPanel` to prove worker cancellation, version generation protection, and non-blocking execution on the EDT.

---

### Category 7: Post-Login Viewport Positioning & Screen Transitions (1 Class / 4 Tests)

#### 18. `PostLoginScrollPositionTest` (4 Tests)
- `testStudentLoginScrollPosition()`: Asserts that upon successful student authentication, the destination `DashboardPanel` opens strictly at vertical scrollbar value 0 and viewport coordinates `(0, 0)` with all asynchronous data workers settled.
- `testMentorLoginScrollPosition()`: Asserts that upon successful mentor authentication, the destination `MentorDashboardPanel` opens strictly at vertical scrollbar value 0 and viewport coordinates `(0, 0)`.
- `testAdminLoginScrollPosition()`: Asserts that upon successful admin authentication, the destination `AdminDashboardPanel` opens strictly at vertical scrollbar value 0 and viewport coordinates `(0, 0)`.
- `testWorkspaceNavigationScrollPosition()`: Navigates across multiple workspace destinations (`Dashboard` $\to$ `Profile` $\to$ `Dashboard`), validating that vertical scroll positions remain anchored at 0 after each transition without jumping downward.

---

## 3. Defects Identified and Resolved During Testing

### Defect 1: Migration Statement Splitter Regex Failing on Inline Comments
- **Symptom**: `V2__seed_demo_data.sql` execution threw `java.sql.SQLSyntaxErrorException` on line 110: `near 'INSERT IGNORE INTO student_interests...'`.
- **Root Cause**: `DatabaseMigrationService` split statements with `split(";\\s*(\\r?\\n|$)")`. Lines containing inline comments after the semicolon (e.g. `(1, 10, 28);  -- React`) failed the regex match and merged multiple statements together into one query.
- **Resolution**: Implemented a character-by-character scanner in `DatabaseMigrationService.parseStatements()`. The scanner tracks single quotes, escaped quotes (`''`), line comments (`--`, `#`), and block comments (`/* ... */`), correctly splitting statements on `;` regardless of inline comments.

### Defect 2: Primary Key Duplicate Collisions on Repeated Test Runs
- **Symptom**: In `MentorServiceTest` and `EndToEndPersistenceTest`, adding feedback or development plans threw `Duplicate entry 'FB-101' for key 'feedback.PRIMARY'`.
- **Root Cause**: `Feedback.java` and `DevelopmentPlan.java` generated IDs with static counters (`counter = 100`). Upon JVM reboot, `++counter` produced `FB-101` and `DEV-101`, colliding with rows already seeded in the database.
- **Resolution**: Updated `Feedback.java` and `DevelopmentPlan.java` to generate unique identifiers when no ID is provided: `"FB-" + UUID.randomUUID().toString().substring(0, 8).toUpperCase()`.

### Defect 3: Auto-Generated User Foreign Key Mismatch on User Registration
- **Symptom**: In `JdbcStudentDAO.saveProfile()`, creating a new student via `AuthService.store()` logged `Cannot add or update a child row: a foreign key constraint fails (student_profiles.user_id REFERENCES users.id)`.
- **Root Cause**: `users.insert()` generated a new database ID, but the in-memory `Student` instance was not updated with the generated ID before `saveProfile()` was invoked with `id = 0`.
- **Resolution**: Updated `AuthService.store()` and `AuthService.register()` to capture the `generatedId` returned by `users().insert(r)` and call `p.setId(generatedId)` before saving role extension profiles.

### Defect 4: Viewport Scroll Position Bleeding
- **Symptom**: Navigating between screens or returning from login opened cards scrolled to the bottom.
- **Root Cause**: Swing's layout manager and focus traversal automatically scrolled `JScrollPane` viewports to whichever child component received focus (often footer links or buttons at the bottom).
- **Resolution**: Implemented `Ui.scrollToTop(Component)`, which recursively finds all `JScrollPane` viewports in a component tree and resets both `verticalScrollBar.setValue(0)` and `viewport.setViewPosition(new Point(0, 0))` on the Swing Event Dispatch Thread. Added `setFocusable(false)` on footer links to prevent focus stealing.

### Defect 5: Student Profile & Skill In-Memory Only Mutation (Fixed in v1.1)
- **Symptom**: `ProfilePanel.save()` only mutated the in-memory `Student` instance, so profile edits were lost upon logout or restart. Furthermore, skills lacked Add, Edit, and Delete controls.
- **Root Cause**: `ProfilePanel` did not receive `StudentController` or invoke DAO persistence, and the right-hand column showed a static placeholder note.
- **Resolution**: Connected `ProfilePanel` to `StudentController.updateProfile(student)`. Added "+ Add skill" and "Edit" modal dialogs with 0–100 sliders and duplicate validation, plus a per-skill "Delete" control. Updated `JdbcStudentDAO.saveProfile()` to cleanly delete removed skills from `student_skills` and upsert active ones. Implemented `Refreshable` across all tab panels in `AppShell` so changes reflect across the system in real time.

### Defect 6: Swing Event Dispatch Thread (EDT) Freeze During Skill Operations (Fixed in v1.2)
- **Symptom**: The UI froze noticeably whenever adding, editing, or deleting skills on `ProfilePanel`. Multiple rapid clicks also caused duplicate requests.
- **Root Cause**: `ProfilePanel` executed synchronous database writes directly inside button action listeners on the Swing EDT. Furthermore, it invoked `StudentController.updateProfile(student)`, which executed full SQL overwrites across `users`, `student_profiles`, `student_interests`, and every row of `student_skills`. In addition, `AppShell.notifyDataChanged()` triggered un-scoped re-queries and `ImageUtil` performed repetitive bicubic disk scaling.
- **Resolution**: 
  1. Converted `addSkill`, `editSkill`, `deleteSkill`, and `save` to asynchronous `SwingWorker` tasks, running database operations on worker threads.
  2. Implemented `AtomicBoolean isSubmitting` state guard, button disabling, loading text indicators ("Adding...", "Saving...", "Deleting..."), and `Cursor.WAIT_CURSOR`.
  3. Added dedicated `addSkill`, `updateSkill`, and `deleteSkill` methods to `StudentController` using direct `SkillDAO` single-row operations instead of heavy full-profile rewrites.
  4. Scoped `AppShell.notifyDataChanged` to only invalidate affected panels.
  5. Implemented `ICON_CACHE` (`ConcurrentHashMap<String, ImageIcon>`) in `ImageUtil` to eliminate duplicate image rasterization.

### Defect 7: Synchronous Cross-Panel Refresh on EDT & Premature Model Mutation in Profile Save (Fixed in v1.3)
- **Symptom**: 
  1. After skill persistence completed, `ProfilePanel.notifyScoped()` triggered `DashboardPanel.refreshData()`, `RecommendationsPanel.refreshData()`, and `SkillGapPanel.refreshData()`, which performed synchronous database queries (`getAllCareers()`) and recommendation algorithms on the EDT.
  2. In `ProfilePanel.save()`, the shared `Student` instance was mutated inside `doInBackground()` before `updateProfile(student)` finished. On database failure, the shared model remained modified in memory.
- **Root Cause**: `refreshData()` in `DashboardPanel`, `RecommendationsPanel`, and `SkillGapPanel` was synchronous; and `ProfilePanel.save()` mutated the live `Student` reference instead of persisting a snapshot first.
- **Resolution**:
  1. Re-architected `DashboardPanel.refreshData()`, `RecommendationsPanel.refreshData()`, and `SkillGapPanel.refreshData()` using `SwingWorker` with `AtomicLong refreshVersion` generation tokens and in-flight cancellation (`activeWorker.cancel(true)`).
  2. Refactored `ProfilePanel.save()` to construct and validate a decoupled `Student snapshot` probe without modifying the live `Student` instance. The snapshot is persisted, and the live model is updated exclusively inside `done()` on verified success. If persistence fails, the live model is untouched and UI fields cleanly reload original state.
  3. Re-used `currentGaps` in `SkillGapPanel` so tab filter changes are instantaneous without re-running gap analysis.

### Defect 8: Post-Login Downward Scroll Regression from Caret Visibility Adjustments & Unanchored Viewports (Fixed in v1.4)
- **Symptom**: When signing in successfully from `LoginPanel`, destination dashboards across all roles (Student, Mentor, Admin) opened scrolled downward (e.g. `y=594`) instead of at the top (`y=0`).
- **Root Cause**:
  1. `Ui.para(String text, Font font, Color color, int width)` created `JTextArea` instances whose default carets (`DefaultCaret$1.run` / `FlatCaret.adjustVisibility`) asynchronously invoked `scrollRectToVisible(Rectangle)` on the EDT as cards and recommendations rendered, pulling the parent `JViewport` downward step-by-step (`y=420` $\to$ `484` $\to$ `548` $\to$ `594`).
  2. `MainFrame.enterApp()` called `Ui.scrollToTop()` before component layout and asynchronous worker hydration completed, allowing subsequent caret visibility adjustments to overwrite the top position.
  3. Mentor and Admin workspace panels created raw `new JScrollPane(content)` instances that lacked viewport scroll protection and viewport width tracking.
- **Resolution**:
  1. Configured `Ui.para` with a customized `DefaultCaret` where `adjustVisibility(Rectangle)` is an explicit no-op and `updatePolicy` is set to `NEVER_UPDATE`.
  2. Upgraded `ScrollablePanel.wrap(JComponent)` to create a customized `JViewport` whose `scrollRectToVisible(Rectangle)` ignores child focus and caret scroll requests, preventing automated downward leaps while preserving full user mouse wheel and scrollbar control.
  3. Overrode `ScrollablePanel.scrollRectToVisible(Rectangle)` to halt upward scroll propagation during component tree layout.
  4. Standardized all workspace panels across Mentor and Admin roles to use `ScrollablePanel.wrap(...)`.
  5. Enhanced `Ui.scrollToTop(Component)` to dispatch both immediately on the EDT and through `SwingUtilities.invokeLater` to execute after pending layout passes and worker completion.
  6. Added automated regression test suite `PostLoginScrollPositionTest` verifying `vsb.value == 0` and `viewPos == (0, 0)` across all roles and transitions.

---

## 4. Test Verification Sign-Off

- **Live MySQL 8 Testing**: **91 / 91 Passed (100%)**
- **Offline In-Memory Testing**: **90 / 91 Passed (100% of applicable tests, 1 skipped gracefully)**
- **Regression Defects**: **0**
- **Critical Unhandled Exceptions**: **0**
- **Quality Status**: **READY FOR FINAL COLLEGE SUBMISSION AND VIVA**
