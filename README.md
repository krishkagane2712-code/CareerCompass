# CareerCompass — Final Master Submission (v1.4)

**One-Stop Personalized Career & Education Advisory System**  
Java 21 · Swing · FlatLaf · Maven · MySQL 8 · JDBC · JUnit 5  

**Submission Version: CareerCompass FINAL v1.4** (Post-Login Scroll Position Resolution & Viewport Anchor Hardening).

---

## Quick Navigation to Documentation

For comprehensive technical documentation, evaluation criteria, and viva preparation, refer to the dedicated markdown files:
- 📘 [FINAL_PROJECT_REPORT.md](file:///c:/Users/ayush/OneDrive/Documents/Desktop/CareerCompass_M1_v1/CareerCompass/FINAL_PROJECT_REPORT.md): Complete formal academic project report (Architecture, Modules, Database, QA, Limitations & Future Scope).
- 🎓 [OOP_CONCEPTS.md](file:///c:/Users/ayush/OneDrive/Documents/Desktop/CareerCompass_M1_v1/CareerCompass/OOP_CONCEPTS.md): Complete OOP concept mapping with classes, interfaces, locations, and practical code examples for viva defense.
- 🗄️ [DATABASE_DOCUMENTATION.md](file:///c:/Users/ayush/OneDrive/Documents/Desktop/CareerCompass_M1_v1/CareerCompass/DATABASE_DOCUMENTATION.md): Detailed 23-table relational database architecture, 3NF normalization, ER diagram, and migration instructions.
- 🧪 [TEST_REPORT.md](file:///c:/Users/ayush/OneDrive/Documents/Desktop/CareerCompass_M1_v1/CareerCompass/TEST_REPORT.md): Complete QA test inventory, 91 automated test cases, live MySQL vs offline verification results, and defect resolution log.
- 🖼️ [docs/ASSETS.md](file:///c:/Users/ayush/OneDrive/Documents/Desktop/CareerCompass_M1_v1/CareerCompass/docs/ASSETS.md): Asset catalog detailing all 39 bundled offline Unsplash images.

---

## Running the Application

### Prerequisites
- **Java Development Kit (JDK) 21** or later.
- **Apache Maven 3.9+**.
- **MySQL Server 8.0+** *(Optional: application automatically activates in-memory fallback if MySQL is offline)*.

### Option 1: Run with Maven (Recommended for Development)
```bash
mvn compile exec:java
```

### Option 2: Run the Packaged Executable JAR
```bash
mvn package -DskipTests
java -jar target/careercompass-0.1.0.jar
```

### Option 3: Run in IntelliJ IDEA / Eclipse / VS Code
- Open the `CareerCompass` directory as a Maven project.
- Set Project SDK / Compiler to **Java 21**.
- Run the main class: `com.careercompass.app.Main`.

---

## Database Configuration (MySQL 8)

CareerCompass connects to a local MySQL 8 database with automatic versioned schema migration (`V1__init_schema.sql`, `V2__seed_demo_data.sql`).

1. Log into your local MySQL server (via MySQL Workbench or CLI) and create the database:
   ```sql
   CREATE DATABASE IF NOT EXISTS careercompass CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```
2. Configure credentials:
   - Copy `db.properties.example` to `db.properties` in the `CareerCompass` folder.
   - Enter your local MySQL username (typically `root`) and password in `db.properties`.
   - Alternatively, configure via environment variables: `CAREERCOMPASS_DB_URL`, `CAREERCOMPASS_DB_USER`, `CAREERCOMPASS_DB_PASSWORD`.
3. Launch the application! All 23 tables and demo accounts are created automatically.

> [!NOTE]
> **Zero-Dependency In-Memory Fallback**: If MySQL 8 is not running, the application's `DaoFactory` transparently activates an in-memory repository (`InMemoryDataStore`). The application never crashes and remains 100% testable and operable in offline demo environments!

---

## Verified Demo Credentials (PBKDF2 Secured)

All accounts are secured with **PBKDF2WithHmacSHA256** (65,536 iterations, unique 16-byte random salt):

| Role | Name | Email | Password | Primary Capabilities |
|:---|:---|:---|:---|:---|
| **Student** | Aarav Deshmukh | `student@careercompass.edu` | `Student@123` | Dashboard, Profile, Career Exploration, Skill Gap Analysis, Recommendations (60/25/15), Courses, Internships |
| **Mentor** | Dr. Meera Kulkarni | `mentor@careercompass.edu` | `Mentor@123` | Mentor Dashboard, Cohort Mentees, Dossiers, Formative Feedback, Milestone Plans, Progress Tracking |
| **Admin** | Rohan Iyer | `admin@careercompass.edu` | `Admin@123` | Admin Telemetry, User Directory, Career CRUD, Course CRUD, Internship CRUD, Audit Logs |

*Quick shortcut: Click the "Use the demo account for this role" link on the sign-in screen to autofill these credentials instantly.*

---

## Automated Test Suite

Run the full automated test suite (87 tests across 17 test classes):
```bash
mvn test
```

- **Live MySQL Connected**: **87 / 87 Passed (100%)**, 0 failures, 0 errors, 0 skipped.
- **Offline Fallback Mode**: **86 / 87 Passed (100%)**, 1 skipped cleanly (`MySqlIntegrationTest`), 0 failures, 0 errors.

---

## Project Structure

```text
CareerCompass/
├── pom.xml                               # Maven project configuration & shaded uber-JAR plugin
├── db.properties.example                 # Template database configuration
├── README.md                             # Master project overview & quick run guide
├── OOP_CONCEPTS.md                       # Comprehensive OOP concept mapping & viva guide
├── DATABASE_DOCUMENTATION.md             # 23-table relational schema & 3NF documentation
├── TEST_REPORT.md                        # Complete test suite execution & defect log
├── FINAL_PROJECT_REPORT.md               # Formal college project report
├── docs/                                 # Additional architectural & asset documentation
│   ├── ARCHITECTURE.md
│   ├── ASSETS.md
│   ├── DATABASE_SCHEMA.md
│   └── DATABASE_SETUP.md
└── src/
    ├── main/
    │   ├── java/com/careercompass/
    │   │   ├── app/                      # Application entry point (Main.java)
    │   │   ├── config/                   # Theme, DatabaseConfig, ConnectionFactory
    │   │   ├── controller/               # MVC Controllers (Student, Mentor, Admin)
    │   │   ├── dao/                      # 12 DAO interfaces and DaoFactory
    │   │   │   ├── jdbc/                 # 12 MySQL 8 JDBC DAO implementations
    │   │   │   └── memory/               # 12 In-Memory DAO implementations & DataStore
    │   │   ├── enums/                    # Strong domain enumerations
    │   │   ├── exception/                # Layered domain exception hierarchy
    │   │   ├── model/                    # Domain models (Person, Student, Mentor, Admin...)
    │   │   ├── service/                  # Business logic services & migration engine
    │   │   ├── ui/                       # Swing UI presentation layer (Refreshable views)
    │   │   │   ├── admin/                # 5 Admin workspace panels
    │   │   │   ├── auth/                 # Login & Registration panels
    │   │   │   ├── components/           # Custom reusable UI widgets & cards
    │   │   │   ├── mentor/               # 4 Mentor workspace panels
    │   │   │   └── student/              # 7 Student workspace panels (Skill CRUD & Profile)
    │   │   └── utils/                    # Ui, ImageUtil, Hashing, Validation
    │   └── resources/
    │       ├── assets/images/            # 39 bundled offline Unsplash images
    │       └── db/migration/             # V1__init_schema.sql & V2__seed_demo_data.sql
    └── test/java/com/careercompass/      # 17 JUnit 5 test classes (81 test cases)
```
*Current test suite: **87 automated tests** across 17 test classes (87 passed with live MySQL 8, 86 passed / 1 skipped cleanly in offline sandbox, 0 failures, 0 errors).*

## Docs

- `PROJECT_STATUS.md` – current progress, milestone breakdown, and roadmap
- `OOPS_IMPLEMENTATION_GUIDE.md` – OOP concepts mapped directly to source code with 4-member allocation, DAO patterns, and viva Q&A
- `docs/DATABASE_SCHEMA.md` – complete 3NF MySQL 8 schema specification with Mermaid ER diagram and table definitions
- `docs/DATABASE_SETUP.md` – database provisioning SQL, configuration guide, credentials, and troubleshooting
- `docs/ASSETS.md` – complete visual asset inventory, file paths, origins, and licensing
- `docs/ARCHITECTURE.md` – architectural tiers, DAO patterns, class diagrams, and design system
- `docs/screenshots/` – visual renders of landing page, student modules, mentor workspace, and admin workspace
