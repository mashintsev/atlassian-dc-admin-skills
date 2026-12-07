---
name: script-runner-scriptroot-migration
description: Migrate Jira ScriptRunner inline Groovy to ScriptRoot files without changing behavior, with rollback, live read-back, hash verification, and an updated inventory. Use for Behaviours, workflow scripts, fragments, jobs, listeners, REST endpoints, and Script Fields. File upload is jira_push_scriptrunner_script or jira_sync_scriptrunner_scripts. Switching Inline to File is a Jira UI step; no CLI tool changes that binding.
compatibility: Requires the project instructions, jira-config, atlassian-dc-admin, and access to the target Jira Data Center instance.
---

# ScriptRunner Inline to ScriptRoot migration

Use this skill for a bounded migration from ScriptRunner Inline Groovy to a ScriptRoot file. The migration is a storage and binding change, not a refactor or bug fix. Uploading the file and switching the slot are different steps. No admin CLI tool switches an Inline binding to File.

## What the CLI can change

- `jira_push_scriptrunner_script` and `jira_sync_scriptrunner_scripts` upload Script Root file bytes. They do not change an Inline binding, `scriptPath`, or which script a feature runs.
- `jira_get_scriptrunner_script`, `jira_pull_scriptrunner_script`, and `jira_export_scriptrunner_scripts` read those file bytes. Compare them by SHA-256. Do not print script content.
- `jira_update_scriptrunner_item` changes only `disabled` (jobs, fragments, REST endpoints) and notes (jobs, listeners, fragments, REST endpoints). It does not change a script, a binding, or `scriptPath`.
- Script fields and resources are read-only. Mail Handler and Behaviours are unsupported: the CLI has no configuration API for them.
- Designer workflow REST returns counts for conditions, validators, and post-functions, not the rules. `jira_export_workflow_xml` and `jira_import_workflow_xml_draft` replace one workflow's whole draft after confirmation. That is not a single-slot Inline-to-File switch, and it does not cover Behaviours or Script Fields. The CLI cannot create ScriptRunner registrations.

## What must be done in the Jira UI

Switch the selected slot from Inline to File, set the file path, save, and reload the page for:

- Behaviour field scripts and Behaviour Initialisers;
- Script Fields;
- workflow conditions, validators, and post-functions;
- fragments, jobs, listeners, and REST endpoints.

A new REST endpoint registration is also a UI step: Custom endpoint, Script = File, path relative to the Script Root (see `atlassian-dc-admin/WORKFLOW_XML.md`). Read the actual Inline/File mode and `scriptPath` from that reloaded page or from a new `jira-config` snapshot. `jira_get_scriptrunner_item` does not return `scriptPath`.

## Invariants

- Treat live Jira production as the source of truth for the running binding and code location.
- Preserve the Inline source verbatim: comments, logging, unused expressions, names, types, whitespace, line endings, and control flow.
- Change only the binding from Inline to File and the file location required by ScriptRunner. The binding change is the Jira UI step above.
- Do not rename variables, modernize APIs, fix warnings, normalize line endings, or combine scripts during this migration.
- Keep refactoring, bug fixes, and universalisation as separate changes with separate tests and rollback.

## Inventory before editing

Create a dated prod snapshot and inspect the matching ScriptRunner report. Count script slots, not only feature configurations. Check each of these independently where present:

- Behaviour field scripts;
- Behaviour Initialisers;
- workflow conditions, validators, and post-functions;
- fragments, jobs, listeners, REST endpoints, and Script Fields.

For every candidate record the feature ID, slot, field or transition, mapping, method, enabled state, current scriptPath, Inline source, and intended file path from the Jira page or the ScriptRunner report in the snapshot. `jira_get_scriptrunner_item` and `jira_list_scriptrunner_items` do not return `scriptPath` and cannot count Inline slots. A scriptPath=null value is not automatically an Inline Groovy slot: inspect the feature schema because Database Picker and other non-Groovy configuration components may use the same shape.

## Risk and stopping rules

Stop and record a skip instead of overwriting state when:

- another administrator owns an unpublished workflow draft;
- the workflow is inactive and the available adapter cannot safely create a draft;
- the feature contains a secret or token;
- the file path is ambiguous or already used by different logic;
- the candidate includes business behavior that would need a refactor to share a file.

Do not include tokens, credentials, snapshots, reports, or rollback packages in Git.

## Rollback package

Before each change, save the original Inline source and enough configuration to restore the binding: feature ID, slot, mapping, method, enabled state, original scriptPath, and timestamp. The rollback procedure restores Inline in the Jira UI, pastes the exact source, removes the file binding, saves, reloads, and performs a live read-back. Push and sync never delete a Script Root file and never restore an Inline binding.

## Apply and verify

1. Create the ScriptRoot file from the saved Inline source without edits.
2. Compare the source and file using SHA-256. If line endings are intentionally preserved, hash the exact byte representation.
3. Upload the file with `jira_push_scriptrunner_script`, or with a push planned by `jira_sync_scriptrunner_scripts`. This writes file bytes only and leaves the live slot Inline until the UI step.
4. In the Jira UI, switch only the selected slot from Inline to File and set its file path, then save. Do not claim `jira_update_scriptrunner_item`, push, or sync did that switch.
5. Reload the configuration page, or unpack a new `jira-config` snapshot, and read back the actual scriptPath, method, mappings, and enabled state.
6. Read the server ScriptRoot file with `jira_get_scriptrunner_script` or `jira_pull_scriptrunner_script` and compare it with the source hash. A matching hash proves the file bytes, not that the slot is bound to the file.
7. Run the appropriate local verification and a bounded simulation. A simulation does not prove workflow transitions, notifications, permissions, events, or side effects.
8. After a batch, take a new prod snapshot and recount remaining Inline slots. Never use a pre-change snapshot as the final count.

## Git handoff

Compare the active prod file bindings with a clean checkout of the target repository. Report missing files, hash differences, orphaned files, secrets excluded from Git, and unrelated changes separately. Inspect the target diff before committing. Push only after the user explicitly confirms the code result and the exact commit scope.

## Report

Separate the result into:

1. local checks;
2. simulation or dry-run;
3. live Jira read-back and runtime test status;
4. Git comparison, commit, and push status.

Use Confirmed only when the stated live effects were actually reread. Use Partially confirmed when binding and file integrity are verified but runtime behavior was not executed. A pushed file with the slot still Inline is not Confirmed.
