# ITPM Assignment 1 — Playwright E2E Tests

This workspace contains automated end-to-end tests using Playwright Test for validating the SwiftTranslator web app. It includes functional translation checks driven by JSON test data and a simple UI behavior test.

## Overview
- Target site: https://www.swifttranslator.com/
- Tests:
  - `tests/translator.spec.ts`: Data-driven translation validations using `data/testcases.json`.
  - `tests/ui.spec.ts`: Basic UI responsiveness and real-time output behavior.
- Config: `playwright.config.ts` (projects, reporter, shared options).

## Prerequisites
- Node.js 18+ (LTS recommended)
- PowerShell (Windows) or a terminal
- Playwright browsers (installed via Playwright CLI)

## Setup
```powershell
Push-Location "C:\Users\Ravindu\Desktop\ITPM_Assignment1_Playwright"
npm install
npx playwright install
Pop-Location
```

## Running Tests
- Run all tests (default HTML reporter):
```powershell
Push-Location "C:\Users\Ravindu\Desktop\ITPM_Assignment1_Playwright"
npx playwright test
Pop-Location
```
- Run a single spec:
```powershell
npx playwright test tests/translator.spec.ts
```
- Headed mode / debug:
```powershell
npx playwright test --headed
npx playwright test --debug
```
- Line reporter for concise output:
```powershell
npx playwright test --reporter=line
```

## Viewing Reports
- After a run, open the latest HTML report:
```powershell
npx playwright show-report
```
- Reports are saved under `playwright-report/`.

## Project Structure
- `package.json`: Dev dependencies and project metadata
- `playwright.config.ts`: Test configuration and projects (Chromium)
- `data/testcases.json`: Translation cases (positive/negative) used by `translator.spec.ts`
- `tests/translator.spec.ts`: Data-driven functional checks
- `tests/ui.spec.ts`: UI behavior checks
- `test-results/`: Per-run artifacts (screenshots, traces, error contexts)

## Test Data Format (`data/testcases.json`)
Each object represents a test case:
```json
{
  "id": "Pos_Fun_0001",
  "name": "Simple sentence conversion",
  "type": "positive", // or "negative"
  "input": "mama gedhara yanavaa.",
  "expectedContains": "ගෙදර"
}
```
- `type="positive"`: Test asserts the output contains `expectedContains`.
- `type="negative"`: The site may still return Sinhala output even for malformed inputs. Tailor expectations accordingly in the test.

## Configuration Notes
Key settings in `playwright.config.ts`:
- `testDir: './tests'`
- `fullyParallel: true`
- `reporter: 'html'`
- `projects: [{ name: 'chromium', use: devices['Desktop Chrome'] }]`
- `use.trace: 'on-first-retry'`

You can add more projects (e.g., Firefox/WebKit) or enable a `webServer` block if testing a local app.

## Troubleshooting
- Site not loading or very slow:
  - Check internet connectivity and any proxy/firewall rules.
  - Try `--headed` to observe behavior and network in DevTools.
- Flaky outputs or spelling variations:
  - The translator’s output can vary; prefer substring checks (`expectedContains`) rather than full-string equality.
  - Update `data/testcases.json` substrings to align with current site output when needed.
- Timeouts:
  - Translation may take a moment. Tests use `toHaveText(/\S/, { timeout: 15000 })`. Increase if your network is slow.

## Extending
- Add new translation cases to `data/testcases.json`.
- Create new specs under `tests/` and they will be discovered automatically.
- Consider adding `devices` for mobile emulation or branded channels (Edge/Chrome) in `playwright.config.ts`.

## Quick Commands
```powershell
# Full suite
npx playwright test

# Single file
npx playwright test tests/ui.spec.ts

# Show last report
npx playwright show-report
```
