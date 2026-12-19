# CareerCompass — Object-Oriented Programming (OOP) Architecture & Viva Guide

This guide maps every core Object-Oriented Programming (OOP) concept, design pattern, and software engineering principle to its actual implementation in the **CareerCompass** codebase. Use this document for project evaluation, demonstration, and college viva voce defense.

---

## Quick Reference Summary Table

| OOP Principle / Pattern | Primary Classes & Interfaces | Code Location | Demonstrable Feature |
|---|---|---|---|
| **Encapsulation** | `Student`, `Person`, `Course`, `Feedback` | `model/` | Private fields with validated getters/setters & invariant protection |
| **Inheritance** | `Person` $\to$ `Student`, `Mentor`, `Admin` | `model/` | Hierarchical user identity sharing common fields and specialized logic |
| **Abstraction** | `Person`, `Searchable`, 12 DAO Interfaces | `model/`, `dao/` | Contract definitions separating intent from implementation |
| **Runtime Polymorphism** | `Person.getNavigation()`, `Searchable.matches()` | `model/`, `ui/AppShell.java` | Dynamic method dispatch driving role-specific UI and catalog search |
| **Compile-time Polymorphism** | `Student.addSkill(...)`, `InternshipService.updateStatus(...)` | `model/`, `service/` | Method and constructor overloading with differing parameter signatures |
| **Method Overriding** | `getRole()`, `getPermissions()`, `matches()` | `model/Student.java`, `model/Career.java` | Subclass-specific specialization of base class/interface methods |
| **Abstract Classes** | `Person` | `model/Person.java` | Incomplete template defining polymorphic interface for all actors |
| **Interfaces** | `Searchable`, `UserDAO`, `StudentDAO`, etc. | `model/`, `dao/` | Pure contract specification enabling pluggable storage implementations |
| **Composition (Strong Has-A)** | `Student` *-- `Skill`, `Feedback` *-- Action Items | `model/Student.java`, `model/Feedback.java` | Dependent child lifecycle: skills exist only within a student instance |
| **Aggregation (Weak Has-A)** | `Mentor` o-- `Student`, `Course` o-- Skills | `model/Mentor.java`, `model/Course.java` | Independent child lifecycle: students exist even without an assigned mentor |
| **Association** | `Feedback`, `DevelopmentPlan`, `InternshipApplication` | `model/`, `service/` | Multi-entity structural relationship connecting independent actors |
| **Exception Handling** | `CareerCompassException` Hierarchy | `exception/` | Robust checked/unchecked domain error handling with UI notifications |
| **Collections & Generics** | `List<T>`, `Map<K, V>`, `EnumSet<Permission>`, Streams | Throughout services and models | Strongly typed memory storage, sorting, and stream filtering |
| **DAO Pattern** | 12 DAO Interfaces, JDBC & In-Memory DAOs | `dao/`, `dao/jdbc/`, `dao/memory/` | Complete decoupling of domain services from persistent relational storage |
| **Abstract Factory Pattern** | `DaoFactory` | `dao/DaoFactory.java` | Runtime switching between MySQL 8 JDBC and In-Memory repositories |
| **Singleton Pattern** | `SessionManager`, `DaoFactory`, `DatabaseConfig` | `service/`, `dao/`, `config/` | Thread-safe, single-instance global service coordinators |
| **Model-View-Controller (MVC)** | `ui/` (View), `controller/` (Ctrl), `service/` (Model) | Architecture-wide | Clean separation of UI rendering, input handling, and business logic |
| **Finite State Machine** | `ApplicationStatus`, `InternshipService.isValidTransition` | `enums/`, `service/InternshipService.java` | Formal state transition enforcement for internship applications |

---

## 1. Encapsulation

### Concept
Encapsulation bundles data (attributes) and methods operating on that data within a class while restricting direct external access to internal state through `private` access modifiers. It ensures data hiding, maintains object invariants, and enforces business validation on mutable fields.

