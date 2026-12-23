# Hi there 👋

QA Team Lead with 12+ years in test automation (Selenium, Appium, Playwright, REST APIs, CI/CD).
These days I build **AI-first QA** workflows with [Claude Code](https://claude.com/claude-code):
AI that designs test cases, writes automation PRs and heals broken locators, with a human
reviewing what matters.

**[See my portfolio](https://khushkelowna.github.io/)**: five projects, each with a one-minute story and a live demo.

## AI-first QA lab

Three public projects that work together. Every requirement, test case and test is traced end to end.

```
app spec (REQ-…)  →  AI-designed test case (TC-…)  →  Playwright / Appium test  →  results back on the radar
```

### 1. [Flaky Test Radar](https://github.com/KhushKelowna/flaky-test-radar): the app under test

A dashboard that collects CI test results and flags flaky tests (tests that pass and fail on the
same commit). Next.js, Postgres, a GitHub Action for uploads and an Expo mobile app. It tracks
its own CI.

**[Live demo](https://flaky-test-radar.vercel.app/dashboard)** (synthetic data, refreshed daily)

<a href="https://flaky-test-radar.vercel.app/dashboard"><img src="https://raw.githubusercontent.com/KhushKelowna/flaky-test-radar/main/docs/screenshots/dashboard.png" alt="Flaky Test Radar dashboard" width="600"></a>

### 2. [spec-to-test-cases](https://github.com/KhushKelowna/spec-to-test-cases): AI test design

Claude Code subagents read the app's specs and draft test cases, each traced to a quoted
requirement line with a confidence score. A reviewer agent challenges them, and only the
low-confidence ones go to a human. 45 requirements, 130 test cases.

**[Live coverage dashboard](https://khushkelowna.github.io/spec-to-test-cases/)**

<a href="https://khushkelowna.github.io/spec-to-test-cases/"><img src="https://raw.githubusercontent.com/KhushKelowna/spec-to-test-cases/main/docs/images/dashboard-requirement.png" alt="Coverage dashboard" width="600"></a>

### 3. [flaky-test-radar-e2e](https://github.com/KhushKelowna/flaky-test-radar-e2e): automation PRs and self-healing

Playwright (web and API) and Appium (Android) tests for the radar, written with Claude Code.

- Label an issue `automate` and Claude opens a pull request that automates the test case.
- A nightly run against the live app heals a renamed `data-testid` and opens a fix PR.
- Claude Code hooks block hard waits, `.skip` and raw locators before they are written.
- The suite found real bugs in the app, fixed through the app's own PRs.

## Stack

TypeScript · Playwright · Appium / WebdriverIO · Next.js · Postgres · Expo · GitHub Actions ·
Docker · Claude Code (subagents, skills, hooks, GitHub Action)

All data in these projects is synthetic.
