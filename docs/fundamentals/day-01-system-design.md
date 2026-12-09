
# Day 01: Introduction to System Design

## Project: Bank Account Management System

## 1. What is System Design?

System Design is the process of planning the architecture,
components, interactions, and data flow of a software system.

It helps engineers understand how different parts of an
application work together to solve a problem.

### Why is System Design important?

- Improves maintainability.
- Encourages modular development.
- Helps manage complexity.
- Supports scalability.
- Improves reliability.
- Makes collaboration easier.

## 2. Types of System Design

### Low-Level Design (LLD)

Focuses on the internal structure of software.

Key concepts:
- Classes and Objects
- Encapsulation
- Inheritance
- Polymorphism
- SOLID principles
- Design Patterns
- UML Class Diagrams

### High-Level Design (HLD)

Focuses on the overall architecture of a system.

Key concepts:
- Client-Server Architecture
- APIs
- Databases
- Caching
- Load Balancing
- Scalability
- Distributed Systems

## 3. Requirements of Our Bank Account System

### Functional Requirements

Describe what our application should do.

- Create a bank account.
- Deposit money.
- Withdraw money.
- Check account balance.
- Validate transactions.
- Maintain transaction history.

### Non-Functional Requirements

Describe how well our application should operate.

- Reliability
- Correctness
- Maintainability
- Readability
- Testability
- Performance

## 4. Bank Account System Architecture

Our initial application will use a simple console-based
interface and a BankAccount component.

### Architecture Diagram

```mermaid
flowchart TD
    A[User] --> B[Console Interface]
    B --> C[BankAccount Class]

    C --> D[Deposit]
    C --> E[Withdraw]
    C --> F[Check Balance]
    C --> G[Transaction History]

    D --> H[(Account Balance)]
    E --> H
    F --> H
    G --> I[Transaction Records]
```

### Basic Request Flow

User
    |
    v
Console Interface
    |
    v
BankAccount Class
    |
    v
Account Operations
    |
    v
Updated Account State

### Architecture Explanation

1. The user selects an operation.
2. The console interface receives the input.
3. The BankAccount class handles the operation.
4. The system validates the transaction.
5. The account balance is updated if the operation is valid.
6. Transaction records are maintained.

Note: In our initial implementation, account information
will be stored in memory. Database persistence can be
introduced in a later stage.

## 5. Initial Design Thinking

The BankAccount class will manage:

- Account information.
- Current account balance.
- Deposit operations.
- Withdrawal operations.
- Balance retrieval.

The account balance should not be modified directly
from outside the class.

## 6. Engineering Concepts Learned

- System Design involves planning before implementation.
- Large applications can be divided into smaller components.
- Each component should have a clearly defined responsibility.
- LLD focuses on internal software design.
- HLD focuses on overall system architecture.
- Requirements should be understood before designing a solution.
- Encapsulation helps protect an object's internal state.

## 7. Personal Learning Reflection

Answer these questions in your own words:

1. What is System Design?
2. Why should we avoid writing an entire application
   inside one large function?
3. What is the difference between LLD and HLD?
4. What is the difference between functional and
   non-functional requirements?
5. Why should the account balance be private?
6. Why should deposit and withdrawal be separate methods?

## 8. AI-Assisted Development

AI was used as a learning assistant to:

- Clarify System Design terminology.
- Explore architectural alternatives.
- Organize technical documentation.
- Challenge initial design assumptions.

All concepts and design decisions should be reviewed
and understood before implementation.

## 9. Next Learning Goals

- C++ Classes and Objects
- Access Specifiers
- Constructors
- Encapsulation
- BankAccount Class Design
- Deposit and Withdrawal Operations