### Project Implementation
- **File**: `com.careercompass.model.Student` (`src/main/java/com/careercompass/model/Student.java`)
- **File**: `com.careercompass.model.Course` (`src/main/java/com/careercompass/model/Course.java`)
- **File**: `com.careercompass.model.Feedback` (`src/main/java/com/careercompass/model/Feedback.java`)

### Code Example
```java
// Student.java enforces business invariants in setters:
public class Student extends Person {
    private String branch;
    private int year;
    private double cgpa;
    private final List<String> interests = new ArrayList<>();
    private final Map<String, Skill> skills = new LinkedHashMap<>();

    public void setCgpa(double cgpa) {
        if (cgpa < 0.0 || cgpa > 10.0) {
            throw new ValidationException("CGPA must be between 0.0 and 10.0.");
        }
        this.cgpa = cgpa;
    }

    public void setYear(int year) {
        if (year < 1 || year > 4) {
            throw new ValidationException("Year of study must be between 1 and 4.");
        }
        this.year = year;
    }

    // Defensive copy prevents external mutation of internal list
    public List<String> getInterests() {
        return Collections.unmodifiableList(interests);
    }
}
```

### Viva Explanation
> "In `Student.java`, all state fields such as `cgpa`, `year`, and `skills` are marked `private`. External classes cannot set an invalid CGPA like `-2.5` or `12.0` because `setCgpa()` validates that the score remains between 0.0 and 10.0. Furthermore, collection getters return `Collections.unmodifiableList()`, preventing external callers from corrupting the student's internal list of interests without going through domain methods."

---

## 2. Inheritance

### Concept
Inheritance allows a subclass to acquire the fields and methods of a parent class, promoting code reuse and establishing an "Is-A" hierarchical relationship.

### Project Implementation
- **Base Class**: `com.careercompass.model.Person` (`src/main/java/com/careercompass/model/Person.java`)
- **Subclasses**:
  - `com.careercompass.model.Student` (`Student extends Person`)
  - `com.careercompass.model.Mentor` (`Mentor extends Person`)
  - `com.careercompass.model.Admin` (`Admin extends Person`)

### Code Example
```java
// Person.java (Base Class)
public abstract class Person {
    private int id;
    private String fullName;
    private String email;
    private boolean active = true;
    private String avatarPath;

    protected Person(int id, String fullName, String email) {
        this.id = id > 0 ? id : ++sequence;
        setFullName(fullName);
        setEmail(email);
    }
    // Shared getters and setters for id, fullName, email, active, avatarPath...
}

// Student.java (Derived Subclass)
public class Student extends Person {
    private String branch;
    private double cgpa;

    public Student(int id, String fullName, String email, String branch, int year, double cgpa) {
        super(id, fullName, email); // Reuses parent constructor
        setBranch(branch);
        setCgpa(cgpa);
    }
}
```

### Viva Explanation
> "Instead of duplicating common user fields like `id`, `fullName`, `email`, and `avatarPath` across `Student`, `Mentor`, and `Admin`, we defined an abstract parent class `Person`. Subclasses invoke `super(id, fullName, email)` to initialize base properties and add role-specific state such as `cgpa` and `branch` in `Student`, or `expertise` and `yearsOfExperience` in `Mentor`."

---

## 3. Abstraction

### Concept
Abstraction hides complex implementation details and exposes only the essential features and operational contracts. It is realized through abstract classes and interfaces.

### Project Implementation
- **Abstract Class**: `Person` defines abstract hooks: `getRole()`, `getDashboardTitle()`, `getSubtitle()`, `getNavigation()`, `getPermissions()`.
- **Interface**: `Searchable` defines the contract for catalog entities.
- **DAO Interfaces**: 12 segregated interfaces in `com.careercompass.dao` define database operations without exposing SQL or JDBC specifics.

### Code Example
```java
// Abstract Class Contract
public abstract class Person {
    public abstract Role getRole();
    public abstract String getDashboardTitle();
    public abstract String getSubtitle();
    public abstract List<NavDestination> getNavigation();
    public abstract Set<Permission> getPermissions();
}

// Interface Contract
public interface Searchable {
    boolean matches(String query);
}

// DAO Interface Contract
public interface UserDAO {
    Optional<UserRecord> findById(int id);
    Optional<UserRecord> findByEmail(String email);
    List<UserRecord> findAll();
    int insert(UserRecord user);
    boolean update(UserRecord user);
    boolean delete(int id);
}
```

