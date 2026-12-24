# Submission Arena: technical specification

**Status:** design proposal. The system described here is not yet built. Limits and budgets are starting values to be tuned.

## Advantages

| Situation | How Submission Arena helps |
|---|---|
| **Judging GSoC prototypes submitted with proposals** | Mentors can run each prototype against stated requirements and see recorded evidence of what works. Each different idea is set up as its own evaluation with its own criteria. |
| **Reviewing open pull requests in incubator repositories** | A pull request is evaluated by adding its repository, commit and folder as a submission, before anyone sets it up by hand. |
| **Several contributors building the same idea** | A side-by-side matrix shows what each does better and which strengths are complementary. |
| **Giving feedback** | Contributors receive specific failed requirements with screenshots, and can fix and resubmit. |
| **Explaining a decision** | The published report links conclusions to evidence or to a named reviewer's correction. |

The platform supports a reviewer's judgement and does not select or rank people. It covers web applications within the limits in section 3.2. Pull requests are added manually. The current security design is for contributors the organiser knows; running code from unknown applicants or pull request authors needs the stronger isolation listed under future extensions.

---

## 1. Overview

Submission Arena compares several independently built web applications against one approved set of requirements. A reviewer writes a brief and a one-line product category, approves acceptance criteria and adds submissions. The platform builds each one, explores it in a browser, attempts every criterion, and records what happened. It then shows which requirements each submission meets, what failed, what remains unknown, how the experiences differ and where their strengths complement each other. The reviewer checks the evidence, corrects results and publishes a report.

## 2. Problem and goals

Building a plausible application has become much cheaper than judging one. A reviewer with several submissions must set each up, work out its interface, repeat the same tests, remember the differences and justify a choice. A polished first screen can hide a broken main action, and "I could not find it" is easily recorded as "it is missing".

| Goal | Measure of completion |
|---|---|
| Same basis for every submission | One frozen set of criteria and identical budgets per evaluation. |
| Traceable conclusions | Every pass or fail links to recorded evidence or a named reviewer. |
| Honest unknowns | Unresolved results carry a cause and are never counted as failures. |
| Useful comparison | Differences and complementary pairs are listed without forcing a winner. |
| Human control | No report is published without a reviewer. |

Primary users are **reviewers** (maintainers or mentors running an evaluation). **Contributors** benefit from the report and can fix and resubmit, but do not sign in.

The intended first use is an open-source incubator where several people may attempt the same idea.

## 3. Product scope

### 3.1 Features

| # | Feature | Details |
|---|---|---|
| F1 | Create an evaluation; draft, edit and approve criteria | 5.3 |
| F2 | Add submissions and versions from Git; validate them | 7.2 |
| F3 | Build and run each version in a restricted environment | 12 |
| F4 | Explore without the criteria | 5.4 |
| F5 | Verify each criterion | 5.5 |
| F6 | Collect evidence and produce four-state results | 8 |
| F7 | Usability and visual findings from screenshots and traces | 5.7 |
| F8 | Matrix, bounds, differences and complementary pairs | 9 |
| F9 | Review evidence, override, annotate | 10 |
| F10 | Publish a report; view earlier versions and reports | 9.5 |

### 3.2 Support boundary

| Supported | Not supported |
|---|---|
| Web apps with one Dockerfile and one HTTP port, in one container | Multi-container, mobile, desktop or command-line software |
| Server code and an embedded database inside that container | Live third-party APIs at run time |
| Public Git repositories pinned to a commit | Private repositories and source archive uploads |
| Seeded test accounts | Real user data, CAPTCHAs, multi-user real-time flows |
| Contributors known to the organiser | Anonymous or hostile code |
| Up to 4 submissions and 15 criteria per evaluation | Large contests and load testing |

The two size limits are defaults chosen to bound model cost and comparison effort.

---

## 4. System architecture

One dedicated virtual machine runs the platform. Two processes share a codebase: a **web service** and a **runner** that executes jobs one at a time.

