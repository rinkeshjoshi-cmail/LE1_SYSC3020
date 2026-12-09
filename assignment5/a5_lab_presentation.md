---
title: "SYSC 3020: Introduction to Software Engineering"
sub_title: "Assignment 5: Testing the Design (Partitions, Coverage & Regression) · Lab Walkthrough"
author: "Rinkesh Joshi · rinkeshjoshi@cmail.carleton.ca"
theme:
  name: catppuccin-latte
---

SYSC 3020: Introduction to Software Engineering
===

### Assignment 5: Testing the Design (Partitions, Coverage & Regression) · Lab Walkthrough

**Fall 2026**

**TA:** Rinkesh Joshi · rinkeshjoshi@cmail.carleton.ca

**Lab:** LE1 · Wednesday, December 2, 2026 · 2:35 PM to 5:25 PM

**Room:** Mackenzie Building 4233

**Assignment due:** Friday, December 11, 2026 by 11:59 PM

**Weight:** 8% of final grade · graded out of 16

<!-- end_slide -->

The Three Tasks at a Glance
===

<!-- column_layout: [1, 1, 1] -->

<!-- column: 0 -->

### Task A
## Partitions

Design tests from the
**requirements**.

- **A1:** the Observer rule
  in `Level` (won / lost)
- **A2:** one numeric rule
  of the core logic
- Characteristics, blocks,
  one test per block
- On-point and off-point
  of every boundary

**Output:** test cases
+ JUnit tests

<!-- column: 1 -->

### Task B
## Coverage

Look at the same tests
from the **code** side.

- JaCoCo instruction and
  branch coverage
- Two classes: `Level` and
  the class of your A2 rule
- Every uncovered branch:
  a new test, or a reason
- Numbers after Task A
  and after Task B

**Output:** coverage table
+ one line per branch

<!-- column: 2 -->

### Task C
## Regression

Use **Git and CI** to keep
the tests running.

- **C1:** set up CI
  (GitHub Actions)
- **C2:** one fault becomes
  a test (red, then green)
- **C3:** one change:
  regression or obsolete
  test?

**Output:** workflow, Git
and CI evidence

<!-- reset_layout -->

Plus **Sprint 5** in **Jira** across all tasks (planning, stand-ups, board, review + retro).

**Order of the work:** C1 (CI) → Task A → Task B → C2 → C3 → tag `a5-submission`

<!-- end_slide -->

What You Submit
===

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Deliverables (one per team, on Brightspace)

1. **test-report.pdf**, exported from Confluence
   - Partitions and boundaries (Task A)
   - Coverage (Task B)
   - Regression (Task C)
   - Team & process (roles, retro, AI Usage note)

2. **GitHub repository link**, with the submitted
   version tagged `a5-submission` and
   all TAs added so that it opens

3. **Jira board link**, with the instructor
   and all TAs added so that it opens

These three items only.

<!-- column: 1 -->

### Penalties to Watch

- Missing test-report.pdf → **−3 marks**
- Repository link we cannot open → **−3 marks**
- Jira link we cannot open → **−3 marks**
- **No late penalty this time.** One grace day
  (24 hours after the deadline), and
  nothing is accepted after it
- Individual: a week without both of its
  stand-up comments → **−1 mark** (max −2)

### Presentation

A random sample of students may be asked
to present. It must match what you submitted.
Can't explain it → affects your individual grade.

<!-- reset_layout -->

Adjustments are applied in this order: rubric total minus missing items, presentation result (if selected), your stand-up deduction.

<!-- end_slide -->

Grading Rubric: Quick View
===

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Partitions and Boundaries (4 pts)
Observer and one numeric rule, each with complete
and disjoint blocks, one test per block, correct
on-point and off-point tests, an **exact expected
value** in every test, and your choices stated
(preconditions, the move after the level is won).

### Coverage (4 pts)
Instruction and branch coverage of both classes
after Task A and after Task B. Every uncovered
branch tested or explained, with code references
for the unreachable ones.

<!-- column: 1 -->

### Regression with Git and CI (4 pts)
CI set up **first**. The defect report, red-then-green
screenshots with the failing log line, `git log` and
a reviewed PR. Every failing test after the change
classified with evidence. All tests green in CI.

### Process & Reporting (4 pts)
Jira board current with real sprint activity
(roles rotated, role labels, stand-up tasks).
Clean reviewed-PR workflow with green CI.
Retrospective and AI usage note present.
Report complete and correctly formatted.

<!-- reset_layout -->

| Score Range | Meaning |
|---|---|
| 14-16 | Excellent work |
| 10-13 | Good work |
| 6-9 | Some improvement needed |
| 0-5 | Much improvement needed |

Each criterion scores 0 to 4. It scores 0 only if the work for it is missing entirely.

<!-- end_slide -->

From A4 to A5: What Changes
===

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Reuse from Earlier Assignments

- **SRS** (Assignment 1): every test case cites a
  requirement ID
- **A4 report**: your Observer write-up (if you
  did it), code references, and your RFC
  (a candidate change for C3)
- Code reference format of A4: file path,
  class and method, line numbers
- Same Jira space and accounts, stand-up tasks
  and role labels as in A4
- JDK 11 and the same starter code

<!-- column: 1 -->

### New or Different

- You **write code**: JUnit tests in `src/test/java`
- Your team needs its **own GitHub repository**
  (private), with pull requests and reviews
- **CI** (GitHub Actions) runs the tests on every push
- Report is now **test-report.pdf**.
  No `uml-sources.zip`
- The repository link is a graded item
- `./gradlew test`, not `build` or `check`
- No late penalty: one grace day, then closed
- For a JUnit test, the code reference is the
  test class and method

<!-- reset_layout -->

<!-- end_slide -->

Before You Start › Lecture Notes
===

### Everything is under **Lecture 9** on Brightspace. Use its vocabulary

| Document | Slides | Use it for |
|---|---|---|
| **Software Testing** | 9: test case, oracle · 14-15: good tests | every test you write |
| | 17-18: equivalence partitioning · 20-22: boundary values | Task A |
| | 36-37: test doubles (stub, fake, mock) | A1, the observer mock |
| | 30-34: statement and branch coverage | Task B |
| | 39-40: regression, every fixed fault becomes a test · 41: CI | Task C |
| **Guides for JUnit** | 4: annotations · 5: assertions | writing the tests |
| | 6: `assertThrows` · 7: parameterized tests | |

