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

## Procedures

### 1. Initializing a Changelog
If no `CHANGELOG.md` exists, create one with the following header:
```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### 2. Adding to "Unreleased"

When a user describes a change they just made:

Find the ## [Unreleased] section.

Add a bullet point under the appropriate category, describing the feature or change without listing individual file names.

Use concise language focused on the user-facing impact. For example:
- ✅ "Multi-user authentication pages" instead of "Created pages/sign_up.py, pages/sign_in.py, pages/forgot_password.py"
- ✅ "Fixed import preview highlighting" instead of listing specific files
- ✅ "Added per-user database isolation with backward-compatible db_path parameter"

Use the imperative mood (e.g., "Add logging" instead of "Added logging") or past tense consistently based on the existing file style.

### 3. Creating a New Release

When the user is ready to release (e.g., "Release version 1.1.0"):

Move everything under ## [Unreleased] into a new version header.

Format the header as: ## [X.Y.Z] - YYYY-MM-DD (ISO date format).

Update the link references at the bottom of the file (if applicable).

Reset the ## [Unreleased] section at the top.

### Best Practices Checklist
[ ] Are dates in YYYY-MM-DD format?
[ ] Is the [Unreleased] section at the top?
[ ] Are breaking changes clearly visible?
[ ] Did I avoid listing individual file names—focusing on features instead?
[ ] Did I avoid "noise" like "fixed typo" or "updated README" unless they are truly notable?
[ ] Is the language user-focused rather than implementation-focused?

### How to use this Skill
1. **Initial Setup**: Tell Claude, "Initialize a changelog for this project following the Keep a Changelog standard."
2. **Ongoing Work**: After completing a feature, say "Add 'User authentication via OAuth' to the changelog."
3. **Releasing**: When you're ready to tag a version, say "Prepare a new release 1.2.0 for today."