```mermaid
flowchart TB
  R["Reviewer"] --> WEB["Web service: pages and API"]
  WEB --> GH["GitHub sign-in"]
  WEB --> DB[("SQLite")]
  WEB --> FS[("Evidence files")]
  RUN["Runner: orchestration"] --> DB
  RUN --> FS
  RUN --> AG["Browser agent: explore and verify"]
  RUN --> ME["Model roles: analyst, evaluator, checker, quality, writer"]
  RUN --> DET["Validator, check engine, verdict rules, comparison"]
  AG --> LLM["Model provider"]
  ME --> LLM
  RUN --> SM["Sandbox manager"]
  SM --> DK["Docker with gVisor"]
  subgraph Net["Restricted sandbox network"]
    BR["Browser container"] --> APP["Submission container"]
  end
  DK --> Net
  AG -->|"Playwright"| BR
```

| Component | Kind | Responsibility |
|---|---|---|
| Web service | Backend service | Pages, API, sign-in, overrides, publishing. |
| Runner | Backend service | State machine, job order, budgets, retries. |
| Submission Validator | Backend service | Manifest, Dockerfile, size and path checks. |
| Sandbox manager | Infrastructure | Build, start, reset, limit and remove containers. |
| Browser agent | LLM agent | Explore and verify. |
| Model roles | Single model calls | Draft criteria, judge, check, review quality, write report text. |
| Check engine, verdict rules, comparison engine | Deterministic components | Anything that must be exact and repeatable. |
| Playwright, Docker, gVisor, model API | External tools | Automation, containers, inference. |

The web service writes commands to the database, including criteria drafting, validation, runs and comparisons. The runner picks them up. There is no message broker and no remote worker protocol. One job runs at a time, which is slow but simple to recover and reason about.

## 5. Agents and responsibilities

### 5.1 Overview

There are **two autonomous agents**, the Explorer and the Verifier. They share one runtime but have different information and goals. Other model uses are single calls with fixed input and output.

```mermaid
flowchart LR
  B["Brief"] --> AN["Analyst"]
  AN --> H["Reviewer approves criteria"]
  APP["Running submission"] <--> EX["Explorer agent"]
  EX -->|"screen list"| VF["Verifier agent"]
  H -->|"goal only"| VF
  APP <--> VF
  VF -->|"has checks"| CE["Check engine"]
  VF -->|"no checks"| EV["Evaluator"]
  H -->|"expected result"| EV
  H -->|"checks"| CE
  EV --> CK["Checker"]
  CE -->|"passed"| VR["Verdict rules"]
  CE -->|"failed"| CK
  CK --> VR
  EX --> QR["Quality reviewer"]
  VR --> CMP["Comparison engine"]
  QR --> CMP
  CMP --> WR["Report writer"]
```

Agents never message each other. The runner passes typed records between steps. No role keeps memory between submissions.

### 5.2 Why these separations

| Separation | Reason |
|---|---|
| Explorer and Verifier | The Explorer must not be steered toward the checklist; the Verifier must try each item deliberately. |
| Verifier and Evaluator | The agent that acted should not grade its own actions. |
| Evaluator and Checker | A second reading that does not see the first rationale can catch unsupported conclusions. |

### 5.3 Requirement Analyst (single call)

| | |
|---|---|
| Trigger | Reviewer selects "Draft criteria". |
| Input | Brief only. No submission content. |
| Output | Criteria, each with goal, expected result, dimension, priority and source sentence; a list of ambiguities. |
| Receiver | Reviewer. |
| Failure | Invalid output is retried once; criteria can always be written by hand. |

### 5.4 Explorer (agent)

