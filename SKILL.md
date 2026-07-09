---
name: resolve-wp-support-ticket
description: Investigate, reproduce, fix, verify, and document customer-reported issues for WordPress plugins.
---

# Resolve WordPress Support Ticket

## Purpose

Investigate, reproduce, fix, verify, and document customer-reported issues for WordPress plugins.

The working directory is the plugins repository. All supported products are already available locally.

---

# Product Identification

Before making any code changes:

1. Read the support ticket carefully.
2. Identify every product mentioned in the ticket.
3. Locate the corresponding plugin(s) in the current repository by matching the **Plugin Name** from the support ticket with the plugin title declared in the plugin's main PHP file (the `Plugin Name` header).
4. If multiple products are involved, identify all relevant plugins.
5. Limit the investigation and code changes to the affected products unless another plugin is proven to be the root cause.

If no matching plugin can be found:

* Search the repository for the plugin title.
* If still not found, stop and report that the required product is not available locally.

---

# Production Investigation

If WordPress Admin credentials are provided:

* Investigate the issue on the production site.
* Use Agent Browser whenever browser interaction is required.
* Production access is for investigation only.

Do **not** modify:

* Plugin files
* Theme files
* Database records
* Site configuration
* Installed plugins
* Installed themes

Only gather information necessary to reproduce and understand the issue.

---

# Local Development Workflow

All fixes must be implemented locally.

1. Locate the affected plugin(s).
2. Fetch the latest changes from the upstream repository.
3. Create a branch from `upstream/development`.
4. Reproduce the issue locally.
5. Implement the fix.
6. Verify the fix.
7. Run relevant tests if available.
8. Ensure no regressions are introduced.
9. Commit the verified fix.
10. Push the branch.
11. Create a pull request targeting `upstream/development`.

Example:

```bash
git fetch upstream
git checkout upstream/development
git checkout -b fix/<ticket-reference>
```

---

# Investigation Process

Before modifying code:

* Understand the reported issue.
* Reproduce it.
* Trace the execution flow.
* Identify the root cause.
* Determine the affected files, classes, hooks, APIs, and components.
* Confirm the root cause before implementing a fix.

Do not rely solely on the customer's diagnosis. Validate it with evidence.

---

# Implementation Guidelines

* Keep the fix minimal.
* Avoid unrelated refactoring.
* Follow the project's coding standards.
* Preserve backward compatibility.
* Consider security, performance, and edge cases.

---

# Verification

Verify that:

* The reported issue is resolved.
* Existing functionality continues to work.
* No regressions are introduced.
* Related workflows still function correctly.

Use Agent Browser for UI verification when appropriate.

---

# Pull Request

When the ticket is resolved, create a pull request against `upstream/development`.

The PR description must clearly answer:

* Why this PR is needed
* What was done in the PR
* Acceptance criteria

Write acceptance criteria for the PR reviewer: clear steps or conditions they can use to verify the PR. Do not use acceptance criteria to list verification already performed by the implementer.

---

# Deliverables

Provide a report containing:

## Products Identified

List the plugin(s) identified from the support ticket and their local directory names.

## Investigation Summary

* Reproduction status
* Findings
* Root cause

## Solution

* What changed
* Why it fixes the issue
* Why the solution is safe

## Files Modified

List every modified file with a short explanation.

## Verification

* Tests performed
* Manual verification
* Regression checks

## Git

* Branch name
* Commit message
* Pull request title
* Pull request URL
* Pull request description

---

# Success Criteria

A support ticket is considered resolved when:

* The correct product(s) have been identified.
* The issue has been reproduced or thoroughly investigated.
* The root cause has been confirmed.
* A minimal, safe fix has been implemented locally.
* The fix has been verified.
* A pull request has been created against `upstream/development`.
* The pull request description explains why the PR is needed, what was done, and the acceptance criteria.
* A complete technical report has been produced.