### Viva Explanation
> "The UI sidebar and application shell do not need to know the internal data representation of each user type. They interact strictly with the abstraction `Person`. By calling `person.getNavigation()`, the system receives the navigation destinations appropriate for that user, regardless of whether they are a Student, Mentor, or Admin."

---

## 4. Polymorphism

Polymorphism allows objects of different types to be treated uniformly through a common interface or superclass, exhibiting specialized behaviors at runtime or compile-time.

### A. Runtime Polymorphism (Dynamic Method Dispatch)
- **Mechanism**: Method overriding combined with upcasting to the supertype/interface.
- **Example 1: Dynamic Shell Navigation**:
  In `AppShell.java`:
  ```java
  public AppShell(Person person, Runnable onSignOut) {
      this.person = person;
      // Polymorphic call: Student returns 7 tabs, Mentor returns 4, Admin returns 5
      navigate(person.getNavigation().get(0));
  }
  ```
- **Example 2: Unified Catalog Search**:
  The `Searchable` interface is implemented by `Career`, `Course`, and `Internship`. Each provides a distinct implementation of `matches(String query)`:
  - `Career.matches()` searches across `title`, `industry`, `description`, and `requiredSkills`.
  - `Course.matches()` searches across `title`, `provider`, `category`, and `skillsTaught`.
  - `Internship.matches()` searches across `company`, `role`, `location`, and `requiredSkills`.

### B. Compile-Time Polymorphism (Method Overloading)
- **Mechanism**: Multiple methods in the same class sharing the same name but possessing different parameter types, numbers, or orders.
- **Example in `Student.java`**:
  ```java
  public void addSkill(Skill skill) {
      skills.put(skill.getName().toLowerCase(), skill);
  }

  public void addSkill(String name, int proficiency) {
      addSkill(new Skill(name, proficiency)); // Overloaded convenience method
  }

  public void addSkill(String name) {
      addSkill(name, 20); // Overloaded default proficiency method
  }
  ```
- **Example in `InternshipService.java`**:
  ```java
  public void updateStatus(Internship internship, ApplicationStatus targetStatus) {
      Student current = SessionManager.get().getCurrent() instanceof Student s ? s : null;
      updateStatus(current, internship, targetStatus);
  }

  public void updateStatus(Student student, Internship internship, ApplicationStatus targetStatus) {
      // Validates transition and persists to database
  }
  ```

---

## 5. Composition vs. Aggregation vs. Association

Object relationships in CareerCompass follow strict UML lifecycle semantics:

```mermaid
classDiagram
  class Student
  class Skill
  class Mentor
  class Course
  class Feedback
  class DevelopmentPlan
  class InternshipApplication

  Student "1" *-- "many" Skill : Composition (Dependent Lifecycle)
  Mentor "1" o-- "many" Student : Aggregation (Independent Lifecycle)
  Course "1" o-- "many" Skill : Aggregation (Skills exist independently)
  Mentor "1" -- "1" Feedback : Association
  Student "1" -- "1" Feedback : Association
  Student "1" -- "many" InternshipApplication : Association
```

### A. Composition (Strong "Has-A" Relationship)
- **Definition**: The contained object's lifecycle is strictly bound to the parent object. If the container is destroyed, the child ceases to exist.
- **Example**: `Student` and `Skill`
  ```java
  public class Student extends Person {
      // Skills are composed inside the student instance
      private final Map<String, Skill> skills = new LinkedHashMap<>();
  }
  ```
- **Example**: `Feedback` and its action items:
  ```java
  public class Feedback {
      private final List<String> actionItems = new ArrayList<>();
  }
  ```