| | |
|---|---|
| Trigger | Once per run, when the application is healthy. |
| Input | One-line product category, URL, test account, budget. **No criteria.** |
| Loop | Observe, act, observe, until it finds nothing new or reaches the limit. |
| Tools | Browser actions (11.3), `note`, `finish`. |
| Output | Trace, screen list, noted capabilities and problems. |
| Receiver | Verifier (screen list only), Quality Reviewer, report. |
| Limits | 40 actions, 10 minutes. |
| Failure | Run continues without a screen list; quality review is marked unavailable. |

The **screen list** is a lightweight record of discovered states and transitions. Each screen has a signature made from its path and headings and landmarks, plus how it was reached. It is used to detect loops, show what was explored and help the Verifier navigate. It does not prove that other screens do not exist.

### 5.5 Verifier (agent)

| | |
|---|---|
| Trigger | For each criterion, in priority order. |
| Input | The criterion's **goal** and test data, the test account, the screen list for this submission, URL, limits. It does not see the expected result or checks. |
| Tools | Browser actions, `finish(completed, not_found, blocked)`. |
| Output | Attempt trace, final screen and outcome. |
| Receiver | Check engine or Evaluator. |
| Limits | 20 actions and 6 minutes per attempt; at most 3 attempts. |
| Failure | A fault in the agent, browser or environment is recorded as automation, timeout or environment failure, never as an application failure. Crashes and server errors caused by the application are handled as in 5.6. |

Each attempt starts with a fresh container and browser context. The same action on the same screen three times ends the attempt as `blocked`.

### 5.6 Evaluator and Checker (single calls)

The **Evaluator** judges one completed attempt when the criterion has no deterministic check. The Verifier reports `completed`, `not_found` or `blocked`; the runner sets `timeout`, `error` or `environment_failure`. Any outcome other than `completed` is recorded as `undetermined` without a model call, except as follows. If the application crashes or returns a server error in response to an action, the attempt is recorded as `violated` with cause `app_error`, and the Checker reviews it like any other violation.

| | |
|---|---|
| Input | Criterion, expected result, action log, screenshot and accessibility snapshot after the last action and at up to 3 earlier steps where the screen changed, console and request errors. |
| Output | `satisfied`, `violated` or `undetermined`, with cited evidence IDs and a short reason. |
| Failure | Unknown or missing citations: one retry, then `undetermined`. |

The **Checker** reviews every `violated` judgement, including failed checks, and every `satisfied` judgement made by the Evaluator. It receives the criterion and evidence but not the reason given. It returns `upheld` or `challenged` with the contradicting or missing observation. A challenged judgement counts as `disputed`. There is no second round. If the Checker call fails, the judgement is `undetermined`.

### 5.7 Quality Reviewer (single calls)

For each run, one call reviews up to 6 screenshots from distinct screens and the exploration trace. It returns findings in two dimensions, **usability** (feedback, navigation, clarity, error recovery) and **visual** (layout, readability, consistency). Each finding is a strength or a problem, with severity and evidence. Findings are advisory and never change a criterion result.

When building a comparison, two further calls are made per pair of submissions, with the presentation order swapped. Each receives both runs' screenshots and findings under neutral labels and states a usability and a visual preference. A preference is kept only if both calls agree; otherwise it reads "no clear difference".

### 5.8 Report Writer (single call)

Given computed facts and findings, each with an ID, it writes a short explanation of strengths, weaknesses and complementary pairs. Each sentence lists its fact IDs and sentences with unknown IDs are removed. It cannot rank submissions or add facts. If it fails, the report shows the tables alone.

## 6. Data model

```mermaid
erDiagram
  EVALUATION ||--o{ CRITERION : defines
  EVALUATION ||--o{ SUBMISSION : receives
  SUBMISSION ||--o{ VERSION : has
  VERSION ||--o{ RUN : evaluated_by
  RUN ||--o{ SESSION : contains
  SESSION ||--o{ STEP : records
  SESSION ||--o{ EVIDENCE : produces
  RUN ||--o{ RESULT : concludes
  CRITERION ||--o{ RESULT : judged_in
  RESULT ||--o{ JUDGEMENT : based_on
  RESULT ||--o{ OVERRIDE : corrected_by
  RUN ||--o{ FINDING : has
  EVALUATION ||--o{ COMPARISON : has
  COMPARISON ||--o{ REPORT : publishes
```

