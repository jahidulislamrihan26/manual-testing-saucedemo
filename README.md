# Manual Testing: Sauce Demo E-commerce

[![CI](https://github.com/jahidulislamrihan26/manual-testing-saucedemo/actions/workflows/ci.yml/badge.svg)](https://github.com/jahidulislamrihan26/manual-testing-saucedemo/actions/workflows/ci.yml) Part of the [SQA portfolio](https://github.com/jahidulislamrihan26/sqa-portfolio).

A complete manual test package for https://www.saucedemo.com, built the way a QA team would hand it to a client.

## Result in one look
| | |
|---|---|
| Test cases | **87** across 14 requirements, all traced, all executed |
| Results | 60 pass, 27 fail (69.0%) |
| Defects | **20** with steps and evidence (11 genuine, 9 seeded by the site's test users) |
| Key findings | Login can be bypassed with a forged cookie (Critical); the cart cannot be opened with the keyboard (Critical); checkout accepts empty carts, false confirmations and repeat orders; keyboard focus is invisible |
| Recommendation | **Not ready for release** as a real shop (exit rule not met) |
| How it was executed | The steps are written for a human tester. Here they were executed in real browsers (Chrome and Edge) driven by scripts, so every result and screenshot is repeatable (see section 9 of the summary report) |
| Also verified | Real Edge 156, automated accessibility scan of 7 pages (clean), HTTP to HTTPS redirect, 320 px layout |

## What is inside
| Deliverable | File |
|---|---|
| Test strategy (approach, risk-based priorities, exit criteria) | [docs/01-test-strategy.md](docs/01-test-strategy.md) |
| Test plan (scope, data, schedule, open questions) | [docs/02-test-plan.md](docs/02-test-plan.md) |
| Exploratory testing charters with session notes | [docs/03-exploratory-charters.md](docs/03-exploratory-charters.md) |
| Accessibility, usability, security, compatibility checklists | [docs/04-checklists.md](docs/04-checklists.md) |
| **Test summary report** (start here) | [docs/05-test-summary-report.md](docs/05-test-summary-report.md) |
| Defect workflow: report fields, severity vs priority, life of a defect, and the [Jira import file](defects/jira-import.csv) | [docs/06-defect-workflow.md](docs/06-defect-workflow.md) |
| Excel workbook: dashboard, test cases, traceability matrix, defect log | [test-suite/SauceDemo-Test-Suite.xlsx](test-suite/SauceDemo-Test-Suite.xlsx) |
| Test cases as CSV | [test-suite/test-cases.csv](test-suite/test-cases.csv) |
| Defect reports and log | [defects/](defects) |
| Screenshot evidence | [evidence/](evidence) |

## Skills shown
Requirement derivation and traceability, risk-based test design, equivalence partitioning, boundary analysis, negative and security-minded testing, exploratory charters, persona-based testing, severity and priority judgement, evidence-based defect reporting, clear reporting of what was **not** tested.

## Rebuild the workbook
```bash
cd tools
npm install
npm run build
```
Edit `tools/suite-data.js` to change cases, defects or results; the workbook, CSVs, defect pages and metrics regenerate.

## Related projects
- [playwright-ui-automation-pom](https://github.com/jahidulislamrihan26/playwright-ui-automation-pom): automates 82 of these 87 cases and captures all 20 defects as expected-failure tests (see its traceability table).
- [cypress-e2e-saucedemo](https://github.com/jahidulislamrihan26/cypress-e2e-saucedemo) and [selenium-pytest-saucedemo](https://github.com/jahidulislamrihan26/selenium-pytest-saucedemo): the same site automated in Cypress (74 of these 87 cases, 18 defects captured) and in Selenium with Python (80 cases, all 20 defects captured), each with a generated traceability table back to this suite.
- [qa-templates](https://github.com/jahidulislamrihan26/qa-templates): the blank versions of the documents in this package (test plan, test case, bug report, summary report).
- [api-testing-newman-openapi](https://github.com/jahidulislamrihan26/api-testing-newman-openapi) and [k6-performance-testing](https://github.com/jahidulislamrihan26/k6-performance-testing): API and performance testing projects.