**Channel File 291 Incident: Root Cause Analysis** (whole document): why boundaries matter.

<!-- pause -->

### Two things to watch

- **Guides for JUnit**, slides 10 and 12: the Bank example is written the JUnit 4 way
  (`assertTrue("message", ...)`, `thrown.expect(...)`). JPacman has **JUnit 5**: the message
  goes last, and exceptions are checked with `assertThrows` (slide 6)
- **Software Testing**, slide 41: the workflow there ends with `./gradlew test`. JPacman opens
  a window, so use the handout's last line (`xvfb-run ...`) instead

Not in the lecture notes: reading a JaCoCo report, the Mockito calls, Git branches and pull requests.
The handout and the links on the next slide cover them.

<!-- end_slide -->

Before You Start › References & Links
===

### Named in the handout

1. JaCoCo documentation: https://www.jacoco.org/jacoco/trunk/doc/
2. JaCoCo coverage counters: https://www.jacoco.org/jacoco/trunk/doc/counters.html
3. GitHub Actions: https://docs.github.com/en/actions
4. Protected branches: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches

### From the Software Testing slides (References)

5. Mockito: https://site.mockito.org/
6. M. Fowler, Continuous Integration: https://martinfowler.com/articles/continuousIntegration.html

### Extra

7. Google Testing Blog, Code Coverage Best Practices: https://testing.googleblog.com/2020/08/code-coverage-best-practices.html

<!-- pause -->

| Link | Use it for | Careful |
|---|---|---|
| **2** Counters | what an instruction and a branch are | it describes the newest JaCoCo. JPacman uses 0.8.3 |
| **4** Protected branches | keeping Merge disabled until green | not enforced for a private repo on a free plan |
| **5** Mockito | `mock`, `verify`, `times`, `never` | JPacman has Mockito 2 (see the Mockito slide) |
| **7** Google blog | why there is no target percentage | background only |

<!-- end_slide -->

Sprint 5 › Run It in Jira
===

### Day 1: Sprint planning

- Once A4 is submitted, complete Sprint 4 (Board → **Complete sprint**), then plan Sprint 5
- Create the epic **A5: Testing the Design** (a new epic, same Jira space)
- Break it into tasks and assign each: at least C1, A1, A2, B, C2 and C3.
  **Each task's key goes into its branch name and commit messages** (see *One Branch per Jira Issue*)
- Create the **four stand-up tasks** (next slide)
- **Create Sprint** → drag all the tasks in → one-line **sprint goal** → **Start Sprint** (end date = the due date)
- Tag every work item with its assignee's **role label** (Jira Guide › Jira 5):
  `role-ProductOwner` · `role-ScrumMaster` · `role-QALead`

<!-- pause -->

### Rotate roles (no one keeps a role two sprints running)

| Member | Sprint 1 (A1) | Sprint 2 (A2) | Sprint 3 (A3) | Sprint 4 (A4) | Sprint 5 (A5) |
|---|---|---|---|---|---|
| A | Product Owner | Scrum Master | QA Lead | Product Owner | **Scrum Master** |
| B | Scrum Master | QA Lead | Product Owner | Scrum Master | **QA Lead** |
| C | QA Lead | Product Owner | Scrum Master | QA Lead | **Product Owner** |

<!-- pause -->

### During the sprint + last day

- Move tasks **Backlog → In Progress → Done** as you work. The board history is graded
- Last day (December 11): each member shows the others the tests they wrote, then
  3 bullets (keep / change / try) in the **Team & process** section
- The instructor (kahani@sce.carleton.ca) and all TAs stay added to the Jira space

<!-- end_slide -->

Sprint 5 › Stand-ups: Four Tasks, One Comment Each
===

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Create these four tasks (in the sprint)

```
Epic  A5: Testing the Design
├─ Task  A5 – Standup 1
├─ Task  A5 – Standup 2
├─ Task  A5 – Standup 3
├─ Task  A5 – Standup 4
├─ Task  C1: set up CI
└─ …
```

### Each comment (name + date, then three lines)

```
Sam (QA Lead), <date>
Done:    merged the CI workflow.
Doing:   blocks for the Observer rule.
Blocked: my mock is called twice.
```

<!-- column: 1 -->

### The rule (handout)

- Every member posts **at least one comment
  under each of the four tasks**
- From your own account
- On four different days: Standup 1 and 2 in
  Week 1, Standup 3 and 4 in Week 2
- A comment counts for the week of the date
  it is posted. Comments on the grace day
  count for Week 2

### What we count

3 members × 4 tasks = **12 comments**, minimum.
A week in which you did not post under both of
its stand-up tasks, on two different days, costs
you 1 mark of your own (at most 2).

### Good to know

- The four stand-up tasks need **no role label**
- A missing stand-up does not lower the team's
  process score. It only costs the member

<!-- reset_layout -->

<!-- end_slide -->

Setup › Your Team Repository
===

One member creates a **new, empty, private** repository on GitHub and pushes the starter to it.

```bash
git clone https://github.com/SYSC3020-F2026/sysc-termproject-starter
cd sysc-termproject-starter
git remote set-url origin https://github.com/YOUR-TEAM/YOUR-REPO.git
git push -u origin main
```

<!-- pause -->

- **Clone it.** Do not download the ZIP: you need the Git repository
- **Do not fork it.** A fork sends its pull requests to the starter, and has GitHub Actions turned off
- **Empty** means no README, no .gitignore and no licence when you create it on GitHub.
  Otherwise the push is rejected
- Already have a clone from the earlier assignments? Run `git pull` in it first, then the last two commands

<!-- pause -->

### Add people (Settings → Collaborators)

- Your two teammates
- **All TAs:** `rinkeshjoshi-cmail` (Rinkesh, rinkeshjoshi@cmail.carleton.ca), `Ghinwa28` (Ghinwa,
  GhinwaYassin@cmail.carleton.ca) and `hongbo713` (Hongbo)

The other two members then clone **your team's** repository, not the starter.