| Entity | Fields |
|---|---|
| `user` | id, github_login |
| `evaluation` | id, title, brief, category_line, budgets, criteria_hash, approved_by |
| `criterion` | id, evaluation_id, key, goal, expected, data, checks, dimension, priority, source |
| `submission` | id, evaluation_id, name, repo_url |
| `version` | id, submission_id, commit, subdirectory, manifest, status, validation_errors |
| `run` | id, version_id, config_fingerprint, image_digest, status, failure_cause, token_usage |
| `session` | id, run_id, kind (`explore`, `verify`), criterion_id, attempt_no, outcome |
| `step` | id, session_id, seq, action, result, screen_signature |
| `evidence` | id, session_id, step_id, kind, sha256, path |
| `judgement` | id, result_id, session_id, verdict, source (`check`, `model`, `runner`), cause, evidence_ids, checker_status |
| `result` | id, run_id, criterion_id, status, cause, likely_missing, revision |
| `override` | id, result_id, status, cause, note, user_id, created_at |
| `finding` | id, run_id, dimension, polarity, severity, text, evidence_ids, hidden |
| `comparison` | id, evaluation_id, run_ids, facts, preferences, narrative, annotations, stale |
| `report` | id, comparison_id, number, snapshot_path, published_by |
| `model_call` | id, run_id or comparison_id, role, model, prompt_version, tokens, duration |

A criterion's `dimension` is `functional`, `usability` or `visual`; its `priority` is `must`, `should` or `could`. The Explorer's notes are stored as steps.

Approved criteria are frozen. To change them, the reviewer clones the evaluation. The effective result is the latest override, or the automatic result if there is none.

---

## 7. End-to-end workflow

### 7.1 Sequence

```mermaid
sequenceDiagram
  actor R as Reviewer
  participant P as Platform
  participant S as Sandbox
  participant M as Agents and model roles
  R->>P: brief
  P->>M: draft criteria
  M-->>P: draft
  R->>P: edit and approve
  R->>P: add repository and commit
  P->>P: validate
  R->>P: start run
  P->>S: build image
  P->>M: explore
  M->>S: browser actions
  loop each criterion, up to 3 attempts
    P->>S: fresh container
    P->>M: verify, then judge and check
    M-->>P: judgement with evidence
  end
  P->>M: quality review
  P-->>R: run results
  R->>P: compare runs
  P-->>R: draft comparison
  R->>P: inspect, override, publish
  P-->>R: report
```

### 7.2 Stages

| Stage | Input | Processing | Output | On failure |
|---|---|---|---|---|
| Criteria | Brief | Draft, edit, lint, approve | Frozen criteria and hash | Manual entry; lint errors block approval. |
| Submission | Repository URL, commit | Fetch and unpack without executing; validate | `ready` or `invalid` | All errors listed; fetch retried twice. |
| Build | Ready version | Build with limits | Image digest | Run `failed` / `build_failed`. |
| Start | Image | Start and poll health path | Running application | Run `failed` / `start_failed`. |
| Explore | Running application | Explorer loop | Trace and screen list | Continue without them. |
| Verify | Criteria | Up to 3 attempts each | Judgements | Cause recorded per attempt. |
| Quality | Exploration evidence | One call | Findings | Marked unavailable. |
| Finalise | Judgements | Verdict rules | Results | Run `complete` or `partial`. |
| Compare | 2 to 4 runs | Matrix, facts, preferences, narrative | Draft | Tables without narrative. |
| Review | Draft comparison | Inspect, override, annotate | Reviewed draft | Draft is kept. |
| Publish | Reviewed draft | Snapshot | Report | Draft is kept. |

