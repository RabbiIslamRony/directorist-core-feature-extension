# Directorist Core PR and Screenshot Handoff

Use this when the task includes preparing, creating, or updating a feature PR.

## Check the branch and scope

1. Confirm the repository, intended base, branch, and current PR head against the request and repository workflow. Check local changes and isolate work where needed. For a follow-up to an open PR, update that PR and its branch unless the user requests a separate change.
2. Compare the final diff to the actual base. Identify unrelated changes and dependencies before pushing. Follow the repository's conventions for tracked build outputs and translations. Keep screenshots and temporary QA fixtures out of code commits.
3. Run the affected tests, builds, and browser checks against the intended revision. Record gaps, and rerun affected checks if the head or base moves. Scope the commit and PR actions to the user's authorization.

## Write the PR

Use the repository's PR template. Include the following details where relevant.

- The user-facing change, why it is needed, and whether it extends an existing field or adds a setting.
- The exact management path, default, and how to see the result. Give numbered reproduction or verification steps.
- The migration decision and expected behavior for existing installations. Include dependencies and release ordering when applicable.
- The tests run, what they covered, and material parts still pending or unverified. Link a relevant issue or companion PR when one exists.
- The latest screenshots that explain the main changed controls and results.

## Attach screenshots in order

1. Capture actual screens from the verified build. Use the same content, role, theme, and viewport for before and after when a comparison is useful. Keep reference images and mockups clearly labeled. Present only actual captures as implemented behavior.
2. Select the minimum screenshots needed to explain the change. Default order is **the new setting → the important choice → the result**. Include an extra desktop, mobile, or fallback result only if it illustrates a meaningful difference. Add a matched before capture for a visible bug or when requested.
3. Number captions in the same order as the verification steps. Identify what the reviewer should inspect. Add a clean red outline around the relevant control or result, without covering content or changing the implementation. Remove sensitive details from the capture before sharing.
4. Attach the selected set to the PR description or to the requested PR location. For updates, replace stale captures with the current set and keep the detailed walkthrough or logs as QA evidence. A follow-up correction to image order or count can update the evidence without a code commit.
5. Reopen the PR. Verify the intended head and base, that the description matches what ships, and that the selected images render in the specified order. Identify the affected behavior if a material check or an attachment is still pending.

Example captions for a layout feature are **1. Layout options in the builder**, **2. Three-column listing**, and **3. Mobile wrapping**. Keep the last capture when it demonstrates behavior the desktop view cannot show.