### B. Aggregation (Weak "Has-A" Relationship)
- **Definition**: The child object exists independently of the parent container. Destroying the container does not destroy the child.
- **Example**: `Mentor` and `Student` mentees:
  ```java
  public class Mentor extends Person {
      // Mentees exist independently as college students even without a mentor
      private final List<Student> mentees = new ArrayList<>();

      public void addMentee(Student s) {
          if (!mentees.contains(s)) mentees.add(s);
      }
  }
  ```

### C. Association
- **Definition**: A structural relationship connecting two or more independent objects so they can interact.
- **Example**: `Feedback` associates a `Mentor` and a `Student`:
  ```java
  public class Feedback {
      private final String mentorEmail;
      private final String studentEmail;
      private String comments;
      private int rating;
  }
  ```

---

## 6. Exception Handling Architecture

CareerCompass uses a layered custom exception hierarchy extending `RuntimeException` (unchecked domain exceptions) to enforce business boundaries, authorization, and data validation without polluting method signatures with checked `throws` clauses.

```mermaid
classDiagram
  class RuntimeException
  class CareerCompassException {
    <<abstract>>
  }
  class ValidationException
  class AuthenticationException
  class UnauthorizedAccessException

  RuntimeException <|-- CareerCompassException
  CareerCompassException <|-- ValidationException
  CareerCompassException <|-- AuthenticationException
  CareerCompassException <|-- UnauthorizedAccessException
```

### Class Hierarchy
1. `CareerCompassException`: Root domain exception class.
2. `ValidationException`: Thrown when domain constraints are violated (e.g., empty names, negative CGPA, duplicate applications, invalid state transitions).
3. `AuthenticationException`: Thrown when credentials fail, account is inactive, or role is mismatched.
4. `UnauthorizedAccessException`: Thrown when a user attempts an action outside their permitted role (e.g., student invoking admin APIs, or mentor viewing an unassigned student).

### Code Example: Role-Based Boundary Guard
```java
public void verifyAdmin(Person caller) {
    if (caller == null || caller.getRole() != Role.ADMIN) {
        throw new UnauthorizedAccessException(
            "Access Denied: Administrative authority required for this operation.");
    }
}
```

### Safe Resource Cleanup (Try-with-Resources)
Every JDBC database method uses Java's `try-with-resources` construct to guarantee deterministic release of `Connection`, `PreparedStatement`, and `ResultSet` handles even in the event of an unhandled `SQLException`:
```java
try (Connection conn = ConnectionFactory.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setString(1, email);
    try (ResultSet rs = ps.executeQuery()) {
        if (rs.next()) return Optional.of(mapRow(rs));
    }
} catch (SQLException e) {
    LOGGER.log(Level.SEVERE, "Database read failure", e);
}
```

---

## 7. Design Patterns Implemented

### 1. Data Access Object (DAO) Pattern
- **Purpose**: Completely separates persistence infrastructure (SQL queries, JDBC connections, database drivers) from core business logic services.
- **Implementation**:
  - 12 Interfaces in `com.careercompass.dao`
  - 12 JDBC Implementations in `com.careercompass.dao.jdbc`
  - 12 In-Memory Implementations in `com.careercompass.dao.memory`
- **Benefit**: The business services (`AuthService`, `CourseService`, `InternshipService`, `MentorService`, `AdminService`) interact only with DAO interfaces. They do not contain a single line of SQL.

### 2. Abstract Factory Pattern
- **Purpose**: Creates families of related objects (DAOs) without specifying their concrete classes.
- **Implementation**: `DaoFactory` (`com.careercompass.dao.DaoFactory`)
- **Mechanism**:
  ```java
  public synchronized void init() {
      boolean useJdbc = (currentMode == Mode.AUTO) ? ConnectionFactory.isAvailable() : (currentMode == Mode.JDBC);
      if (useJdbc) {
          this.userDAO = new JdbcUserDAO();
          this.studentDAO = new JdbcStudentDAO(this.skillDAO);
          // Wires MySQL 8 JDBC DAOs
      } else {
          this.userDAO = new InMemoryUserDAO(store);
          this.studentDAO = new InMemoryStudentDAO(store);
          // Wires zero-dependency In-Memory DAOs
      }
  }
  ```