The lint requires a unique key, goal, expected result, dimension and priority on every criterion, and at most 15 criteria.

The manifest, `arena.yaml`, lives in the submission:

```yaml
name: planner-a
dockerfile: Dockerfile
port: 3000
health_path: /
test_account: { username: demo, password: demo-only }
```

Validation checks the manifest schema, that the Dockerfile exists, source size (200 MB default), and that no path or link escapes the directory. It does not judge code quality.

### 7.3 Run states

```mermaid
stateDiagram-v2
  [*] --> queued
  queued --> building
  building --> starting
  building --> failed
  starting --> exploring
  starting --> failed
  exploring --> verifying
  verifying --> reviewing_quality
  reviewing_quality --> complete
  reviewing_quality --> partial
  queued --> cancelled
  building --> cancelled
  exploring --> cancelled
  verifying --> cancelled
  starting --> cancelled
  reviewing_quality --> cancelled
  complete --> [*]
  partial --> [*]
  failed --> [*]
  cancelled --> [*]
```

`partial` means at least one criterion is `not_tested`. When the token cap or run time limit is reached, the remaining criteria are `not_tested` / `budget`. Cancellation is accepted in any non-final state; unfinished criteria are recorded as `not_tested` / `cancelled`, and the run cannot be compared.

Each job is keyed by run, stage, criterion and attempt. After a restart, the runner keeps finished attempts, discards the interrupted one and repeats it in a fresh container.

## 8. Evidence and evaluation

### 8.1 Evidence

| Artifact | Collected | Use |
|---|---|---|
| Action log and outcomes | Every session | What was done. |
| Screenshot | Every action | What was visible. |
| Accessibility snapshot | Every action | Structure for judging. |
| Console errors, failed requests | Every session | Error classification. |
| Playwright trace | Verification attempts | Step-by-step inspection by the reviewer. |

Files are stored by hash and are not edited. Traces are downloaded and opened in Playwright's Trace Viewer, so the platform does not need its own replay interface.

### 8.2 Result states

| Status | Meaning | Causes |
|---|---|---|
| `pass` | Verified success. | `check_passed`, `observed`, `reviewer` |
| `fail` | Verified failure. | `check_failed`, `wrong_behaviour`, `app_error`, `reviewer` |
| `inconclusive` | Attempted, not settled. | `not_found`, `automation_failure`, `timeout`, `insufficient_evidence`, `inconsistent`, `disputed` |
| `not_tested` | No valid attempt. | `environment_failure`, `exempt`, `budget`, `cancelled` |

A crash or server error in response to an action is evidence of an application failure. A container that never becomes healthy, or is killed by a resource limit, is an environment failure and is flagged for review. An agent that loops is an automation failure.

### 8.3 Checks

A criterion may declare `text_visible`, `url_matches` or `download_created`, with `after_reload: true` where persistence matters. Checks run only after the Verifier reports `completed`, and replace the Evaluator for that criterion.

### 8.4 Verdict rules

Attempts stop when two judgements agree on `satisfied` or `violated`. The first matching rule applies.

| # | Condition | Result |
|---|---|---|
| 1 | Two `satisfied` | `pass` |
| 2 | Two `violated` | `fail` |
| 3 | No valid attempt | `not_tested` with its cause |
| 4 | Any `disputed` | `inconclusive` / `disputed` |
| 5 | One `satisfied` and one `violated` | `inconclusive` / `inconsistent` |
| 6 | Every valid attempt ended `not_found` | `inconclusive` / `not_found` |
| 7 | Most valid attempts timed out | `inconclusive` / `timeout` |
| 8 | Most valid attempts were blocked or errored | `inconclusive` / `automation_failure` |
| 9 | Otherwise | `inconclusive` / `insufficient_evidence` |

A `pass` takes the cause `check_passed` or `observed`. A `fail` with mixed causes takes the first of `app_error`, `check_failed`, `wrong_behaviour`.

