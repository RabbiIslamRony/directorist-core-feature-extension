# Directorist Core Feature Regression Matrix

Select cases supported by the audit and add cases specific to the feature. Run through the actual entry point with representative records. Record the scenario, environment, expected result, observed result, and evidence or verification gap.

| Case | When it matters | Check |
| --- | --- | --- |
| Existing flow before and after | The feature extends or shares an existing flow | Compare the same role, configuration, and data before and after. Preserve previous results and side effects outside the requested change. |
| Existing site after upgrade | There is a saved configuration or an existing user flow | Use data created before the change. Check custom saved values, relevant historical formats, and the fallback for a missing new value. |
| Fresh install or new directory | A default or setup path is affected | Confirm the intended default and the first use or save under the expected settings. |
| New behavior | Every implementation | Exercise the first action through the intended UI or API, including the resulting state and visible feedback. For persistent values, save, reload, and confirm downstream reads. |
| Permissions and failures | A new action or setting reads or writes data | Check relevant roles, invalid input, denied requests, and partial failure behavior. Verify scope isolation if several directories or users share the same site. |
| Alternate entry points | A component, model, template, or API is shared | Replay the relevant admin, frontend, shortcode, block, Elementor, REST, or extension path. Check existing integrations and template overrides where the affected contract reaches them. |
| UI fit | A control or interaction is added | Compare with existing controls and exercise keyboard access, focus, responsive layout, or RTL where the change affects them. |
| Cost and caching | The feature touches queries, assets, expensive work, or shared cache | Compare request/query cost or cache behavior against the baseline in a representative environment. Check that feature-specific work runs only on the paths that need it. |
| Aggregates and status | The reference shows counts, percentages, ratings, or a derived status | Check that displayed values come from the intended records, include the correct denominator or clock, and handle absent, zero, and historical data. |
| Undo or rollback | A disable action, staged rollout, migration, or persistent change needs recovery | Verify disable or reset behavior when provided. For migrations, check retry after interruption and older code reading new data. State any rollback limits. |

Use the repository's relevant checks and existing test suite. Add a focused regression test when a specific risk has no existing coverage and the change warrants automation. For a higher-impact release, document the staging smoke test, affected integration coverage, and the evidence that would trigger corrective action.

## Focused UX audit

Use a disposable site or test records. Record the revision, role, directory configuration, and entry point. Compare the affected base and changed states with the same data, theme, and viewport when available.

1. **Normal flow.** Start at the user's entry point and complete the task. Verify opening the control, changing the setting, saving, reloading, and observing the public result. Exercise reset, fallback, empty, and error states relevant to the change. Check status feedback and what the next user would see.
2. **Keyboard and naming.** Verify Tab order, visible focus, and activation with the expected keys. For pickers and dialogs, check a meaningful accessible name, selection state, Escape, and focus return. Check announced field labels and instructions. Use an accessibility scan when available to supplement the keyboard walkthrough.
3. **Responsive layout.** Include desktop, narrow mobile, and relevant intermediate widths or container sizes. Use long names and realistic content to check wrapping, clipping, overlap, tap targets, and scroll. Check RTL when the change affects direction, positioning, or generated styles.
4. **Shared behavior.** Recheck other consumers of a modified component, template, or setting. Check the applicable editor, saved data, public route, and alternate directory or role. Compare meaningful console or network failures with the baseline before attributing them to the change.
5. **Findings and recheck.** Record the observed problem, expected result, reproducible steps, user impact, and evidence. Attribute it to the regression or existing behavior only when the comparison supports that conclusion. Repeat the affected interaction after a fix and record any unverified cases.

For a requested full audit, use `ux-audit` if available and follow its reporting rules. Identify a scoped feature walkthrough as such, especially when wider stress, accessibility, or independent coverage is pending. Keep detailed evidence outside the PR gallery when it does not explain a main setting or result.