<!-- end_slide -->

Setup › Create the Empty Repository
===

GitHub → **+** (top right) → **New repository**. Private, and nothing added: no README, no .gitignore, no licence.

![image:width:70%](images/a5/01_new_repo.png)

<!-- end_slide -->

Setup › Add Your Teammates and the TAs
===

Your repository → **Settings** → **Collaborators** → **Add people**. Only the owner of the repository sees Settings.

![image:width:70%](images/a5/02_collaborators.png)

<!-- end_slide -->

Setup › Why Not a Fork
===

A pull request opened from a fork goes to the **starter** unless you change it. Look at the base repository.

![image:width:80%](images/a5/10_fork_pr_base.png)

<!-- end_slide -->

Setup › Build and Run the Tests
===

You need **JDK 11** (`java -version`). Gradle 5.3 fails with Java 17 or 21. Run everything in the project root.

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Windows

```bash
# all tests (JPacman's and yours)
.\gradlew.bat test
```

<!-- column: 1 -->

### macOS

```bash
# all tests (JPacman's and yours)
./gradlew test
```

<!-- reset_layout -->

```bash
# one test class of yours (Windows: .\gradlew.bat in place of ./gradlew)
./gradlew test --tests "*TimerTest" -x defaultTest -x jacocoTestReport
```

<!-- pause -->

### What to expect

- Your tests go under `src/test/java`. JUnit 5, Mockito and AssertJ are already in the build
- `./gradlew test` also runs the tests that came with JPacman (`src/default-test`).
  One of them (`LauncherSmokeTest`) opens the game window for a few seconds. This is normal
- `-x defaultTest` skips the JPacman tests. `-x jacocoTestReport` skips the coverage report
- When a test fails, the console only names the test and the line.
  The expected and actual values are in `build/reports/tests/test/index.html`
- **Windows PowerShell:** `&&` does not work. Type the two commands on separate lines
  (`git switch main`, then `git pull`), or use Git Bash

<!-- end_slide -->

How You Work › One Branch per Jira Issue
===

### The same steps for every task

```
Jira issue PAC-12 ──▶ branch PAC-12-timer-tests ──▶ commits "... (PAC-12)" ──▶ push
        ──▶ pull request ──▶ CI check green ──▶ a teammate reviews ──▶ merge into main
```

`PAC` is only an example. Use the key of **your** Jira space (Jira Guide › Jira 1).

<!-- pause -->

```bash
git switch main && git pull               # start from the latest main
git switch -c PAC-12-timer-tests          # one branch per Jira issue
# write src/test/java/.../TimerTest.java
./gradlew test --tests "*TimerTest" -x defaultTest -x jacocoTestReport
./gradlew test                            # run the whole suite
git add src/test/java/.../TimerTest.java
git commit -m "Add tests: timer rings once on last second (PAC-12)"
git push -u origin PAC-12-timer-tests
# on GitHub: "Compare & pull request" -> wait for the green check
#   -> a teammate reviews and approves -> "Merge pull request"
git switch main && git pull               # get the merged tests
git branch -d PAC-12-timer-tests          # delete the local branch
```

<!-- pause -->

- **Every test** added to `main` goes through a pull request, a review by a teammate, and a green check
- **Commit messages:** imperative mood, and say why. `Add test: tax is added once` is good,
  `fix`, `update` or `stuff` are not
- Name each JUnit test after what it checks, and give its code reference (test class and method) in the report

<!-- end_slide -->

Task C1 › Set Up CI First
===

C1 comes **before Task A**: a pull request shows a red or green check only after the workflow is in `main`.

### `.github/workflows/tests.yml`

```yaml
name: tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '11'
      - run: xvfb-run ./gradlew test jacocoTestReport
```

The last line, `- run: xvfb-run ./gradlew test jacocoTestReport`, is **a single line**. Copy the workflow from the
handout (Task C1). If the last line is split in two, the YAML is invalid and the workflow does not run.

<!-- pause -->

- `xvfb-run` gives GitHub's computer a virtual screen. Without it every run is red with a `HeadlessException`
- Your copy already has this file? Then you do not add it: push, open the **Actions** tab, check the run is green

<!-- end_slide -->

Task C1 › Add the Workflow Through a Pull Request
===

```bash
git switch main && git pull
git switch -c PAC-10-ci
mkdir -p .github/workflows
# Windows: mkdir .github\workflows
# save the file as .github/workflows/tests.yml
git add .github/workflows/tests.yml
git commit -m "Add CI: run all tests on every push (PAC-10)"
git push -u origin PAC-10-ci
# on GitHub: open the pull request,
#   the check "tests / test" runs
#   -> wait for green -> review -> merge
```

<!-- pause -->

- From now on, merge a pull request **only when its check is green**
- Branch protection (owner only): Settings → Branches → rule for `main` → **Require status checks to pass
  before merging** → choose the check `test`. Not offered, or not enforced? Then the team simply waits for green
- A run that fails only in `LauncherSmokeTest` or `StartupSystemTest`: click **Re-run jobs** once

<!-- end_slide -->

Task C1 › The Green Check on a Pull Request
===

The check starts by itself when the pull request is opened. Merge only when you see this.

![image:width:70%](images/a5/03_pr_green.png)

It says 2 checks because the workflow runs once for the push and once for the pull request.

<!-- end_slide -->

Task C1 › Branch Protection
===

Settings → Branches → add a branch protection rule. Branch name pattern: `main`. Then tick the box and choose `test`.

![image:width:70%](images/a5/04_branch_protection.png)

Read the warning: with a free account, GitHub does not enforce the rule on a private repository.

<!-- end_slide -->

Task A › The Vocabulary and the Test Case Template
===

### Words you need (Software Testing, slides 17-20)

| Word | Meaning |
|---|---|
| **Characteristic** | a question about the input (How many pellets are left before the move?) |
| **Blocks** | the possible answers. Complete (no gaps) and disjoint (no overlaps) |
| **Invalid block** | inputs the code must reject. Test it alone, with valid values for everything else |
| **On-point** | the value written in the condition |
| **Off-point** | the closest value on the other side, the one that flips the condition |

<!-- pause -->

### Every test case, one row in the report (Software Testing, slide 9)