A reviewer can later exempt a criterion for one submission, which is an override to `not_tested` / `exempt`.

A valid attempt is one where the application started and the agent could act. Rule 6 sets `likely_missing`. Only a reviewer can turn a missing feature into `fail`, since a search cannot prove absence.

Two agreeing attempts reduce one-off mistakes. They do not remove mistakes that the same model makes repeatedly.

### 8.5 Fairness

Every submission gets the same criteria, model, prompts, exploration limit and attempt limits. Results are per criterion, so extra actions do not earn extra credit. Prompts use neutral labels and omit README content. Exploration affects which screens the Verifier knows about, so a weak exploration can disadvantage a submission; the report shows each screen list and reviewers can check unresolved results.

## 9. Comparison and reporting

```mermaid
flowchart LR
  RS["Selected runs"] --> G["Same criteria and configuration?"]
  G -->|"no"| X["Refuse with reason"]
  G -->|"yes"| M["Matrix and bounds"]
  M --> D["Differences and common gaps"]
  D --> C["Complementary pairs"]
  F["Quality findings"] --> P["Order-swapped preferences"]
  C --> W["Report writer"]
  P --> W
  W --> DR["Draft"]
```

### 9.1 Compatibility

A comparison takes one run for each of 2 to 4 submissions. Runs must belong to one evaluation and have the same configuration fingerprint: model names, prompt versions, limits, viewport and platform version. `failed` runs are listed beside the matrix, not inside it.

### 9.2 Bounds instead of a score

For `T` non-exempt criteria in a group, with `P` passes and `U` unresolved:

```text
lower = P / T        upper = (P + U) / T
```

A is described as meeting more criteria than B only if A's lower bound exceeds B's upper bound. Otherwise the report says they cannot be separated on this evidence. Bounds are shown by priority and by dimension. They cover unknowns, not wrong verdicts. There is no overall score.

### 9.3 Differences

| Output | Rule |
|---|---|
| Confirmed advantage | A passes and B fails. |
| Possible advantage | A passes and B is unresolved. |
| Common failure | All fail. |
| Common unknown | None passes and at least one is unresolved. |
| Complementary pair | A and B each have at least one confirmed advantage over the other. |

Exempt cells are left out of these rules. A quality preference is shown beside these results. It does not create a confirmed advantage, because it is a model's opinion.

### 9.4 Complementary strengths

For every complementary pair the report lists, side by side, what each does that the other does not, with links to the evidence, followed by the usability and visual preferences. This tells a reviewer which ideas to study. It does not claim the implementations can be merged, and it does not inspect or modify code to decide that.

### 9.5 Report and history

A published report is a static HTML snapshot containing the criteria, configuration, matrix, bounds, differences, complementary pairs, findings, unresolved causes, overrides, narrative and limitations. It can be shared with contributors as a file, with links to its evidence replaced by embedded screenshots.

A new commit is a new version with a full new run. The submission page lists its versions, runs and reports, and can show two compatible runs side by side. The platform does not classify regressions automatically.

## 10. Human review

The draft comparison opens a queue ordered by priority, showing `disputed`, `likely_missing`, `inconsistent`, `must` failures and environment flags first. For any cell the reviewer can see each attempt's screenshots, actions and errors, download its trace, and:

- confirm the result, which records an override with the same status;
- override it with a status, cause and note, including the result of a manual test;
- exempt a criterion for one submission, with a reason;
- hide a quality finding from the report, or add an annotation.

The automatic result is always retained. An override recomputes the matrix and bounds at once and marks the narrative stale until it is regenerated or omitted. Publishing with unresolved results is allowed after the reviewer acknowledges their number.

### 10.1 Worked example

Three contributors submit study planners. The approved criteria include adding a deadline, marking it done, filtering by subject, keeping data after reload and exporting a calendar file, all invented for this example.

