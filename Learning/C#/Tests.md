![[Pasted image 20261217233710.png]]
# Units Tests
- **Test pyramid:** many unit tests at the bottom, fewer integration tests in the middle, and a few end-to-end tests at the top.
- Arrange, Act, Assert
- ![[Pasted image 20261217233152.png]]
- ![[Pasted image 20261217233301.png]]
- ![[Pasted image 20261217233355.png]]
- ### 9. TDD in brief

**Red → Green → Refactor:** write a failing test, write the minimum code to pass, then clean up. Benefits are design pressure toward testable code and a safety net. Be honest in the interview: you can value TDD without applying it religiously to everything.
BDD more toward metier
# Integration Tests
**What:** test that **several real components work together**, typically your code plus a real piece of infrastructure (database, HTTP pipeline, message broker). Unit tests with mocks can't catch things like a wrong SQL mapping etc...
how :
	- inmemeory web app
	- containerzed db
# E2E
**What:** test the **entire system as a user would**, through the real entry point, with everything deployed: UI or public API, backend, database


- **Regression testing is a purpose, not a type or level.** Any unit, integration, or E2E test can be a regression test.