# GutCheck Project Wiki

Welcome to the GutCheck project wiki! This resource is designed to help contributors, maintainers, and users understand the architecture, development process, CI/CD, and best practices for the GutCheck iOS app.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Architecture & File Structure](#architecture--file-structure)
- [Development Workflow](#development-workflow)
- [CI/CD & Automation](#cicd--automation)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Code Citations](#code-citations)
- [Resources](#resources)

---

## Project Overview

GutCheck is a SwiftUI-based iOS app for gastrointestinal symptom tracking, meal logging, and AI-powered analysis. It uses Firebase, Core Data, and HealthKit for data management and analytics.

---

## Architecture & File Structure

- **GutCheck/**: Main app entry, configuration, and resources.
- **Models/**: Core data structures (Meal, Symptom, UserProfile, FoodItem).
- **Views/**: UI screens, organized by feature (Dashboard, MealLogging, SymptomLogging, Calendar, Analysis, Settings, Authentication).
- **ViewModels/**: Logic and bindings for each view.
- **Services/**: Utilities and shared logic (AI, Firebase, Sync, Local Storage, Barcode, HealthKit, Mock Data).
- **Resources/**: Assets, localization, privacy policy, Firebase config.
- **Tests/**: Unit and integration tests for all major features.

---

## Development Workflow

- Use feature branches for all new work.
- Submit pull requests for code review.
- Write unit and UI tests for new features.
- Keep Apple Sign In code commented out unless you have a paid developer account.
- Use the DebugView for development-only tools; remove before production.
- Sensitive files (e.g., `GoogleService-Info.plist`) should not be committed.

---

## CI/CD & Automation

The repository uses two GitHub Actions workflows:

### `ios.yml` — iOS Build & Test

Triggers on `push` and `pull_request` to `main` and `development`. Runs on `macos-15` with Xcode 16.2.

**Key steps:**
1. Checkout code (`actions/checkout@v4`)
2. Set up Xcode 16.2
3. Cache Swift Package Manager and DerivedData
4. Create a mock `GoogleService-Info.plist` (real config is not committed)
5. Resolve Swift Package dependencies
6. **Prepare iOS Simulator** — detects an available simulator UDID dynamically and downloads the iOS platform runtime if not installed. Exports `SIMULATOR_UDID` to the environment.
7. Build with `xcodebuild` using `-destination "id=$SIMULATOR_UDID"`
8. Run unit tests (UI tests skipped in CI) with code coverage enabled
9. Upload coverage to Codecov
10. Upload build logs as artifacts on failure

> ⚠️ **Important:** Do not use `-destination "platform=iOS Simulator,name=iPhone 16,OS=latest"` — the iOS runtime is not pre-installed on GitHub-hosted `macos-15` runners and this will fail with exit code 70. Always use the UDID-based destination resolved at runtime.

### `codeql.yml` — CodeQL Security Analysis

Triggers on `push` and `pull_request` to `main` and `development`, and on a weekly schedule (Mondays at 08:00 UTC).

Analyzes two language targets:
- **swift** (runs on `macos-15`, build-mode: manual)
- **actions** (runs on `ubuntu-latest`, build-mode: none)

**Key notes:**
- Uses `actions/checkout@v4`
- The **Default CodeQL setup** in repository Security settings must be **disabled**. Running both the default setup and this advanced workflow simultaneously causes a SARIF conflict: `CodeQL analyses from advanced configurations cannot be processed when the default setup is enabled`.
- The Swift job uses a UDID-based simulator destination (same pattern as `ios.yml`) to avoid the iOS runtime not-installed error.
- Branch triggers must match the actual branch names in use (`development`, not `develop`).

### Action Version Reference

| Action | Version in use |
|---|---|
| `actions/checkout` | `@v4` |
| `actions/cache` | `@v5` |
| `actions/upload-artifact` | `@v4` |
| `codecov/codecov-action` | `@v5` |
| `maxim-lobanov/setup-xcode` | `@v1` |
| `github/codeql-action/init` | `@v4` |
| `github/codeql-action/analyze` | `@v4` |

---

## Testing

- Unit tests for all major features in `Tests/`.
- UI tests for authentication and core flows.
- Run tests locally before pushing or opening a PR.
- UI tests are skipped in CI (`-skip-testing:GutCheckUITests`) to reduce build time.

---

## Troubleshooting

- **Build Issues:** Try deleting DerivedData and resetting Swift Package dependencies.
- **Simulator Issues (exit code 70):** This means `xcodebuild` cannot find a matching iOS Simulator destination. Do not use `OS:latest` or `name:iPhone 16` — use the UDID-based destination pattern in `ios.yml`. If the iOS runtime is missing, the workflow will download it automatically via `xcodebuild -downloadPlatform iOS`.
- **Firebase:** Ensure `GoogleService-Info.plist` is present locally (not checked into git). The CI workflow generates a mock version automatically.
- **CI Failures:** Check the GitHub Actions logs for dependency or test failures.
- **Xcode Version:** The project targets Xcode 16.2 (`macos-15` runner). Ensure your local Xcode version matches to avoid project format mismatches.
- **CodeQL SARIF conflict:** If you see `CodeQL analyses from advanced configurations cannot be processed when the default setup is enabled`, go to **Settings → Security → Code security and analysis** and disable the Default CodeQL setup.

---

## Code Citations

This project's CI workflow is inspired by open-source examples:
- kokwanimohit1803/CICDExample
- prplecake/Swift-Landmarks
- Cay-Zhang/RSSBud (MIT License)
- jiamitegong118/666
- OpenEmu/OpenEmu

---

## Resources

- GutCheck_Developer_Guide.md
- GutCheck_Architecture_Plan.md
- CONTRIBUTING.md
- README.md

---

_Last Updated: March 2026_