| Criterion | Priority | A | B | C |
|---|---|---|---|---|
| Add deadline | must | Pass | Pass | Pass |
| Mark done | must | Pass | Pass | Inconclusive: automation failure |
| Filter by subject | must | Inconclusive: not found | Pass | Fail |
| Persist after reload | must | Pass | Pass | Fail |
| Export calendar | should | Pass | Fail | Inconclusive: not found |
| `must` bounds | | 75 to 100% | 100% | 25 to 50% |

B meets more `must` criteria than C. A and B cannot yet be separated. The reviewer checks A by hand, finds no filter and overrides it to `fail`. A's bound becomes 75%, so B now meets more. A still has a confirmed advantage in export and B in filtering, making them a complementary pair. Both usability calls prefer A, so the report advises studying A's export and interaction design while building on B's coverage of the core requirements. If C's author fixes persistence and resubmits, the new run appears beside the old one.

## 11. API and interfaces

### 11.1 HTTP API

Pages are rendered by the server and use these routes. All require a signed-in reviewer on the allow-list.

| Method and path | Purpose |
|---|---|
| `POST /api/evaluations` | Create with brief and product category. |
| `POST /api/evaluations/{id}/draft-criteria` | Run the Analyst. |
| `PUT /api/evaluations/{id}/criteria` | Edit before approval. |
| `POST /api/evaluations/{id}/approve` | Freeze. |
| `POST /api/evaluations/{id}/submissions` | Add a repository. |
| `POST /api/submissions/{id}/versions` | Add and validate a commit. |
| `POST /api/versions/{id}/runs` | Queue a run. |
| `POST /api/runs/{id}/cancel` | Cancel. |
| `GET /api/evaluations/{id}` | Criteria, submissions, versions, runs. |
| `GET /api/runs/{id}` | Status, results, findings, screens. |
| `GET /api/evidence/{id}` | One artifact. |
| `POST /api/results/{id}/overrides` | Override or exempt. |
| `PATCH /api/findings/{id}` | Hide a finding from reports. |
| `POST /api/evaluations/{id}/comparisons` | Compare runs. |
| `GET /api/comparisons/{id}` | Facts and narrative. |
| `POST /api/comparisons/{id}/annotations` | Add an annotation. |
| `POST /api/comparisons/{id}/regenerate` | Regenerate narrative. |
| `POST /api/comparisons/{id}/publish` | Create a report. |
| `GET /api/reports/{id}` | Download a published report. |

```json
{ "status": "fail", "cause": "reviewer",
  "note": "Checked by hand: there is no subject filter.", "expected_revision": 1 }
```

A stale `expected_revision` returns `409`.

### 11.2 Model contracts

Every model output is validated against a versioned schema before use.

```json
{ "verdict": "violated", "evidence_ids": ["ev_220"],
  "reason": "The History item is still listed after filtering to Mathematics." }
```

```json
{ "result": "challenged", "evidence_ids": ["ev_219"],
  "objection": "The filter was selected but not applied." }
```

```json
{ "dimension": "usability", "polarity": "problem", "severity": "major",
  "text": "Saving gives no visible confirmation.", "evidence_ids": ["ev_88"] }
```

### 11.3 Browser actions

`click`, `fill`, `select`, `press`, `scroll`, `goto` (same origin), `back`, `reload` and bounded `wait`. Elements are referenced from the current accessibility snapshot. There is no script execution, file access or arbitrary network action. Canvas interfaces, drag-and-drop and file uploads are weak or unsupported, and affected criteria usually end inconclusive.

## 12. Security and reliability

The platform runs other people's code. **A plain Docker container is not a sufficient boundary for hostile code**, so this version is for contributors the organiser knows.

