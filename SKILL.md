---
name: directorist-core-feature-extension
description: Audit, implement, test, and hand off Directorist Core features from a request, screenshot, or mockup. Use for Core changes that preserve existing configurations, follow native UI patterns, and need regression evidence or a focused pull request.
---

# Directorist Core Feature Extension

Use the request and any supplied reference to identify the capability and where users need it. Render new controls with the components, color, typography, spacing, and interaction patterns already used on the Directorist surface. Keep UI changes within the feature's scope.

For a reference with several sections, inventory the whole reference in its displayed order. Give each section its own plan item and field decision. Distinguish an existing field configured under a new label, an additional instance of an existing field type, a display or settings extension, a new data field or service, and functionality owned by an extension. When the user narrows the work to existing Core capabilities, continue with the Core items and record the deferred dependencies in the audit.

## Audit the current behavior before editing

1. Identify the screen, user role, action, and expected result from the reference. Specify which behavior is visible and which must be inferred or verified. Resolve consequential differences in defaults, permissions, persistence, or failure behavior from the current product or the user.
2. Read the applicable repository instructions. Record the branch, commit, and relevant local changes. Trace the actual implementation on that checkout. If the change touches the Settings Panel or Themes & Extensions page, follow its repository workflow. Route official extension work through the repository's extension router when applicable.
3. Establish the current behavior through its normal entry point in a suitable local or test environment. Follow the configured value from its owner and scope through reads, rendering, validation, writes, and subsequent consumers. Check whether an existing option, field, hook, or integration already provides the requested behavior. Use the [audit worksheet](references/audit-worksheet.md) for the evidence and report.

## Present the audit and choose the management flow

Before the first implementation edit, report what the feature does today, where it is managed, who can manage it, how the value takes effect, which existing flows depend on it, and how you will verify compatibility. Give the exact management path if one exists. For a new control, give the proposed location, owner, scope, default, save behavior, and effect on existing records. Distinguish observed runtime behavior from code-derived findings and gaps.

For a multi-section reference, explain the data entry path and display path for each part. Identify the source and calculation of example totals, percentages, ratings, and status labels before implementing them. Use the reference values to understand the layout. Production output requires stored data or a defined provider.

Reuse the existing source of truth when it fits the feature. Add a setting when users need to manage the behavior. Choose the effective value for old sites with missing or historical data and preserve their current behavior unless the user requests a change. Consider a flag only when the feature has a concrete rollout or control need.

For persistent changes, record **Migration required** as **Yes**, **No**, or **Unverified**, with evidence and rollback implications. Compare a fresh default, a legacy record missing the new key, and representative saved values before choosing a compatibility fallback or a migration. Follow the [migration decision checklist](references/audit-worksheet.md#migration-decision).

Proceed after the report for authorized implementation when the scope and compatibility policy are clear. If an unresolved product decision would change an existing default, data behavior, public contract, or management ownership, describe the consequence and ask only for that decision. Honor audit-only, plan-only, and explicit review requests.

## Implement and verify

- Ship the smallest change that works through the feature's normal entry points. Reuse the corresponding Core logic and integration hooks where their contracts fit. Keep existing option keys, template contracts, hooks, and API behavior compatible for existing callers. Update source and tracked build output if the repository requires both.
- Cover new and existing records according to the affected data path. If an upgrade requires migrating stored data, account for interrupted runs, safe retry, and what older code can read after rollback. Preserve the behavior of disabled or unused functionality.
- Verify the new feature with its actual roles and configuration, then replay the affected baseline on upgraded data. Check fresh-install behavior when defaults, installation, or directory configuration are involved. Use the [regression matrix](references/regression-matrix.md) to choose coverage from the audit.
- Report the implemented behavior, management path, test results, evidence gaps, and material compatibility or rollback concerns. Treat a source trace as evidence of a dependency and observed tests as evidence of behavior in the tested environment.

## Audit the affected UX

For a UI change, use the real WordPress flow from the user's entry point through the result. Check persistence, keyboard access, responsive behavior, and affected state changes using the [focused UX checklist](references/regression-matrix.md#focused-ux-audit). Use the available `ux-audit` skill for a requested full audit or a high-impact cross-surface change. Report the scope and coverage actually completed.

## Hand off the change

Use the [PR and screenshot workflow](references/pr-and-screenshot-handoff.md) when preparing or updating a PR. Check the actual base, current head, and scope of the diff. Record the management path, test steps, compatibility decision, and remaining verification gaps. Attach a short numbered set of red-highlighted captures for the main changed settings and their visible results. Keep the broader walkthrough as QA evidence.
