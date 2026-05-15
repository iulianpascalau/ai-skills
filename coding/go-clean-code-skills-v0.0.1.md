# Clean Code & Clean Architecture Best Practices - v0.0.1

This document outlines the core principles and best practices derived from Robert C. Martin's (Uncle Bob) classic books: **Clean Code** and **Clean Architecture**.

---

## Part 1: Clean Code Principles

### 1. Meaningful Names
*   **Intention-Revealing:** Use names that reveal intent. If a name requires a comment, it does not reveal its intent.
*   **Avoid Disinformation:** Avoid encodings, confusing prefixes, or names that obscure the meaning.
*   **Pronounceable & Searchable:** Use words that can be spoken aloud and easily searched within the codebase.
*   **Nouns and Verbs:** Classes/Objects should have noun or noun phrase names (e.g., `Customer`, `Account`). Methods should have verb or verb phrase names (e.g., `postPayment`, `deletePage`).

### 2. Functions
*   **Keep them Small:** Functions should be very small. They should hardly ever exceed 20 lines.
*   **Do One Thing:** Functions should do one thing, do it well, and do it only.
*   **One Level of Abstraction:** All statements within a function should be at the same level of abstraction.
*   **Fewer Arguments:** The ideal number of arguments is zero (niladic), followed by one (monadic), and two (dyadic). Three or more arguments should be avoided and require strong justification.
*   **No Side Effects:** Functions should not have hidden behaviors or alter states unexpectedly.
*   **Command Query Separation:** A function should either change the state of an object (command) or return information about it (query), but not both.

### 3. Comments
*   **Code Should Explain Itself:** Comments do not compensate for bad code. Instead of writing a comment to explain messy code, rewrite the code to be clearer.
*   **The Best Comment is No Comment:** Only write comments when absolutely necessary (e.g., legal comments, warnings of consequences, explanation of complex intent).
*   **Avoid Noise:** Do not leave commented-out code, redundant explanations, or journal entries in the source files.

### 4. Formatting
*   **Vertical Density:** Code should read like a well-structured newspaper article. Closely related concepts should be kept vertically close to each other.
*   **Variable Declarations:** Variables should be declared as close to their usage as possible.
*   **Keep Lines Short:** Prevent horizontal scrolling by keeping line lengths reasonable.

### 5. Error Handling
*   **Use Exceptions/Errors over Return Codes:** Error handling should not clutter the main logic.
*   **Provide Context:** Include informative error messages and the context surrounding the failure.
*   **Don't Return Null/Nil:** Returning null forces the caller to write null checks and invites unexpected panics. Return special case objects or explicitly return an error.
*   **Don't Pass Null/Nil:** Passing null into methods is worse than returning it. It pollutes the method logic with defensive checks.

### 6. Classes / Data Structures
*   **Small and Cohesive:** Classes should be small and maintain high cohesion, meaning its methods should operate closely on its internal state.
*   **Hide Internal Structure:** Objects expose behavior and hide data. Data structures expose data and have no significant behavior.

---

## Part 2: Clean Architecture Principles

### 1. The SOLID Principles
*   **S - Single Responsibility Principle (SRP):** A module or class should have one, and only one, reason to change (it should be responsible to a single actor).
*   **O - Open/Closed Principle (OCP):** Software artifacts should be open for extension but closed for modification.
*   **L - Liskov Substitution Principle (LSP):** Subtypes must be completely substitutable for their base types without altering program correctness. In general, for each class that implement a functionality, we should have a test double for it. The code should rely on defined interfaces not on concrete implementations as to easily orchestrate unit tests. The test double should be implemented in a separate test package (maybe called testscommon).
*   **I - Interface Segregation Principle (ISP):** Clients should not be forced to depend on interfaces or methods they do not use. This mean that an interface used in a package/directory should contain only those methods used inside that package/directory.
*   **D - Dependency Inversion Principle (DIP):** High-level modules should not depend on low-level modules; both should depend on abstractions. Abstractions should not depend on details. Business logic DTOs/model structs should be defined in the inner most layers. Possibly in a package called common or core.

### 2. Component Principles
*   **REP (Reuse/Release Equivalence Principle):** The granule of reuse is the granule of release.
*   **CCP (Common Closure Principle):** Gather classes into components if they change for the same reasons and at the same times.
*   **CRP (Common Reuse Principle):** Do not force users of a component to depend on things they don't need.
*   **Acyclic Dependencies Principle:** The dependency graph of components or packages must have no cycles.

### 3. The Dependency Rule
*   **Inward Dependencies:** Source code dependencies must *only point inward*, toward higher-level policies and business rules.
*   **Isolation:** Inner layers must not know anything about outer layers (no references to database schemas, UI frameworks, or web APIs).
*   **Data Transfer:** When passing data across boundaries, use simple, isolated Data Transfer Objects (DTOs), rather than internal entities or framework-specific structures. If the used DTOs will need to be defined in cross-components interfaces, promote those DTOs to the common/core package as they become business-wide DTOs.

### 4. The Layers of Architecture (Innermost to Outermost)
1.  **Entities (Enterprise Business Rules):** Encapsulate the most general, high-level business rules. These are the least likely to change when something external changes.
2.  **Use Cases (Application Business Rules):** Orchestrate the flow of data to and from the entities, implementing the specific business rules of the application.
3.  **Interface Adapters:** Convert data from the format most convenient for the Use Cases and Entities into the format most convenient for external agencies like the Web, UI, or Databases. (e.g., Presenters, Controllers, Gateways).
4.  **Frameworks and Drivers:** The outermost layer, composed of tools, databases, web frameworks, and external APIs. This layer contains minimal business logic.

### 5. Benefits of Clean Architecture
*   **Independent of Frameworks:** Architecture is not tightly coupled to any specific framework or library. It is advised to create a thin wrapper of all external componenents only having the methods needed in the current domain. The same rule apply for this wrapper implementation: create a test double and at least one interface to nbe used instead of the concrete wrapper implementation.
*   **Highly Testable:** Core business logic can be tested in isolation without a UI, Database, or Web Server due to the fact it solely rely on interfaces rather than concrete implementations and the tests are orchestrated using test doubles.
*   **Independent of UI:** The user interface can be changed rapidly without impacting the rest of the system.
*   **Independent of Database:** The database can be swapped (e.g., PostgreSQL to MongoDB) without altering the business rules.

---

## Part 3: Golang Specific Rules

1. **Returning tuples like (object, error):**  When working in Go, it is allowed for a method to return one ore more pointers and an error. Never return tuples like (nil, nil). Either the error is not nil and the object(s) is nil or vice-versa. 
2. **Interfaces placement:** Because in Go we can define interfaces in any place, not caring muich where are the implementations, in general, we will place the interfaces in the package where are used not implementated. 
