# Guru99 Bank – Manual Testing Project

Manual test analysis and design for the **Guru99 Bank** net-banking web application, delivered by **Team_03** during the ITI *AI-Driven Software Testing & Quality Assurance* program (Manual Testing 47, Nov 2026).

This is the first project in my ITI journey. The repository documents the whole workflow, from reading the SRS to a reviewed set of test cases with traceability to the requirements.

## My role: Team Leader

I led a team of 9 testers through all three phases of the project:

- **Planning:** analysed the SRS to build the feature inventory (14 features, 20 feature-role combinations), split the work across the team and assigned a peer reviewer to every feature.
- **Workload balancing:** arranged shared ownership for the two largest features (New Customer, Edit Customer) so no member was overloaded.
- **Coordination:** set the phase deadlines, followed up with owners and kept the team aligned on templates and naming.
- **Quality gate:** reviewed every member's SIQs and test cases, merged them into one SIQ list and one test case workbook, raised cross-cutting SIQs (`SIQ_GEN_*`) and submitted each phase on time.
- **Hands-on testing:** owned **Fund Transfer** for both roles, with 14 SIQs and 90 test cases (46 Manager, 44 Customer).

| | |
|---|---|
| **System under test** | Guru99 Bank (https://demo.guru99.com/V4/) |
| **Test basis** | SRS v1.3 + UI mockups ([docs/requirements](docs/requirements)) |
| **Roles under test** | Manager (M), Customer (C) |
| **Scope** | Functional testing of 14 features (20 feature-role combinations). Non-functional and automation testing are out of scope (SRS §1.2). |
| **Browser** | Google Chrome (SRS: Chrome 27+) |
| **Team** | Team_03: 9 members, led by me (Abdulrhman Elwakeel) |

## Results at a glance

| Phase | Deliverable | Output |
|---|---|---|
| 1 – Team Planning | Feature inventory + owners | 14 features, 20 feature-role combinations, 9 owners with peer reviewers |
| 2 – Requirement Analysis | SIQs (Software Inquiry Questions) | **259 SIQs** raised against the SRS and mockups |
| 3 – Test Design | Test cases | **498 test cases**, each traced to SRS IDs (T*/F*) and SIQs |

### Test cases per feature

| Code | Feature | Roles | SIQs | Test cases |
|---|---|---|---:|---:|
| LOG | Login & Logout | M + C | 22 | 16 |
| NC | New Customer | M | 46 | 79 |
| EC | Edit Customer | M | 30 | 86 |
| DC | Delete Customer | M | 12 | 19 |
| NA | New Account | M | 9 | 13 |
| EA | Edit Account | M | 8 | 13 |
| DA | Delete Account | M | 5 | 8 |
| DEP | Deposit | M | 24 (shared D/W) | 29 |
| WD | Withdrawal | M | ↑ | 31 |
| FT | Fund Transfer | M + C | 14 | 90 |
| CP | Change Password | M + C | 23 | 34 |
| BE | Balance Enquiry | M + C | 11 | 22 |
| MS | Mini Statement | M + C | 17 | 20 |
| CS | Customized Statement | M + C | 30 | 38 |
| GEN | Cross-cutting (whole SRS) | – | 8 | – |
| | **Total** | | **259** | **498** |

## Repository structure

```
guru99-bank-manual-testing/
├── docs/
│   ├── requirements/      SRS v1.3 and UI mockups (test basis)
│   └── planning/          Phase 1 – team planning document
├── phase-2-requirement-analysis/
│   ├── Team_03_SIQs.xlsx        original SIQ workbook
│   ├── Team_03_New_SIQs.xlsx    SIQs added after the first review
│   ├── all-siqs.csv             all SIQs in one table (readable on GitHub)
│   └── by-feature/              one CSV per feature
└── phase-3-test-design/
    ├── Team_03_Test_Cases.xlsx  original test case workbook
    ├── all-test-cases.csv       all test cases in one table
    └── by-feature/              one CSV per feature
```

The `.xlsx` files are the submitted originals. The CSV files are exports of the same data so they can be read and diffed directly on GitHub.

## Process

1. **Team planning** – counted features per role from SRS §2, agreed that Home page / role access is part of Login & Logout (not a 15th feature), assigned an owner and a peer reviewer to every feature.
2. **Requirement analysis** – each owner reviewed the SRS technical requirements (T1–T110), functional validations (F1–F49) and mockups for their feature and raised SIQs for ambiguities, gaps and contradictions. The team leader merged them into one list.
3. **Test design** – each owner wrote test cases using equivalence partitioning, boundary value analysis and error-message checks, then a peer reviewed them before the team leader merged and submitted.

Test case template: `TestCase ID | Title / Objective | Env | Pre-condition | Steps | Test Data | Expected Results | Post Cond | TC Status | Attachment | Requirement ID | Type | Tester | Review Comments`

## Team_03 – work split I managed

| Member | Features owned | Peer reviewer |
|---|---|---|
| **Abdulrhman E.** (Team Leader) | Fund Transfer; review, merge and submission of all phases | Mohamed G. |
| Esraa S. | New Customer (main owner) | Muhammed M. |
| Habiba A. | Customized Statement; New Customer (shared) | Roaa T. |
| Muhammed M. | Edit Customer (main owner) | Esraa S. |
| Amal A. | Login & Logout; Edit Customer (shared) | Yousef M. |
| Yousef M. | New Account, Edit Account, Delete Account | Mariam W. |
| Mohamed G. | Deposit, Withdrawal | Abdulrhman E. |
| Roaa T. | Mini Statement, Balance Enquiry | Habiba A. |
| Mariam W. | Delete Customer, Change Password | Amal A. |

## Timeline

| Phase | Deadline | Status |
|---|---|---|
| Phase 1 – Team Planning | Sun 22/11/2026 | Submitted |
| Phase 2 – Requirement Analysis (SIQs) | Tue 24/11/2026 | Submitted |
| Phase 3 – Test Design (test cases) | Thu 26/11/2026 | Submitted – in review |

## Known gaps and next improvements

Found while consolidating the deliverables; kept here as an honest record and a backlog.

- **Inconsistent test case IDs.** Five formats are in use (`TC_FT_M_001`, `TC_CS_M_C_001`, `DEP_001`, `TC_LOGIN_001`, `G99_BP_ChPass_TC001`). Target: one convention `TC_<FEATURE>_<ROLE>_<NNN>`.
- **Role coverage is not visible in every ID.** Login & Logout, Deposit, Withdrawal, Change Password and Delete Customer IDs do not show the role.
- **All SIQs are still `Open`.** Answers from the instructor/client should be recorded in the `Answer` column and affected test cases updated.
- **All test cases are `In Review`.** No execution results yet; execution against the live demo site is the natural next phase.
- **Minor consistency fixes** in `Type` values (`Functional` vs `functional`).

## Skills practiced

Team leadership and work planning · requirements analysis and review (static testing) · writing SIQs · black-box test design (EP, BVA, error guessing) · traceability to requirements · peer review · merging and submitting team deliverables.

---
Part of my ITI AI-Driven Software Testing & QA journey (Oct 2026 – Jun 2027).
