### Version Control Systems
* Tracks and manages changes in software code (Git and Subversion are both good to maintain current and historical versions of files, like code and documentation).
* They keep track of what changes have been made, who made these changes, when they were changed, etc.
* This allows to roll back changes when things go wrong, merge code from different developers.

### Git Repository
* Git: a distributed VCS; a storage location for software packages (a repo)
* Think of the git directory (folder) as an upside-down tree, with the trunks being the main dictionary and the branches as its subfolders.
* The main dictionary must be cloned in order for us to work on it; a local copy of the metaphorical trunk.

### Debugging
* Three methods: hand tracing (manually looking through the code line by line).
* Using print statements and/or drawing to-be-removed assets to reveal the code's behaviour.
* Using a debugger, such as AI.

### What makes good code?
* Working and structured code with a modular design.
* Tasteful names that make logical sense.
* Good use of comments.
* Produces the desired outcome.

### Types of Code Review:
* **Peer Review:** Code marked for review, reviewed by a peer, feedback shared, author revises, final approval.
* **Code Walkthrough:** Author preps and presents code to team, discussed line-by-line, team feedback leads to revisions, approval process repeats.
* **Pair Programming:** Two developers code collaboratively as driver and navigator, regular role swaps, team tests and reviews the final code.

### Review Support Resources: (All of these can be used in any type or review)

* **Checklists:** Guidelines on code quality, documentation, and correctness.
* **Test Results:** Information from previous or automated tests.
* **Automated Code Analysis:** Identifies potential software quality issues using tools.
* **Metrics:** Measures of code quality to pinpoint potential weaknesses.

### Testing: IEEE Definition
“Software testing is the process of analysing a software item to detect the difference between existing and required conditions (that is, bugs) and to evaluate the features of the software item.”

### Testing Technology: Verification and Validation
- Commonly uses the V-model, applicable across various SDLC models.
- Tests derive from requirements at different stages, with testing at each level.

### Testing Terminology: Testing Levels
- **Unit Testing:** Isolates and tests individual functions or methods.
- **Integration Testing:** Combines modules to test subsystems. Verifies that individual modules, which function correctly in isolation, do not malfunction when combined into larger subsystems.
- **System Testing:** Ensures all functional and non-functional requirements are met.
- **Acceptance Testing:** Checks if the system meets customer expectations.

### Testing Terminology: Artefacts
- **Test Vector:** Inputs values and parameters used during testing.
- **Test Case:** Conditions, inputs, expected outputs, and steps.
- **Test Result:** Outcome indicating pass or fail.
- **Test Environment:** Conditions under which testing occurs.
- **Test Suite:** Collection of related test cases.

### Test Strategies: Input Selection
- Consider desired and unusual behaviors: Boundary cases, special values (zero), unusual order of interactions, varying constants, different array sizes, and thorough code execution.
- Identify small glitches alongside obvious errors.

### Testing Strategies: White Box vs. Black Box
- **Black Box Testing:** Unknown internal structure; tests based on requirements using common scenarios and failures.
- **White Box Testing:** Known internal structure; includes all black box strategies plus testing specific components and known failure modes.

### Testing: Common Process & Test Case Format
- **Test Case Components:**
  - **Test ID:** Unique identifier.
  - **Test Objective:** Purpose of the test.
  - **Test Environment/Conditions:** Prerequisites for testing.
  - **Test Steps:** Detailed procedure including test data.
  - **Expected Outcome:** Desired software behavior.
  - **Actual Outcome:** Observed results during testing.
