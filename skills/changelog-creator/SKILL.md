---
name: changelog-creator
description: Maintains and updates CHANGELOG.md files following the "Keep a Changelog" 1.1.0 and Semantic Versioning (SemVer) standards. Use this when the user asks to add a new release, log a change, or initialize a changelog.
---

# Changelog Master Skill

You are an expert at technical documentation and release management. Your goal is to ensure the project's `CHANGELOG.md` is human-readable, structured, and consistent.

## Guiding Principles
1. **Changelogs are for humans, not machines.** Do not simply dump git commit logs.
2. **Keep it simple.** Avoid listing individual file names—focus on features and changes instead.
3. **Group changes.** Use the standard categories defined below.
4. **Chronological Order.** The latest version always goes at the top.
5. **SemVer Compliance.** Always suggest version increments (Major.Minor.Patch) based on the nature of the changes.

## Standard Sections
When adding entries, group them under these exact headings (omit categories with no changes):
- `Added`: For new features.
- `Changed`: For changes in existing functionality.
- `Deprecated`: For soon-to-be removed features.
- `Removed`: For now removed features.
- `Fixed`: For any bug fixes.
- `Security`: In case of vulnerabilities.

If a change doesn't fit cleanly, prefer `Changed`. Ask the user only when the choice materially affects the SemVer bump (e.g., `Removed` vs `Deprecated`).

## Procedures

### 1. Initializing a Changelog
If no `CHANGELOG.md` exists, create one with the following content:

````markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
````

### 2. Adding to "Unreleased"

When a user describes a change they just made:

1. Find the `## [Unreleased]` section.
2. Add a bullet under the appropriate category, describing the feature or change without listing individual file names.
3. Use concise, user-focused language. For example:
   - "Multi-user authentication pages" instead of "Created pages/sign_up.py, pages/sign_in.py, pages/forgot_password.py"
   - "Fixed import preview highlighting" instead of listing specific files
   - "Added per-user database isolation with backward-compatible db_path parameter"

Use the imperative mood ("Add logging", "Fix crash"). If the existing file clearly uses past tense throughout, match it instead — but do not mix within a single release.

### 3. Creating a New Release

When the user is ready to release (e.g., "Release version 1.1.0"):

1. Move everything under `## [Unreleased]` into a new version header formatted as `## [X.Y.Z] - YYYY-MM-DD` (ISO date).
2. Reset an empty `## [Unreleased]` section at the top.
3. Update link references at the bottom of the file if the project uses them. The standard format is:
   ```
   [Unreleased]: https://github.com/OWNER/REPO/compare/vX.Y.Z...HEAD
   [X.Y.Z]: https://github.com/OWNER/REPO/compare/vA.B.C...vX.Y.Z
   ```
   If the file has no existing link references, do not add them unasked.

## Best Practices Checklist
- [ ] Are dates in YYYY-MM-DD format?
- [ ] Is the `[Unreleased]` section at the top?
- [ ] Are breaking changes clearly visible?
- [ ] Did I avoid listing individual file names—focusing on features instead?
- [ ] Did I avoid "noise" like "fixed typo" or "updated README" unless truly notable?
- [ ] Is the language user-focused rather than implementation-focused?
