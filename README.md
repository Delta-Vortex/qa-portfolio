# QA Portfolio

![Manual testing](https://img.shields.io/badge/Manual_testing-0B7285?style=flat-square)
![Exploratory testing](https://img.shields.io/badge/Exploratory_testing-0B7285?style=flat-square)
![WCAG 2.2](https://img.shields.io/badge/WCAG_2.2-0B7285?style=flat-square)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square)

Quality assurance projects covering manual and exploratory testing, test case design, acceptance testing, defect reporting and release recommendations, supported by automated UI and API regression tests. The projects also include accessibility, access control, integration, performance and upgrade testing. Each project ends with documented results, bug reports and, where a release was in question, a release recommendation.

These are portfolio projects, not commercial work. They test public demo applications, open source software and a supplied code sample.

**Contents:** [Evidence](#evidence-at-a-glance) · [Projects](#projects) · [Tools](#tools-and-technologies) · [Competencies](#competencies) · [Methodology](#testing-and-reporting-methodology)

## Evidence at a glance

| Competency | Example to open first |
|---|---|
| Manual functional testing | [Manual session](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/acceptance/MANUAL-SESSION.md) in Gitea: 15 steps with observations and screenshots, including attempts without a clear result and a corrected finding |
| Exploratory testing | [Session notes](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/acceptance/SESSION-NOTES.md) from Gitea: charters and findings, with input sent step by step by scripts |
| Test case design and execution | [Test plan](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/acceptance/TEST-PLAN.md) from Gitea: structured test cases with method and result |
| Acceptance criteria validation | [Traceability matrix](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/acceptance/TRACEABILITY.md) from Gitea: 10 criteria linked to tests, defects and status |
| Defect reporting and severity assessment | [Bug reports](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/acceptance/BUG-REPORTS.md) from Gitea: 12 defects |
| Risk assessment and release recommendations | [Risk assessment](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/security/RISK-ASSESSMENT.md) and [release recommendation](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/RELEASE-RECOMMENDATION.md) from Gitea |
| API testing | [Test plan](https://github.com/Delta-Vortex/restful-booker-api-tests/blob/main/docs/TEST-PLAN.md) and [bug reports](https://github.com/Delta-Vortex/restful-booker-api-tests/blob/main/docs/BUG-REPORTS.md) from Restful Booker |
| Automated regression testing | [Framework and CI guide](https://github.com/Delta-Vortex/swag-labs-qa-automation/blob/main/docs/FRAMEWORK-AND-CI.md) from Swag Labs |

## Projects

| Project | Type of testing | Outcome |
|---|---|---|
| [Gitea: upgrade](#upgrade-and-rollback) | Upgrade, rollback, data integrity | Release rejected, alternative version validated |
| [Gitea: acceptance](#acceptance-and-accessibility) | User acceptance, accessibility | Not approved for wider use yet, 12 defects documented |
| [Gitea: webhooks](#webhook-integration-and-sql-reconciliation) | Integration, SQL reconciliation | Webhooks alone not approved. Conditional approval with a regular reconciliation, for the current state of the issues only |
| [Gitea: access control](#access-control) | Permissions in browser, API and Git | Wider adoption stopped, 9 defects documented |
| [Restful Booker API Tests](#restful-booker-api-tests) | API, concurrency, network failures, performance | 16 defects documented, performance requirements met |
| [Swag Labs QA Automation](#swag-labs-qa-automation) | UI regression in three browsers | 8 defects documented, CI time reduced |
| [Booking Duration DST](#booking-duration-dst) | Root cause analysis, dependency upgrade | Upgrade not approved as the fix |
| [Order Cancellation Review](#order-cancellation-review) | Code review, test harness | Release rejected, 4 defects documented |

### Gitea Upgrade Validation

**Repository:** [gitea-upgrade-validation](https://github.com/Delta-Vortex/gitea-upgrade-validation)

**Objective:** Four assignments on one installation: validate an upgrade, then decide whether the accepted version 1.25.5 is ready for wider use.

#### Upgrade and rollback

**Question:** Can an existing installation be upgraded from 1.24.7 to 1.25.0, and safely rolled back?

- Rejected 1.25.0. One critical and two high severity regressions were confirmed, including access to private code through wiki addresses over SSH. The Gitea project already knew of all three and fixed them in 1.25.1.
- Validated 1.25.5 as the alternative within the test scenario: 163 of 163 checks passed.
- Restored the original data after a working upgrade and after a migration that really failed. The database and files were identical to the original.
- Measured the complete downtime with 1 GB of synthetic Git data: 2 min 57 s to the release decision and 4 min 19 s to a confirmed rollback, in a 15 minute window.

**Deliverables:** [Release recommendation](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/RELEASE-RECOMMENDATION.md) · [Test plan](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/TEST-PLAN.md) · [Test results](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/TEST-RESULTS.md) · [Bug reports](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/BUG-REPORTS.md) · [Runbook](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/RUNBOOK.md)

#### Acceptance and accessibility

**Question:** Is the issue workflow of 1.25.5 ready for wider use on desktop, small screens and with assistive technology?

[![Gitea form with the error message Title cannot be empty](https://raw.githubusercontent.com/Delta-Vortex/gitea-upgrade-validation/main/docs/acceptance/evidence/manual/H-15-message-not-announced.png)](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/acceptance/BUG-REPORTS.md)

*A documented defect: Windows Narrator does not announce this error message. A screenshot cannot show that, so see the [transcript of what Narrator said](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/acceptance/evidence/manual/narrator-speech.txt).*

- Recommended against wider use for now: 4 of 10 acceptance criteria are not met, all because of accessibility or missing feedback. The workflow itself, access protection, small screens and 200 % zoom passed, with one filter that is cut off at 320 pixels.
- Documented 12 defects, three of them high severity. One example: labels chosen with the keyboard are silently lost when the menu is left with Tab.
- Built 79 acceptance tests that pass in CI in Chrome, Firefox, an emulated Android phone and an emulated iPhone. 14 more tests reproduce the known defects.
- Phones were emulated. Physical devices and NVDA were not tested.

<details>
<summary>More results</summary>

- Assessed 20 WCAG 2.2 criteria with keyboard, zoom, axe and two screen readers. Most defects were not found by the automated scan.
- Carried out a manual session on Windows with keyboard, small screen, 200 % zoom and Windows Narrator. It confirmed five defects, corrected one finding and found a new one: Narrator does not announce error messages.
- Showed that Gitea 1.27.3 still has most of the defects, so an upgrade to it does not solve them.

</details>

**Deliverables:** [Recommendation](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/acceptance/RECOMMENDATION.md) · [Accessibility assessment](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/acceptance/ACCESSIBILITY.md) · [Bug reports](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/acceptance/BUG-REPORTS.md) · [Test plan](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/acceptance/TEST-PLAN.md) · [Manual session](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/acceptance/MANUAL-SESSION.md) · [Session notes](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/acceptance/SESSION-NOTES.md)

#### Webhook integration and SQL reconciliation

**Question:** Why do a reporting service and Gitea disagree about issues, and is the webhook integration reliable enough?

- Recommended against webhooks alone: events are complete and correct in normal operation, but some can be lost without anyone noticing. Showed that a regular reconciliation through the API closes these gaps for the current state of the issues in the test environment, but cannot restore the complete event history.
- Compared issue records, recorded events and received events with read-only SQL queries. A separate test proves that they find every kind of discrepancy.
- Built 63 integration tests in a CI workflow of their own, 29 of them also run with four webhook workers. 7 more tests reproduce the known defects.

<details>
<summary>More results</summary>

- Reproduced every reported symptom with a controllable receiver: missing events, duplicates after failures, a wrong status after quick updates and lost events after an outage. Which cause occurred in production could not be decided without its logs.
- Showed what Gitea really guarantees: one attempt without a retry, no fixed order, and a new delivery ID for every replay. With four workers, up to 23 of 41 rapid events arrived out of order.
- Documented 5 defects, two of them high severity, and 9 integration risks with safeguards. One example: an edit through the API that changes nothing switches off the issue events.
- Tested the recovery from outages: by replay, and through the API when the failed events are already deleted. A copy of the issues was correct again afterwards, including deleted issues and due dates that have no event.

</details>

**Deliverables:** [Recommendation](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/integration/RECOMMENDATION.md) · [Delivery investigation](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/integration/DELIVERY-INVESTIGATION.md) · [SQL reconciliation](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/integration/SQL-RECONCILIATION.md) · [Integration risks](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/integration/INTEGRATION-RISKS.md) · [Bug reports](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/integration/BUG-REPORTS.md) · [Test plan](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/integration/TEST-PLAN.md) · [Execution report](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/integration/EXECUTION-REPORT.md)

#### Access control

**Question:** Are permissions enforced at once in the browser, the API and Git?

- Recommended against wider adoption with 1.25.5: a removed collaborator can still fetch new private code through an old fork, users with read access can change the wiki, and a token limited to the user profile can push code.
- Built a permissions matrix from executed tests: 49 operations with six roles in the browser, the REST API, Git over HTTP and Git over SSH.
- Built 85 regression tests in a CI workflow of their own. 22 more tests reproduce the known defects. Wrong permissions set on purpose were detected.

<details>
<summary>More results</summary>

- Showed that direct access is correct: every reduced or removed permission applied to the next request, in open sessions, tokens and SSH. No refused operation changed the database or the repositories.
- Sent all 255 documented API operations on repositories without permission and compared the answers with those for a missing repository.
- Documented 9 defects, one critical and two high severity, and 5 risks from intended behaviour. Several defects were already published as vulnerabilities. They were found independently and reproduced.
- Compared three newer versions: the critical and both high severity defects do not occur there. The newest version needs its own validation first.

</details>

**Deliverables:** [Recommendation](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/security/RECOMMENDATION.md) · [Permissions matrix](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/security/PERMISSIONS-MATRIX.md) · [Defect reports](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/security/BUG-REPORTS.md) · [Risk assessment](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/security/RISK-ASSESSMENT.md) · [Test plan](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/security/TEST-PLAN.md) · [Manual evidence](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/security/MANUAL-TESTING.md) · [Execution report](https://github.com/Delta-Vortex/gitea-upgrade-validation/blob/main/docs/security/EXECUTION-REPORT.md)

### Restful Booker API Tests

**Repository:** [restful-booker-api-tests](https://github.com/Delta-Vortex/restful-booker-api-tests)

**Objective:** Test a hotel booking API, make the suite reliable in parallel execution, find out whether requests can be repeated safely when the network fails, and measure whether the API can carry the required load.

**Results**

- Documented 16 defects, one of them critical: a partial update of one booking date destroys the other.
- Suite of 146 tests: 89 regression, 19 resilience and browser, and 38 that detect known defects.
- Ten consecutive regression runs and three pairs of simultaneous runs passed in CI, each run against its own isolated API.
- Reproduced duplicate bookings after a lost response, and showed that Chrome can repeat an interrupted `POST` by itself. Recommended against automatic retries.
- Built a load test with its own generator. 30 requests per second for five minutes met all limits in six of six runs locally and in CI, with up to 10,000 bookings and a search p95 of at most 4.6 ms.
- Showed that the application and not the generator is the bottleneck, and that ten times more data cuts the highest load in short ramp tests roughly in half. The results were confirmed on a second machine in CI. No production system was available.

**Deliverables:** [Test plan](https://github.com/Delta-Vortex/restful-booker-api-tests/blob/main/docs/TEST-PLAN.md) · [Test results](https://github.com/Delta-Vortex/restful-booker-api-tests/blob/main/docs/TEST-RESULTS.md) · [Bug reports](https://github.com/Delta-Vortex/restful-booker-api-tests/blob/main/docs/BUG-REPORTS.md) · [Parallel execution](https://github.com/Delta-Vortex/restful-booker-api-tests/blob/main/docs/INVESTIGATION.md) · [Retry safety](https://github.com/Delta-Vortex/restful-booker-api-tests/blob/main/docs/RETRY-SAFETY.md) · [Performance](https://github.com/Delta-Vortex/restful-booker-api-tests/blob/main/docs/PERFORMANCE.md)

### Swag Labs QA Automation

**Repository:** [swag-labs-qa-automation](https://github.com/Delta-Vortex/swag-labs-qa-automation)

[![Swag Labs product page where every product has the same picture](https://raw.githubusercontent.com/Delta-Vortex/swag-labs-qa-automation/main/docs/evidence/BUG-008-same-image-for-all-products.png)](https://github.com/Delta-Vortex/swag-labs-qa-automation/blob/main/docs/BUG-REPORTS.md)

*A documented defect: every product shows the same picture for `problem_user`.*

**Objective:** Build a maintainable regression suite for login, inventory, cart and checkout on the Swag Labs demo shop.

**Results**

- 193 tests per browser in Chromium, Firefox and WebKit: 128 regression and 65 known-defect tests.
- Documented 8 defects with screenshots, one of them critical. Most affect `problem_user`, a demo account with built-in faults.
- Running the browsers in parallel reduced the CI workflow from 15 min 4 s to 5 min 55 s. Known-defect evidence went from 1004.9 MB to 130.9 MB with no loss of coverage. Both compare one run before with one run after.

**Deliverables:** [Test results](https://github.com/Delta-Vortex/swag-labs-qa-automation/blob/main/docs/TEST-RESULTS.md) · [Bug reports](https://github.com/Delta-Vortex/swag-labs-qa-automation/blob/main/docs/BUG-REPORTS.md) · [Framework and CI guide](https://github.com/Delta-Vortex/swag-labs-qa-automation/blob/main/docs/FRAMEWORK-AND-CI.md)

### Booking Duration DST

**Repository:** [booking-duration-dst](https://github.com/Delta-Vortex/booking-duration-dst)

**Objective:** Explain wrong booking durations around daylight saving changes, and decide whether upgrading date-fns from 2.28.0 to 4.2.1 fixes them.

**Results**

- Traced the reported error to how `intervalToDuration` compares local clock times. It is a known open issue in date-fns.
- Showed that all three documented defects exist in both versions, so the upgrade was not approved as the fix.
- Proposed a calculation that is correct for every tested booking in UTC, Europe/Oslo and America/Los_Angeles.
- 345 regression tests passed on Linux, Windows and in CI. 40 more tests reproduce the known defects.

**Deliverables:** [Investigation report](https://github.com/Delta-Vortex/booking-duration-dst/blob/main/docs/INVESTIGATION-REPORT.md) · [Bug reports](https://github.com/Delta-Vortex/booking-duration-dst/blob/main/docs/BUG-REPORTS.md)

### Order Cancellation Review

**Repository:** [order-cancellation-review](https://github.com/Delta-Vortex/order-cancellation-review)

**Objective:** Check a developer's claim that an order cancellation feature is ready for production, without changing the feature.

**Results**

- Recommended against release: one critical and three high severity defects, including that a customer can cancel another customer's order. The three high severity defects were shown in a test harness and depend on code that was not supplied.
- Showed that the supplied tests prove little. All three also passed against three deliberately broken versions of the feature.
- 15 of 19 tests pass. The other 4 fail on purpose, one for each open defect.

**Deliverables:** [Review report](https://github.com/Delta-Vortex/order-cancellation-review/blob/main/docs/REVIEW-REPORT.md) · [Defect reports](https://github.com/Delta-Vortex/order-cancellation-review/blob/main/docs/DEFECT-REPORTS.md) · [Test evidence](https://github.com/Delta-Vortex/order-cancellation-review/blob/main/docs/TEST-EVIDENCE.md) · [Product questions](https://github.com/Delta-Vortex/order-cancellation-review/blob/main/docs/PRODUCT-QUESTIONS.md)

## Tools and technologies

| Area | Used in the projects |
|---|---|
| Test automation | Playwright Test, page objects, fixtures, custom reporters |
| Accessibility | axe-core, Windows Narrator, Orca, WCAG 2.2 |
| Languages | TypeScript, JavaScript, SQL |
| Environments | Docker Compose, Node.js, PostgreSQL |
| CI/CD | GitHub Actions, parallel jobs, JUnit and HTML reports |
| Version control | Git, GitHub pull requests |

## Competencies

| Competency | Shown in |
|---|---|
| Manual functional and exploratory testing | Gitea |
| Acceptance and accessibility testing | Gitea |
| UI automation in several browsers | Swag Labs |
| API testing | Restful Booker, Gitea |
| Database and data integrity checks, SQL reconciliation | Gitea |
| Webhook and asynchronous integration testing | Gitea |
| Access control and authorization testing | Gitea |
| Upgrade, rollback and recovery testing | Gitea |
| Concurrency and network failure testing | Restful Booker, Order Cancellation |
| Performance and capacity testing | Restful Booker |
| Root cause analysis | Booking Duration, Restful Booker |
| Code review and evaluation of existing tests | Order Cancellation |
| CI pipelines | Swag Labs, Restful Booker, Booking Duration, Gitea |
| Bug reports | All projects |
| Release or upgrade recommendations | All projects |

## Testing and reporting methodology

1. **Requirements first.** Tests are linked to requirements or acceptance criteria. Unclear points are written down as questions or assumptions.
2. **Every failure is classified** as an application defect, a test defect or an environment problem.
3. **Known defects stay visible.** Their tests keep the normal assertions and run apart from the regression suite, so an unexpected red regression run always needs investigation. The cause can be a new application defect, a test defect or an environment problem.
4. **The tests are tested.** Broken versions, changed data or unit tests of the support code check that the suites notice real errors.
5. **Limitations are reported.** Each project states what was not tested and what the results do not prove.

> **About red CI checks:** the `known-defects` jobs in Gitea, Restful Booker and Booking Duration are meant to stay red while the documented defects exist.
