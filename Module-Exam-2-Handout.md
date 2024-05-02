**Debugging:** Three methods - Hand tracing. Using print statements and/or drawing to-be-removed assets to reveal the code's behaviour. Using a debugger, such as AI.

**Types of Code Review:**
* **Peer Review:** Code marked for review, reviewed by a peer, feedback shared, author revises, final approval. 
* **Code Walkthrough:** Author preps and presents code to team, discussed line-by-line, team feedback leads to revisions, approval process repeats. 
* **Pair Programming:** Two developers code collaboratively as driver and navigator, regular role swaps, team tests and reviews the final code.

**Review Support Resources: (All of these can be used in any type or review)**
**Checklists:** Guidelines on code quality, documentation, and correctness. **Test Results:** Information from previous or automated tests. **Automated Code Analysis:** Identifies potential software quality issues using tools. **Metrics:** Measures of code quality to pinpoint potential weaknesses.

**Testing: IEEE Definition:** “Software testing is the process of analysing a software item to detect the difference between existing and required conditions (that is, bugs) and to evaluate the features of the software item.”

**Testing Technology: Verification and Validation:** Commonly uses the V-model, applicable across various SDLC models. Tests derive from requirements at different stages, with testing at each level.

**Testing Terminology: Testing Levels-** **Unit Testing:** Isolates and tests individual functions or methods. Tests components individually. **Integration Testing:** Verifies that individual modules, which function correctly in isolation, do not malfunction when combined into larger subsystems. Test that components work together.**System Testing:** Ensures all functional and non-functional requirements are met. **Acceptance Testing:** Checks if the system meets customer expectations.

**Testing Terminology: Artefacts**
- **Test Vector:** Inputs values and parameters used during testing.
- **Test Case:** Conditions, inputs, expected outputs, and steps.
- **Test Result:** Outcome indicating pass or fail.
- **Test Environment:** Conditions under which testing occurs.
- **Test Suite:** Collection of related test cases.

**Test Strategies:** Input Selection: Consider desired and unusual behaviours: Boundary cases, special values (zero), unusual order of interactions, varying constants, different array sizes, and thorough code execution. Identify small glitches alongside obvious errors.

**Black Box Testing:** Unknown internal structure; tests based on requirements using common scenarios and failures.
**White Box Testing:** Known internal structure; includes all black box strategies plus testing specific components and known failure modes.

**Testing: Common Process & Test Case Format**
- **Test Case Components:**
  - **Test ID:** Unique identifier.
  - **Test Objective:** Purpose of the test.
  - **Test Environment/Conditions:** Prerequisites for testing.
  - **Test Steps:** Detailed procedure including test data.
  - **Expected Outcome:** Desired software behaviour.
  - **Actual Outcome:** Observed results during testing.

**Definition of Done:** criteria to determine whether a task is actually completed. The criteria should be generic, i.e. applicable to new tasks/issues

**Test Selection:** **Equivalence Class Partition (ECP):** When all possible inputs are partitioned into equivalence classes (a small number of representative test cases are selected for each class). **Boundary Value Analysis:** Focuses on the conditions at the boundaries of each of the equivalence classes. **Fuzz Testing:** Uses random or invalid inputs to test programs. Used to find subtle bugs.

**Regression Testing** ensures that recent alterations haven't caused unexpected issues or disruptions in the existing software functionality. Like integration tests and functional tests. 

**Unit Testing (Testability):** To avoid making a "big ball of mud," make clear requirements. separation of concerns, modularity.

**Unit Testing: AAA* **Arrange:** Set up the initial state, i.e: values of all relevant variables. Create test input. Define expected outcome. **Act:** Execute the unit under test. **Assert:** Verify that the output (outcome) is what you expected. Raise an error if it did not.

**Regression Testing: At a glance** **Produce:** re-runs tests that have already passed after modifications or updates. Performed manually or with the help of automated testing tools. **Rationale:** Make sure we do not break functionality which was previously working. Ensure that changes do not have unintended consequences. Helps catch and fix defects early on in the development cycle. If a new functionality has been added, a modification or removal, or a change to other components/systems, a regression test should be run.

**Regression Testing: What to test:** Previously executed functional tests. Integration tests to check components still work together. Performance tests to verify that it has not been degraded. Security tests that no vulnerabilities have been introduced. Usability. User acceptance tests.

**Cyclomatic Complexity:** Based on a control-flow graph to determine how complex code is. CC = E - N + 2 (E = edges, N = nodes) 110 acceptable, 1120 moderate, 21 complex.

**Coverage:** How well the test suit covers the system. It's common to measure the percentage of code executed by tests: statement, branching. Coverage ranges from 70-90% for unit tests and 30-50% for system tests. 

**Refactoring:** Fowler's def: A change was made to the internal structure of the software to make it easier to understand and cheaper to modify without changing its observable behaviour. 
  Beck def: A change to the system that leaves its behaviour unchanged, but enhances some non-functional qualities- simplicity, flexibility, understandability, and performance. 

**Fowler's Two Hats:** Adding functions: add new capabilities, add new tests, and get the test working. Refactoring: does not add new features, does not add tests, or restructure code. 

**TDD Cycle:** Write a failing test, write minimum code, run all tests, and refactor the code.

**Mode View Controller:** An architecture pattern that distinguishes between models: encapsulates the data and provides methods to manipulate it. View: Displays the model/data to the user. Controller: Interface between model and user, receives user input, and sends it to the model to update the data. 
**Software Components:** A software component is a modular, reusable and replaceable part of a system. They are designed to: Encapsulate its implementation, Expose only an interface, Be independent.

**Classes:** A class bundles attributes (i.e. variables) and methods (functions) to update those attributes. A class encapsulates data (variables) and functions (methods). A well-designed class provides/defines an interface. Objects are instances of a class that can function independently.

**Coding Guidelines:** In terms of naming, they include using meaningful names, that stick to a naming scheme (camalCase, SNAKE_CASE), and avoid single or double letter names. Good indentations, spacing and brackets. This improves readability. Using informative comments. Following industry practices (keeping code comprehensible and understandable). Reduce bugs, increase safety, avoid dependence on the compiler.