| Control | Initial implementation |
|---|---|
| Host | Dedicated, disposable VM holding nothing beyond the platform. |
| Runtime | gVisor for submission containers. |
| Privileges | No added capabilities, no privilege escalation, no host mounts or Docker socket. |
| Run-time network | Browser and application only, on an internal network. Host firewall blocks sandbox traffic to the host. |
| Limits | 2 CPUs, 2 GB memory, 256 processes, 10-minute build, 5-hour run, disk cap. |
| Secrets | Model key stays in the runner process, never in a build or container. |
| Untrusted content | Page text is marked as data; fixed actions; schema and citation checks. |
| Evidence display | Submitted HTML is never rendered on the platform's origin. |
| Cost | Token cap per run; one run at a time. |

**Accepted limitations.** Builds need outbound network access to fetch packages and run submitted build scripts. The untrusted containers share a machine with the platform and its key. A container or build escape could therefore expose the key and stored evidence. Use a revocable key with a spending limit and rebuild the VM periodically. A separate worker host or microVMs are the next step before accepting unknown contributors.

Prompt injection can be reduced but not eliminated: a page can still try to persuade a model. Deterministic checks and human publication are the backstops.

Screenshots and page text are sent to the model provider, so use test data only. Model calls are retried three times with backoff; a browser action error is returned to the agent; an infrastructure failure repeats an attempt once. Every run records commit, image digest, criteria hash, models, prompts and limits. Stored evidence can be inspected again, but new runs may differ.

## 13. Technology

| Choice | Use | Reason and trade-off |
|---|---|---|
| Python | Whole backend | One language for agents, API and containers. |
| FastAPI, Pydantic | API and schemas | Shared validation. |
| Jinja templates with HTMX | Web interface | Much less build and state code than a single-page app; less rich interaction. |
| SQLite in WAL mode | Records and jobs | No server to run; suited to one runner and a few reviewers. |
| Local directory | Evidence | Simple; needs its own backup. |
| Playwright with Chromium | Actions, snapshots, traces | One library; the agent loop is written here. |
| Docker with gVisor | Sandbox | Familiar with a stronger boundary; some apps may not run. |
| Model provider interface | All model roles | Model chosen after measurement; must accept images. |
| GitHub OAuth | Reviewer sign-in | No password storage. |

Coding is divided into `web`, `runner`, `agents`, `sandbox`, `core` (rules and comparison, with no network or model dependency) and `samples`.

**Cost assumption to test.** With 15 criteria, about two attempts each and 12 actions per attempt, a run uses about 400 browser actions including exploration, plus judging and checking calls. This could be millions of input tokens per submission, so it must be measured early; the fallbacks are fewer criteria, a cheaper model for simple roles and a lower attempt limit.

## 14. Testing and acceptance

### 14.1 Test levels

| Level | Covers |
|---|---|
| Unit | Verdict rules, bounds, comparison facts, validation. |
| Component | Runner and agent loop with a scripted model, including restarts. |
| Integration | Real containers, browser and evidence. |
| Security | Network access, resource exhaustion, path escape, hostile page text. |
| End to end | Brief to published report. |

### 14.2 Release criteria

Three or four small sample applications with a written answer key include working, broken, absent and hard-to-operate features.

- No broken or absent `must` feature is reported as `pass`.
- No working feature is reported as `fail`. Unresolved results are allowed and listed with causes.
- At least 80% of working `must` features are reported as `pass`, a starting target to be revised after measurement.
- Each verdict's cited evidence opens.
- The planned complementary pair in the samples is identified.
- A clean installation completes the workflow.

These show behaviour on the samples, not accuracy on all applications.

### 14.3 Risks

| Risk | Response |
|---|---|
| Too many inconclusive results | Measure early; improve element handling before adding features. |
| Model cost too high | Measure early; reduce limits or use a cheaper model for simple roles. |
| Results over-trusted | Show unknowns and limitations; require publication by a person. |

### 15 References
Liu et al., WebCraftBench (version 1 titled IWC-Bench): https://arxiv.org/abs/2609.15387
Playwright tracing: https://playwright.dev/python/docs/api/class-tracing

---
Claude helped me write this spec and check for uniformity in all the designs.