| Pre-state | Inputs | Expected result (the oracle) | Requirement ID |
|---|---|---|---|
| 1 second left | one `tick()` | `ring()` exactly once | the SRS ID |

(The row is the handout's made-up Timer example.)

<!-- pause -->

### Which requirement ID?

- Cite the requirement of **your SRS** that the test checks
- Your SRS has a related requirement, but it does not state the exact behaviour (for example, it says the level
  ends when the last pellet is eaten, but not that each observer is notified exactly once)? Cite that ID and
  take the exact expected result from the assignment. You do not need a new SRS entry

<!-- end_slide -->

Task A1 › The Observer Rule in the Code
===

`Level` tells its observers when the level is won or lost. This is the rule you test.

```java
// level/Level.java
private void updateObservers() {                    // :265
    if (!isAnyPlayerAlive()) {                      // :266
        for (LevelObserver observer : observers) {
            observer.levelLost();                   // :268
        }
    }
    if (remainingPellets() == 0) {                  // :271
        for (LevelObserver observer : observers) {
            observer.levelWon();                    // :273
        }
    }
}
```

<!-- pause -->

### When does `Level` call it?

- At the end of **every move** (`Level.move`, line 193), also when the move was blocked by a wall
- But only if the level is in progress: before `start()`, `move()` returns at once (line 177)
- Once in `start()` itself (line 208)

<!-- pause -->

### What you need from it

- `LevelObserver` is an interface nested in `Level` (line 361), with `levelWon()` and `levelLost()`
- `level.addObserver(...)` registers an observer (line 118)
- `level.remainingPellets()` counts the pellets on the board (line 299): use it for your exact value

<!-- end_slide -->

Task A1 › Characteristics, Blocks and the Boundary
===

### Step 1: write the characteristics of the rule

The handout gives three examples of questions:

- How many pellets are left before the move?
- Does the move eat a pellet?
- Is a player still alive after the move?

### Step 2: give the blocks of each characteristic, and one test per block

| Characteristic | Blocks | Expected notification |
|---|---|---|
| Pellets left before the move | *...yours...* | *...* |
| *...* | *...* | *...* |

<!-- pause -->

### Step 3: the boundary of the won condition

Count the pellets **before** the move. The condition is: pellets left after the move = 0.

| | Pre-state | Input | Expected |
|---|---|---|---|
| **On-point** | 1 pellet left | a move that eats a pellet | won |
| **Off-point** | 2 pellets left | a move that eats a pellet | not won |

<!-- pause -->

- A test may use one block from each characteristic at the same time, and may also count as a boundary test
- You do not need every combination. You need **every block used by at least one test**
- Each test checks the mock **and** one exact value (for example, `remainingPellets()` goes from 2 to 1)

<!-- end_slide -->

Task A1 › Build a Real Level
===

JPacman's own `LevelTest` mocks everything, so do not copy it. Build a small level from a text map:
`#` is a wall, `P` the player's start, `.` a pellet, a space is empty ground.

```java
private final PacManSprites sprites = new PacManSprites();

private Level makeLevel(String... rows) {        // e.g. makeLevel("#P..#")
    LevelFactory levels = new LevelFactory(sprites,
            new GhostFactory(sprites), new DefaultPointCalculator());
    MapParser parser = new MapParser(levels, new BoardFactory(sprites));
    return parser.parseMap(Arrays.asList(rows));
}

// in a test:
Level level = makeLevel("#P..#");                // 2 pellets, no ghosts
Player player = new PlayerFactory(sprites).createPacMan();
level.registerPlayer(player);                    // put the player on P
level.addObserver(observer);                     // the mock
level.start();
level.move(player, Direction.EAST);              // eats one pellet
```

<!-- pause -->

**Imports:** `nl.tudelft.jpacman.level.*`, `board.BoardFactory`, `board.Direction`, `npc.ghost.GhostFactory`,
`points.DefaultPointCalculator` and `sprite.PacManSprites` (all under `nl.tudelft.jpacman`), and `java.util.Arrays`.

<!-- pause -->

- All rows of a map must have the same length
- The board wraps around. On a one-row map, a move `NORTH` or `SOUTH` lands on the same square.
  Need a wall above and below? Use three rows: `makeLevel("####", "#P.#", "####")`
- A real player loads its images, which needs a screen. Fine on your laptop and on CI (`xvfb-run`)

<!-- end_slide -->

Task A1 › Mockito: Check the Observer
===

A **mock** records the calls it receives, so that you can check them after the input
(Software Testing, slide 36). Mockito is already in the build.

```java
import static org.mockito.Mockito.*;

Level.LevelObserver observer = mock(Level.LevelObserver.class);
level.addObserver(observer);
// ... the input (start the level, move the player) ...

// Case 1: a move that should WIN the level
verify(observer, times(1)).levelWon();     // called exactly once
verify(observer, never()).levelLost();     // not called

// Case 2: an ordinary move, play continues (a separate test)
verifyZeroInteractions(observer);          // nothing called at all
```

<!-- pause -->

- Case 1 and Case 2 are **two different tests**. Each test uses the checks that match its own expected result
- **`times(1)`, not `atLeastOnce()`**: a notification sent twice is a fault your test must catch
- JPacman has Mockito 2: use `verifyZeroInteractions`. The newer name `verifyNoInteractions` does not exist here
- **Mock only the observer.** `Level`, the board and the player must be real objects. Otherwise your test checks nothing
- The mock only sees calls made **after** `addObserver`

<!-- end_slide -->

Task A1 › A Started Test
===

The handout's pieces, put together for the off-point. The rest is yours.

```java
class LevelObserverTest {
    private final PacManSprites sprites = new PacManSprites();
    private Level level;                                // a field, so that stopLevel() sees it
    // makeLevel(...) from the slide Build a Real Level goes here

    @AfterEach
    void stopLevel() {                                  // tear down, after every test
        if (level != null) { level.stop(); }
    }

    @Test
    void eatingOneOfTwoPelletsNotifiesNobody() {        // off-point
        level = makeLevel("#P..#");                     // pre-state: 2 pellets
        Player player = new PlayerFactory(sprites).createPacMan();
        Level.LevelObserver observer = mock(Level.LevelObserver.class);
        level.registerPlayer(player);
        level.addObserver(observer);
        level.start();

        level.move(player, Direction.EAST);             // input: eats one pellet

        assertEquals(1, level.remainingPellets());      // one exact value
        verifyZeroInteractions(observer);               // and the mock
    }
    // TODO: the on-point test, and one test for every other block of your table
}
```

`@AfterEach` is the tear down of a test case (Guides for JUnit, slide 4). JUnit imports: `org.junit.jupiter.api.Test`,
`org.junit.jupiter.api.AfterEach` and `static org.junit.jupiter.api.Assertions.*`.

<!-- end_slide -->

Task A1 › Build the Pre-state with Care
===

### From the handout

- **In every test, register a player and call `start()` before the move.** If the level is not started,
  `move()` returns without doing anything, and a test that expects no notification passes without testing anything
- **`start()` itself checks the observers.** On a level with no registered player it calls `levelLost()` at once.
  On a board with no pellets it calls `levelWon()` at once

<!-- pause -->

### Seen in the code (worth knowing before you debug)

- A board **without any pellet** reports won at `start()` and again after every move.
  A test for the lost case therefore needs a pellet somewhere on the board
- A `G` in the map creates a **real ghost**. Once the level starts, it moves by itself on a timer, and each
  of its moves checks the observers again. Stop the level after each test (`@AfterEach`, previous slide)
- The first `G` of a map is always Blinky (`LevelFactory.createGhost`, line 98)
- A ghost can also be placed without a timer: create it with `new GhostFactory(sprites)` and call
  `occupy(level.getBoard().squareAt(x, y))` on it (its type is `nl.tudelft.jpacman.npc.Ghost`).
  `x` is the column, `y` the row, both from 0

<!-- pause -->

### If your mock reports more calls than you expect

Ask what else moved or checked the observers before your `verify`: `start()`, a ghost, or a second move of yours.

<!-- end_slide -->

Task A1 › A Move After the Level Is Won
===

### What happens

- In the game, `Game` is the observer, and it **stops the level** as soon as it is won or lost
  (`Game.levelWon()` → `stop()`, `Game.java` lines 108-110)
- In your test only the mock observes the level. Nothing stops it, so `Level` checks the observers
  again after every later move, and `levelWon()` is called again
- The comment on both methods of `LevelObserver` (`Level.java`, lines 363-372) says:
  typically the level should be stopped when this event is received

<!-- pause -->

### You decide, from your SRS, and you say which (rubric, Level 4)

| | Choice 1: a precondition | Choice 2: notified only once |
|---|---|---|
| You say | outside the rule: the level must be stopped first | only one `levelWon()` for each observer |
| Fits | the comment in the code | an SRS that says so |
| Test | none. State the precondition in the report | your test **fails on the current code** |
| Then | nothing more | do **not** merge it. It is your real defect for C2 |

<!-- pause -->

### If you take Choice 2

- In C2 you also write the fix in `Level`, and the check must be green again
- Run JPacman's own tests after your fix (`./gradlew defaultTest`). `LevelTest` starts a level on a
  mocked board, and a mocked board has no pellets

<!-- end_slide -->

Task A2 › Choose One Numeric Rule
===

### What qualifies (handout)

- A rule of the core logic that **depends on a number**, in `board`, `level`, `npc` or `points`
- Different from A1, and its result is a **value**, not a notification
- It has a boundary you can **point to in the code**: a comparison such as `<`, `<=` or `==` on a number
- Give its code reference. Choose a rule with a real boundary in the code. Do not invent one

<!-- pause -->

### The handout's examples

- The distance at which Clyde becomes shy (`npc/ghost/Clyde`): the handout's example
- `Board.withinBorders(x, y)`: only if your SRS has a requirement for it, because it is called only
  inside `assert` statements
- `DefaultPointCalculator`: does **not** qualify. It only adds the pellet's value, with no comparison

<!-- pause -->

### Find candidates (in `src/main/java/nl/tudelft/jpacman`)

```bash
# macOS: every if in the four packages
grep -rn "if (" board level npc points
# and the numeric constants
grep -rn "static final int" board level npc points

# Windows
findstr /s /n /c:"if (" board\*.java level\*.java npc\*.java points\*.java
findstr /s /n /c:"static final int" board\*.java level\*.java npc\*.java points\*.java
```

Keep the lines that compare a number. Then check your SRS: which of them is a requirement of yours?

<!-- end_slide -->

Task A2 › The Handout's Example Rule, Started
===

<!-- column_layout: [3, 2] -->

<!-- column: 0 -->

```java
// npc/ghost/Clyde.java (assert lines left out)
private static final int SHYNESS = 8;          // :47

public Optional<Direction> nextAiMove() {      // :94
    Unit nearest = Navigation.findNearest(
            Player.class, getSquare());        // :97
    if (nearest == null) {                     // :98
        return Optional.empty();
    }
    Square target = nearest.getSquare();       // :102
    List<Direction> path = Navigation.shortestPath(
            getSquare(), target, this);        // :104
    if (path != null && !path.isEmpty()) {     // :105
        Direction direction = path.get(0);
        if (path.size() <= SHYNESS) {          // :107
            return Optional.ofNullable(
                OPPOSITES.get(direction));     // :108
        }
        return Optional.of(direction);         // :110
    }
    return Optional.empty();                   // :112
}
```

<!-- column: 1 -->

### Read it

- The **number**: the length of the
  shortest path from Clyde to
  the player
- The **result**: a value, an
  `Optional<Direction>`
- The **comparison**: line 107

### Set it up

```java
Level level = makeLevel("#P      #");
// register a player as in A1
Ghost clyde = new GhostFactory(sprites)
        .createClyde();
clyde.occupy(level.getBoard()
        .squareAt(4, 0));
// then: clyde.nextAiMove()
```

Import `nl.tudelft.jpacman.npc.Ghost` too.
No `start()` needed: `nextAiMove()`
only reads the board.

<!-- reset_layout -->

Shown to explain how to read a rule. If your team picks another rule, ask the same questions of it.

<!-- end_slide -->

Task A2 › Blocks and Invalid Blocks
===

### Yours to work out (for Clyde, or for the rule you chose)

- The characteristic and its blocks. What if there is no player on the board? What if no number is ever rejected?
- The condition, its on-point and its off-point, and the exact expected value of each test
- The requirement of your SRS that this rule belongs to

<!-- pause -->

### The blocks must form a partition

Every input value belongs to exactly one block: no gaps (complete) and no overlaps (disjoint).

- **The code rejects some inputs with an exception:** invalid block(s). Too small and too large are
  **separate** blocks. Test with `assertThrows`
- **The caller guarantees the range (a precondition):** no invalid block. Say so, and test the two
  endpoints of the range instead
- **An input is rejected only with an `assert`:** treat it as a precondition. No invalid block, and you
  do not test the `AssertionError`

More than one input? Make only **one input invalid per test**, with valid values for the others.

<!-- end_slide -->

Task A2 › Boundaries: On-point and Off-point
===

### Each boundary: write it as a condition, then test two values

| Condition | On-point (the value in the condition) | Off-point (flips the condition) |
|---|---|---|
| `x <= 7` | 7 → true | 8 → false |
| `x < 7` | 7 → false | 6 → true |
| `s >= 10` | 10 → true | 9 → false |
| `speed > 45` | 45 → false | 46 → true |

The on-point is not always on the true side. (`speed > 45` is the example of Software Testing, slide 20.)

<!-- pause -->

### Tip (optional): one parameterized test, one row per value

```java
@ParameterizedTest(name = "{0} stamps -> free coffee: {1}")
@CsvSource({ "0, false", "9, false", "10, true" })
void freeCoffeeDependsOnStamps(int stamps, boolean expected) {
    assertEquals(expected, new CoffeeCard(stamps).hasFreeCoffee());
}
```

The handout's made-up example (Guides for JUnit, slide 7). JPacman's `BoardTest` uses the same two annotations.

<!-- end_slide -->

Task B › What JaCoCo Counts
===

JaCoCo is already part of the build. While `./gradlew test` runs, it records which code was executed.

| Number | What it is | In the lecture notes |
|---|---|---|
| **Instruction coverage** | the share of bytecode instructions your tests executed | statement coverage (slide 31) |
| **Branch coverage** | the share of outcomes of each decision your tests took | branch coverage (slide 32) |

A **decision** is an `if`, a `switch`, a `?:` expression or a loop condition.

<!-- pause -->

### Two cases where JaCoCo counts more than you expect

- **`&&` and `||`:** two branches for each condition, so `if (a && b)` has **four**.
  You need three tests: `a` false · `a` true and `b` false · `a` true and `b` true.
  Making the whole `if` true once and false once is not enough
- **`assert`:** four branches, two for *are assertions turned on?* and two for the condition itself.
  Tests always run with assertions on and a condition that holds, so two of the four can never be taken

<!-- pause -->

### Colours in the source view

| You see | Meaning |
|---|---|
| green line | executed |
| red line | never executed |
| yellow line | executed, but at least one of its branches was never taken |
| diamond in the margin | the line contains a decision. Hover: for example, 1 of 2 branches missed |

<!-- pause -->

A green line only shows that the code **ran**, not that a test checked the right result (Software Testing, slides 33-34).

<!-- end_slide -->

Task B › Run and Read the Report
===

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Windows

```bash
.\gradlew.bat clean test jacocoTestReport

start build\reports\jacoco\test\html\index.html
```

<!-- column: 1 -->

### macOS

```bash
./gradlew clean test jacocoTestReport

open build/reports/jacoco/test/html/index.html
```

<!-- reset_layout -->

Use `clean`, so that the report is built from the current tests only.

<!-- pause -->

### Find your class

1. The first page lists the packages. Click a package (for example `nl.tudelft.jpacman.level`)
2. You see one row per class. **Missed Instructions** and its **Cov.** = instruction coverage,
   **Missed Branches** and its **Cov.** = branch coverage. This row is your screenshot
3. Click the class to see its methods, and a method to see the source in colour

<!-- pause -->

### Good to know

- The report also counts the tests that came with JPacman. Keep them as they are, and report the numbers with them
- The exact counts per class are also in `build/reports/jacoco/test/jacocoTestReport.csv`
  (columns `BRANCH_MISSED` and `BRANCH_COVERED`)
- In our run of the unchanged starter, **before any new test**, `Level` had 56 of its 80 branches covered (70%).
  Your baseline after Task A will be a little higher
- `Clyde`, the class of the handout's A2 example, had 10 of its 18 branches covered (55%), the same in two runs

<!-- end_slide -->

Task B › The First Page of the Report
===

One row per package. Click the package of your class, then find the row of the class.

![image:width:80%](images/a5/07_jacoco_package.png)

The two **Cov.** columns are the instruction coverage and the branch coverage.

<!-- end_slide -->

Task B › What You Have to Do
===

Two classes: **`Level`** (the rule of A1) and **the class that holds your A2 rule**.

1. **Measure the baseline.** When your Task A tests are merged, run the report. Write down the instruction
   and branch coverage of your two classes, and take a screenshot of the row of each class
2. **Find the uncovered branches.** In the source view of each class, list every line that is yellow or red
   and contains a decision
3. **Act on each one.** Either write a new test that takes the missed branch, or explain, with a code reference,
   why no test can reach it
4. **Measure again.** When your Task B tests are merged, run the report again for the same two classes

<!-- pause -->

### How Task B helps Task A

- A missed branch may show that a **block or boundary of Task A was missing**, or that one block is really two.
  Say so, and update your Task A table
- It may handle a case your SRS never mentions: note the missing requirement
- Or it is unreachable: explain why (for example, the code before it makes the condition always true)

A Task B test may need a pre-state that Task A never used. That is the point of looking from the code side.

<!-- pause -->

### How to report it (the handout's made-up classes and numbers)

| Class | Instructions after A | after B | Branches after A | after B |
|---|---|---|---|---|
| Foo | 78% | 100% | 60% | 100% |
| Bar | 90% | 95% | 75% | 88% |

- `Foo.pay()`, line 42: the line `if (amount <= 0)` was yellow, 1 of 2 branches missed, because no test paid
  an amount of zero or less. We added the test `payingZeroIsRejected`

<!-- end_slide -->

Task B › The Assert Lines
===

### Why `Level` cannot reach 100% branch coverage

```java
public void move(Unit unit, Direction direction) {   // Level.java:172
    assert unit != null;                             // yellow: 2 of 4 branches missed
    assert direction != null;                        // yellow: 2 of 4 branches missed
    assert unit.hasSquare();                         // yellow: 2 of 4 branches missed
    ...
```

- `Level` has **ten** `assert` lines. Each keeps 2 of its 4 branches missed, however many tests you write
- That is 20 of the 80 branches of `Level`. So do not expect the 100% of the made-up table
- Line 26 (`@SuppressWarnings`, just above `public class Level`) is yellow too, with a diamond. It is the
  same on/off switch for assertions, so treat it like the assert lines

<!-- pause -->

### What you write

- You do **not** need a test or a separate explanation for each assert line
- Say **once** that the yellow assert lines cannot be covered for this reason, and **list their line numbers**
- Do the same for the class of your A2 rule, if it has assert lines

<!-- pause -->

### What you do not skip

Every other yellow or red line with a decision still needs a test or a reason.

There is no percentage that you must reach: coverage is a minimum, not a goal.

<!-- end_slide -->

Task B › The Assert Lines in the Report
===

`Level.java`, lines 95 to 97: yellow, with a yellow diamond. Hover over the diamond: 2 of 4 branches missed.

![image:width:70%](images/a5/08_jacoco_assert_lines.png)

Line 102 has a green diamond: all the branches of the loop were taken.

<!-- end_slide -->

Task C2 › Every Fault Becomes a Test
===

You show, in your Git history, how one fault is turned into a test that stays in the suite
(Software Testing, slide 40).

```
Fault report ──▶ test that reproduces it (red) ──▶ fix (green) ──▶ merge: the test stays
```

<!-- pause -->

1. **The fault.** A real defect that you found, if you have one. If not, one member plants one (next slide)
2. **The test (red).** Commit a test that reproduces the fault, and push it. The check turns red.
   In the **Actions** tab, open the run and find the failing test and the line where it failed
3. **The fix (green).** Commit the fix, and push it. The check turns green
4. **The merge.** Open a pull request, a teammate reviews it, merge it once the check is green

<!-- pause -->

### What the log shows (and what it does not)

```
FooTest > taxIsAddedOnce() FAILED
    org.opentest4j.AssertionFailedError at FooTest.java:9
```

The expected and actual values are **not** in the CI log. They are only in the report on your own
computer (`build/reports/tests/test/index.html`).

<!-- pause -->

### In the report

- The **defect report** from the Jira issue, and whether the fault was real or planted
- A screenshot of the red check with the failing line of the log, and a screenshot of the green check
- The output of `git log --oneline main..HEAD` (the commits of this branch only). Run it **on the branch, before
  the pull request is merged**. After the merge it prints nothing
- The number of the pull request

<!-- end_slide -->

Task C2 › The Red Run in the Actions Tab
===

**Actions** → the red run → the job `test`. Lines 39 and 40 here are the failing line of the log for your screenshot.

![image:width:70%](images/a5/05_ci_red_log.png)

`ScratchTest` is a made-up test that fails on purpose. Your log names your own test class and method.

<!-- end_slide -->

Task C2 › The Same Failure on Your Computer
===

Open `build/reports/tests/test/index.html` and click the test class. Only here: the expected and the actual value.

![image:width:70%](images/a5/06_test_report_detail.png)

<!-- end_slide -->

Task C2 › Planting a Fault
===

<!-- column_layout: [4, 5] -->

<!-- column: 0 -->

### The rules (handout)

- One member plants a **realistic** fault on a
  branch named with the Jira issue key, for
  example by changing `>` to `>=`, or a constant
- The current test suite must **not** catch it:
  after the planted commit is pushed, the check
  must still be green. If it turns red, choose
  another fault
- The other members agree **not to look** at that
  commit
- The member who planted it writes a short
  **defect report** on the Jira issue, as a user
  would. The team writes its test from that report

### Defect report (on the Jira issue)

```
Steps to reproduce:
  1. ...
  2. ...
Expected: ...
Observed: ...
```

<!-- column: 1 -->

### The handout's made-up example

```bash
# Member 1 plants the fault
git switch main && git pull
git switch -c PAC-42-tax-added-twice
# edit Foo.total(): add the tax twice
git commit -am "Plant fault for C2: tax added twice (PAC-42)"
git push -u origin PAC-42-tax-added-twice
#   CI green: no test catches it
# ... writes the defect report on PAC-42

# The others write the test from the report
git fetch && git switch PAC-42-tax-added-twice
git add src/test/java/.../FooTest.java
git commit -m "Add test: tax is added once (PAC-42)"
git push                     # CI red
# fix Foo.total()
git commit -am "Fix Foo.total(): add the tax once (PAC-42)"
git push                     # CI green
git log --oneline main..HEAD
```

<!-- reset_layout -->

<!-- pause -->

- `LauncherSmokeTest` checks exact scores, and that a ghost catches the player. A changed pellet value
  or a changed ghost can therefore already turn the check red: then pick another fault
- A real defect (for example from A1, Choice 2)? Skip the planting. The rest is the same, the defect report included

<!-- end_slide -->

Task C3 › Regression After a Change
===

On a new branch, make **one small change** to the core: for example the change of your A4 RFC,
or a new value for a pellet. Then use the test suite to judge its effect (Software Testing, slide 39).

<!-- pause -->

### Run the whole suite in two steps

```bash
./gradlew defaultTest                                  # the tests that came with JPacman
./gradlew test -x defaultTest -x jacocoTestReport      # your own tests
```

Run **both**. If a JPacman test such as `LauncherSmokeTest` fails, a plain `./gradlew test` stops before
your own tests run. CI runs the plain command, so its log shows the same.

Failure details: `build/reports/tests/defaultTest/index.html` (JPacman's) and `build/reports/tests/test/index.html` (yours).

<!-- pause -->

### For each failing test, decide

- **A regression:** the change broke something that should still work. Fix the **code**
- **An obsolete test:** the requirement itself changed, so the test expects an old value. Update the **test**,
  and say which requirement changed

A failing JPacman test (for example `LauncherSmokeTest` after a new pellet value) is classified the same way.
Update it only on your C3 branch. It is obsolete only if it fails on the score check, not on a timeout.

<!-- pause -->

- All tests pass? Explain why. If the change brings a new expected behaviour that no test checks,
  add a test that fails on the original code and passes on the changed code
- **In the report:** the output of `git diff main...HEAD --stat`, a screenshot of the branch's CI check after
  the change (and after your decisions, if you then changed code or tests), and your decision for each failing test
- Run `git diff main...HEAD --stat` **on the branch, before the pull request is merged**. After the merge it prints nothing
- **Finally:** merge the branch if the team keeps the change (and then update the SRS), or close the
  pull request without merging. Say in the report which one you did

<!-- end_slide -->

Submitting › Tag the Version
===

Once all the pull requests your team keeps are merged, and the check is green on `main`:

```bash
git switch main && git pull
./gradlew test                      # last check: everything passes
git tag a5-submission
git push origin a5-submission
git ls-remote --tags origin         # the tag is now on GitHub
# if you must move the tag to a later commit:
#   git tag -f a5-submission && git push -f origin a5-submission
```

<!-- pause -->

- The tag tells us which version of the repository is your submission
- Closed the C3 pull request without merging it? Give its number in your report
- Check on GitHub: your repository → **Tags** shows `a5-submission`, and its commit has a green check

<!-- end_slide -->

Submitting › The Tag on GitHub
===

Your repository → **Code** → **Tags** (next to the branch list).

![image:width:80%](images/a5/09_tag.png)

<!-- end_slide -->

The Test Report Page in Confluence
===

### Confluence → Create → Blank page, for example **Test Report: JPacman Partitions, Coverage & Regression**

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Sections

1. **Partitions and boundaries** (Task A): for the
   Observer and your numeric rule, the blocks,
   the boundary values, and the test cases with
   their expected results
2. **Coverage** (Task B): the numbers after
   Task A and after Task B, and each uncovered
   branch with what you did
3. **Regression** (Task C): the CI workflow,
   the fault (defect report, red and green
   screenshots, `git log`, pull request) and
   the change (`git diff`, CI screenshots,
   decisions, merged or not)
4. **Team & process**: team roles, retro
   (keep / change / try), AI Usage note

<!-- column: 1 -->

### Tables and code

- One row per test case: pre-state, inputs,
  expected result, requirement ID, and the
  test class and method that automates it
- Paste command output (`git log`, `git diff`)
  as text in a code block

### Screenshots

Type `/image` → upload. Caption each one
(what it shows, which branch or class).

### AI Usage note

Whether you used AI tools, how, and for what.
Any outside source too.

### Export

On the page: **More actions (···)** → **Export**
→ **Export to PDF** → rename to
**test-report.pdf**

<!-- reset_layout -->

<!-- end_slide -->

Self-Check Before You Submit
===

- □ **A1:** blocks, one test per block, the last-pellet (on-point) and second-to-last-pellet (off-point) boundary, checked with a mock (exactly once / never)
- □ **A2:** one numeric rule with a code reference, its blocks (an invalid block, or why there is none), one test per block, the on-point and off-point of every boundary
- □ Every test case has a pre-state, inputs, an exact expected result and a requirement ID
- □ **Task B:** instruction and branch coverage of the two classes, after Task A and after Task B. Every uncovered branch tested or explained
- □ **C1:** a CI workflow runs all tests on every push and pull request. We merge only on green
- □ **C2:** one fault (real or planted, and the report says which) with its defect report: red check with the failing log line, then green check, `git log --oneline main..HEAD` and the reviewed pull request
- □ **C3:** one change on a branch: every failing test classified as regression or obsolete, with `git diff main...HEAD --stat` (or, if all passed, the reason and, where needed, a new test that fails before and passes after). Merged or closed, and the report says which
- □ The submitted version is tagged **`a5-submission`**
- □ **Team & process** section: roles, retro, AI Usage note
- □ Submitted on Brightspace: test-report.pdf, the repository link and the Jira link. All TAs can open the repository. The instructor and all TAs can open the Jira board
- □ Jira: planning, assigned tasks with role labels, a comment from **every member under each of the four A5 stand-up tasks**

<!-- pause -->

> **Remember:** work that is not clearly explained or not traceable to the actual code will not be considered correct. Any team member may be asked to present it.

<!-- end_slide -->

Troubleshooting
===

| Problem | What to do |
|---|---|
| Gradle fails, or unsupported class file error | not on **JDK 11**: `java -version` (Assignment 1 lab slides) |
| `./gradlew: Permission denied` on your Mac | `chmod +x gradlew`, once |
| `./gradlew: Permission denied` on CI | `git update-index --chmod=+x gradlew`, commit, push |
| `gradlew.bat` is not recognized (Windows) | type `.\gradlew.bat`, with the leading `.\` |
| The token `&&` is not valid (PowerShell) | two commands on two lines, or use Git Bash |
| First `git push` to the new repository is rejected | not empty: create it again without a README |
| No check appears on the pull request | `tests.yml` not in `main` yet, or not in `.github/workflows/` |
| Every CI run is red with `HeadlessException` | the last line of the workflow needs `xvfb-run` |
| CI red only in `LauncherSmokeTest` or `StartupSystemTest` | **Re-run jobs** once. Still red? It is your change |
| My own tests did not run | run `./gradlew test -x defaultTest -x jacocoTestReport` |
| `HeadlessException` in my own test, on my computer | no screen (SSH, WSL): run it on your desktop |
| The mock was called 2 times, I wanted 1 | see *Build the Pre-state with Care* |
| `verifyNoInteractions` cannot be found | Mockito 2: use `verifyZeroInteractions` |
| `assertTrue("...", x)` or `thrown.expect` does not compile | JUnit 4 style. JUnit 5: message last, and `assertThrows` |
| Coverage numbers look old | run with `clean` |
| We could not open your repository or Jira link | add all TAs (repository), instructor and all TAs (Jira) |

<!-- pause -->

### More help

Ask in the lab, on Discord or Brightspace, or by email: rinkeshjoshi@cmail.carleton.ca