### 3. Singleton Pattern
- **Purpose**: Ensures that a class has only one instance and provides a global point of access to it.
- **Implementation**:
  - `SessionManager.get()`: Manages the active authenticated user across the Swing application lifecycle.
  - `DaoFactory.getInstance()`: Manages the active DAO suite and database connection state.
  - `InMemoryDataStore.getInstance()`: Maintains the offline mock repository.
- **Mechanism**:
  ```java
  public final class SessionManager {
      private static final SessionManager INSTANCE = new SessionManager();
      private Person current;

      private SessionManager() {} // Private constructor prevents instantiation

      public static SessionManager get() { return INSTANCE; }
  }
  ```

### 4. Model-View-Controller (MVC) Pattern
- **Model**: Domain entities (`Student`, `Career`, `Course`, `Feedback`), DAOs, and business services.
- **View**: Swing panels (`LandingPagePanel`, `DashboardPanel`, `MentorFeedbackPanel`, `AdminUserManagementPanel`).
- **Controller**: Controller classes (`StudentController`, `MentorController`, `AdminController`) bridging user inputs, calling services, and updating views.

### 5. Finite State Machine (FSM / State Pattern)
- **Purpose**: Controls and validates state transitions for internship applications.
- **Implementation**: `InternshipService.isValidTransition(ApplicationStatus current, ApplicationStatus target)`
- **Valid Transitions**:
  - `NOT_APPLIED` $\to$ `APPLIED`
  - `APPLIED` $\to$ `SHORTLISTED`, `WITHDRAWN`, `NOT_APPLIED`
  - `SHORTLISTED` $\to$ `INTERVIEWING`, `OFFERED`, `CLOSED`
  - `INTERVIEWING` $\to$ `OFFERED`, `CLOSED`
  - `OFFERED` $\to$ `CLOSED`
  - `CLOSED` $\to$ None (terminal state)

---

## 8. Viva Voce Q&A Preparation

### Q1: Why did you choose an abstract class for `Person` instead of an interface?
> **Answer**: "`Person` defines common state attributes (`id`, `fullName`, `email`, `active`, `avatarPath`) and provides fully implemented validation logic for their getters and setters. Since interfaces cannot hold mutable instance fields, an abstract class is the proper OOP choice to share code and state across `Student`, `Mentor`, and `Admin` while leaving role-specific behaviors abstract."

### Q2: What is the difference between Composition and Aggregation in your project?
> **Answer**: "Composition represents a strong ownership relationship with co-dependent lifecycles: a `Student` composes their `Skill` ratings. If the student profile is deleted, their skill ratings have no meaning and are deleted as well. In contrast, Aggregation represents a weak relationship: a `Mentor` aggregates `Student` mentees. If a mentor leaves or is unassigned, the students still exist independently in the college system."

### Q3: How does your application prevent SQL injection attacks?
> **Answer**: "All 12 JDBC DAO implementations strictly use parameterized `PreparedStatement` queries. Values are bound using typed setters (e.g. `ps.setString()`, `ps.setInt()`). User inputs are never concatenated directly into SQL query strings, making SQL injection mathematically impossible."

### Q4: How is password security implemented?
> **Answer**: "We do not store passwords in plain text or use weak MD5/SHA-1 algorithms. We use `PBKDF2WithHmacSHA256` with 65,536 iterations and a cryptographically secure 16-byte random salt generated via `SecureRandom`. To verify passwords, we hash the candidate input with the stored salt and perform a constant-time comparison using `MessageDigest.isEqual` to prevent timing attacks."

### Q5: How does your application behave if MySQL server is offline?
> **Answer**: "Our `DaoFactory` implements a graceful fallback mechanism. At startup, `ConnectionFactory.isAvailable()` sends a lightweight ping to the database. If MySQL is unreachable, the system automatically wires `InMemoryDataStore` backed by 12 in-memory DAOs. The user can still log in with demo accounts, explore careers, run skill gap analysis, and test all features without experiencing application crashes."
