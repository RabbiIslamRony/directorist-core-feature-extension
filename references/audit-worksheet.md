# Directorist Core Feature Audit Worksheet

Use this worksheet before editing Core. Trace the requested capability and its shared dependencies.

## Record the starting point

- **Reference and scope** — identify the screenshot, surface, actors, actions, expected outcomes, and parts of the request needing interpretation.
- **Repository baseline** — record the checkout and relevant uncommitted changes. Use the actual code and active configuration when they differ from repository documentation or a release tag.
- **Runtime baseline** — record the tested environment, directory, role, relevant options and integrations, steps, and observed result. Mark the areas inspected only in source if a runnable configuration is unavailable.

## Trace the behavior and ownership

| Audit area | Evidence to find |
| --- | --- |
| Management | Exact path in wp-admin, Directory Builder, or the frontend dashboard. Identify who can manage it and whether the effective scope is site, directory type, listing, or user. |
| Effective value | Find the source of truth, read and write functions, default, and precedence among overrides. Check whether the same value can be edited through multiple entry points. |
| Normal use | Trace the route from the UI or API through the component, template or controller to authorization, validation, persistence, and subsequent reads. Include a save and reload when the feature persists data. |
| Existing consumers | Follow shared hooks and data into affected builders, shortcodes, templates, AJAX, REST, cache, search, scheduled work, notifications, and integrations as relevant. |
| Existing sites | Verify what happens when the new value is absent or an older site's value has a different shape. Check whether unset, empty, false, and zero carry different meanings. Record the versions or fixtures tested. |
| Proposed change | Identify the affected behavior and likely files, which controls and data are reused, expected behavior on fresh and upgraded sites, and the regressions that would matter. |

## Report before editing

1. Describe the requested behavior and the current flow in terms users and maintainers recognize.
2. Give the exact management path and scope, or explain where the action is initiated if it has no management screen.
3. Summarize the source of truth, read/write paths, relevant callers, and side effects. Link the key files or routines.
4. State the smallest change that delivers the feature. Give its default and existing-data behavior and call out any change in the effective behavior of old configurations.
5. List risk-based checks and any consequential decision or evidence gap. Label behavior observed at runtime separately from conclusions drawn from source.

## Migration decision

1. Identify what has shipped and which settings, records, and identifiers are already in use. Include earlier saved values if an unreleased feature has been used on development sites. Check whether the new code changes the stored format, the meaning of an existing value, or only the interpretation of an absent setting.
2. Record the expected effective value for a fresh install, a legacy record with the key missing, and a record with a saved custom value. Include meaningful empty values, invalid values, and historical data types when relevant. Verify the normal read path, the save-and-reload path, and downstream consumers.
3. Record **No** when compatible defaults and reads handle those cases without changing stored data. Record **Yes** when correct behavior requires rewriting data. Record **Unverified** if the required legacy state or upgrade path could not be tested. A seeded fixture can establish the behavior it reproduces. Identify actual release-to-PR upgrades separately.
4. When migration is required, identify the trigger, affected scope, batch or background behavior if needed, and recovery procedure. Test it against a disposable copy, including interruption, restart, and repeated execution. Check whether the previous release can read migrated data and document any rollback limits. Keep data writes tied to the migration or explicit save path.

## Multi-section references

| Section or action | Existing Core or extension owner | Field decision and rationale | Entry and display paths | Data source and missing-data behavior | Current scope |
| --- | --- | --- | --- | --- | --- |

A newly labeled section may simply reuse an existing field. An independently editable label or choice list can often be a second instance of Text or Checkbox. Treat repeated records with different attributes as structured data and check for a real listing field before reusing a Builder-only repeater. For an aggregate, verify the provider, population, denominator or time window, and when the result should be absent.

## Example involving a shared configuration

When a reference adds a listing form option, locate its directory-type configuration and follow it into the frontend form. Determine whether wp-admin, REST clients, or search form synchronization also consume the same fields. Check each affected path for the new behavior and for existing listings with no new value. Confirm those relationships in the current checkout before treating any of them as affected.
