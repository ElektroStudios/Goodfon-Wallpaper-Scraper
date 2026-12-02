---
name: goodfon-wallpaper-scraper
description: Maintain, review, refactor and test Goodfon Wallpaper Scraper, a VB.NET net48 Windows console application. Apply to configuration, URL and HTML parsing, authorized HTTP sessions, account state, concurrency, history, file integrity, console diagnostics, ETA, native interop, MSTest, CI and release work. Usar al corregir errores, revisar código, añadir pruebas o mantener este repositorio.
---

# Goodfon Wallpaper Scraper

Use this skill for all work on this repository. Respond to the owner in Spanish; use English for code, XML documentation, tests, commit messages and README. Preserve the existing bilingual manual.

## Required workflow

1. Inspect the actual supplied checkout, including user changes, solution, project files and relevant tests. Read [coding standards](references/coding-standards.md) in full and [repository and standards](references/repository-and-standards.md) before editing.
2. Load all relevant specialized references: [configuration and parsing](references/configuration-and-parsing.md), [sessions and HTTP](references/sessions-and-http.md), [concurrency and file integrity](references/concurrency-and-file-integrity.md), [console and interop](references/console-and-interop.md).
3. Read [lessons and regressions](references/lessons-and-regressions.md) before changing behavior. Treat historical conversation claims as evidence to check, not authoritative current requirements. Investigate static risks only within authorized scope.
4. Follow [testing and verification](references/testing-and-verification.md) and [delivery and release](references/delivery-and-release.md). Respect explicit static-only requests; never invent build or test results.

## Non-negotiable boundaries

- Preserve data and public behavior, except requested corrections. Do not lose existing history compatibility or silently overwrite unrelated files.
- Operate only with authorized content, credentials and access. Respect provider terms, access restrictions, download quotas, rate limits and Retry-After. Stop or defer when access is denied or quota is exhausted; do not extend or optimize evasion through account switching, VPN changes or other means. Existing legacy behavior is not a mandate to retain or improve circumvention. Never test using live accounts, restricted content, VPN automation or actual network access without explicit legitimate authorization.
- Protect all credentials, cookies and session data in every build configuration, including DEBUG. Do not copy real configuration or private notes into logs, test fixtures or deliverables.
- Keep net48 compatibility, existing MSTest, and native ABI correctness. Do not import unrelated repository-specific behavior. No unrelated refactors, dependency migrations or analyzer suppressions.

## Definition of done

Review callers and all affected paths, add deterministic regression tests where applicable, preserve file encoding and classic project registration, report actual verification and limitations, and provide the requested delivery with an English commit title/body for code changes. No commit, push or release unless explicitly authorized.
