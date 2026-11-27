# Playwright TypeScript Foundations

[![Playwright Tests](https://github.com/Harender0123/playwright-ts-01-foundations/actions/workflows/playwright.yml/badge.svg)](https://github.com/Harender0123/playwright-ts-01-foundations/actions/workflows/playwright.yml)
![Playwright](https://img.shields.io/badge/Playwright-E2E-2EAD33?logo=playwright&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-26%20LTS-339933?logo=nodedotjs&logoColor=white)

A clean, production-style starting point for end-to-end test automation with **Playwright** and **TypeScript**. Tests run on **Chromium, Firefox and WebKit**, produce an HTML report, and run automatically on every push through **GitHub Actions**.

This is **Part 1** of my `QA-Automation-Lab` series, where I build Playwright projects step by step, from fundamentals to a complete framework.

## What's inside

- Playwright Test project written in TypeScript
- Cross-browser test runs: Chromium, Firefox, WebKit
- HTML test report
- GitHub Actions CI workflow that runs the tests on every push and pull request
- `.gitignore` that keeps reports, test results and saved login sessions out of the repo

## Tech stack

| Tool | Purpose |
|---|---|
| Playwright | Browser automation and test runner |
| TypeScript | Typed test code |
| Node.js 26 LTS | Runtime |
| GitHub Actions | Continuous integration |

## Project structure

```
.
├── .github/workflows/playwright.yml   # CI pipeline
├── tests/example.spec.ts              # Example end-to-end tests
├── playwright.config.ts               # Playwright configuration
├── package.json
└── package-lock.json
```

## Getting started

**Prerequisites:** Node.js 26 LTS and Git.

```bash
# 1. Clone the repository
git clone https://github.com/Harender0123/playwright-ts-01-foundations.git
cd playwright-ts-01-foundations

# 2. Install dependencies
npm ci

# 3. Install the Playwright browsers
npx playwright install
```

## Running the tests

```bash
# Run all tests on all browsers
npx playwright test

# Run on Chromium only
npx playwright test --project=chromium

# Run in interactive UI mode
npx playwright test --ui

# Run in debug mode
npx playwright test --debug

# Open the HTML report
npx playwright show-report
```

## Continuous integration

Every push to `main` triggers the **Playwright Tests** workflow in GitHub Actions. It installs dependencies and browsers on a clean machine, runs the full suite, and uploads the HTML report as an artifact.

## QA-Automation-Lab series

| # | Project | Focus | Status |
|---|---|---|---|
| 01 | `playwright-ts-01-foundations` | Setup, locators, assertions, first tests | In progress |
| 02 | `playwright-ts-02-saucedemo-ui-framework` | Page Object Model, fixtures, reporting | Planned |
| 03 | `playwright-ts-03-api-testing-suite` | API testing with Playwright | Planned |
| 04 | `playwright-ts-04-banking-e2e-framework` | End-to-end framework for a banking domain app | Planned |
| 05 | `playwright-ts-05-ci-cd-pipeline` | Parallel runs, Docker, advanced CI/CD | Planned |

## About the author

**Harender**, Senior QA Engineer with 9+ years of experience in test automation (Selenium, Java, TestNG, API testing) across Banking and Insurance. I am building this series to move my automation skills to Playwright and TypeScript, and to document the journey in public.

GitHub: [@Harender0123](https://github.com/Harender0123)