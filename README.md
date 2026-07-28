# JUnit 5 Tutorial for Beginners: Unit Testing a Bank Account in Java

**JUnit 5 tutorial** and hands-on **Java unit testing lab** for college students and new engineers. Learn **JUnit Jupiter**, assertions, and test-driven thinking with a simple `BankAccount` example.

> **Lab 0** in the [Java / Helidon learning path](https://github.com/saurabhahuja71/learning-path#3-java--helidon-microservices) · Audience: beginners · Time: ~30–45 minutes · Level: beginner

## What is this repository?

This is a **beginner-friendly JUnit 5 example project** that shows how to write unit tests in Java for a small domain class (`BankAccount`). You will practice:

- Creating a Maven Java project with **JUnit Jupiter 5**
- Writing `@Test` methods
- Using `assertEquals` and exception expectations
- Testing **deposit**, **withdraw**, and balance rules

Search keywords students often use: *JUnit 5 tutorial*, *Java unit testing for beginners*, *JUnit Jupiter example*, *Maven Surefire tests*, *test-driven development intro*.

## What you will learn

| Skill | Details |
|-------|---------|
| JUnit 5 basics | `@Test`, assertions, test class layout |
| Maven test lifecycle | `mvn test` with Surefire |
| Domain testing | Balance, deposit, withdraw edge cases |
| Clean failures | Why tests fail and how to read stack traces |

## Prerequisites

- **JDK 11+** (17 recommended)
- **Apache Maven 3.8+**
- A terminal and any editor (VS Code, IntelliJ, Eclipse)

## Project structure

```text
junit-labs/
├── pom.xml
├── src/main/java/com/example/BankAccount.java   # class under test
└── src/test/java/com/example/BankAccountTest.java # JUnit 5 tests
```

## Quick start

```bash
git clone https://github.com/saurabhahuja71/junit-labs.git
cd junit-labs
mvn test
```

Expected: all tests in `BankAccountTest` pass (initial balance, deposit, withdraw).

### Run a single test class

```bash
mvn -Dtest=BankAccountTest test
```

## Lab exercises (learn by doing)

1. **Add a test** for depositing a negative amount — expect `IllegalArgumentException`.
2. **Add a test** for withdrawing more than the balance — expect `IllegalArgumentException`.
3. **Refactor** `BankAccount` to reject negative opening balances and cover it with a test.
4. Rename the Maven `artifactId` from `cicd-workshop` to `junit-labs` in `pom.xml` (optional cleanup).

Example exception test (JUnit 5):

```java
@Test
void depositRejectsNonPositiveAmount() {
    BankAccount account = new BankAccount("12345", 1000.0);
    assertThrows(IllegalArgumentException.class, () -> account.deposit(0));
}
```

## How this fits the Java / Helidon track

| Order | Lab | Focus |
|------:|-----|--------|
| **0 (you are here)** | [junit-labs](https://github.com/saurabhahuja71/junit-labs) | Unit testing fundamentals |
| 1 | [helidon-cloudnative-microservice-sample](https://github.com/saurabhahuja71/helidon-cloudnative-microservice-sample) | Helidon MP REST microservice |
| 2 | [helidon-rest-db-connection-demo](https://github.com/saurabhahuja71/helidon-rest-db-connection-demo) | REST + JPA + H2 |
| 3 | [helidon-openapi-demo](https://github.com/saurabhahuja71/helidon-openapi-demo) | OpenAPI / Swagger UI |
| 4 | [helidon-security-demo](https://github.com/saurabhahuja71/helidon-security-demo) | AuthN / AuthZ roles |
| 5 | [helidon-slack-demo](https://github.com/saurabhahuja71/helidon-slack-demo) | External API (Slack) |

Full catalog: **[learning-path](https://github.com/saurabhahuja71/learning-path)**.

## FAQ — JUnit 5 for students

**What is the difference between JUnit 4 and JUnit 5?**  
JUnit 5 (Jupiter) uses `org.junit.jupiter.api`, a modular architecture, and better IDE/Maven support. This lab uses **JUnit Jupiter 5.10**.

**Why do my tests not run?**  
Confirm Surefire is present (this repo includes it) and that test classes are under `src/test/java` and named `*Test.java`.

**Is this only for Helidon?**  
No. JUnit 5 skills apply to Spring Boot, Helidon, plain Java, and Android JVM tests.

## Topics / SEO tags

`junit5` `junit-jupiter` `java` `unit-testing` `maven` `beginner` `tutorial` `college` `tdd` `bank-account-example`

## Author

Maintained for learners by [Saurabh Ahuja](https://github.com/saurabhahuja71) · Hub: [learning-path](https://github.com/saurabhahuja71/learning-path)

## License

Educational sample. Use and modify freely for coursework unless a LICENSE file states otherwise.
