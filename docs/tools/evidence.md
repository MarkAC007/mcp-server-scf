# Evidence tools

Track evidence artifacts that demonstrate control implementation, run AI-powered assessments of uploaded files, validate against catalog rules, and score portfolio-level coverage with windowed assessments.

Source: [`src/tools/evidence.ts`](../../src/tools/evidence.ts).

<!-- consolidated-surface -->

> **Tool surface (v4).** The operations below are exposed as the following tools; pass the operation as `method`. Groups not in the core set appear after `scf_load_tools`. Full mapping: [`migration-consolidation.md`](../migration-consolidation.md).
>
> - `scf_evidence_read` (core): `list` = `scf_list_evidence`, `get` = `scf_get_evidence`, `requiring_controls` = `scf_get_evidence_requiring_controls`, `gaps` = `scf_list_evidence_gaps`, `health` = `scf_get_evidence_health`, `upcoming` = `scf_get_upcoming_evidence`, `frequency_health` = `scf_get_frequency_health`, `maturity_summary` = `scf_get_evidence_maturity`, `item_maturity` = `scf_get_evidence_item_maturity`, `upgrade_recommendations` = `scf_get_evidence_upgrade_recommendations`, `suggestions` = `scf_get_evidence_suggestions`, `task_steps` = `scf_list_evidence_task_steps`, `documents` = `scf_list_evidence_documents`
> - `scf_evidence_write` (core): `create` = `scf_create_evidence`, `update` = `scf_update_evidence`, `batch_update` = `scf_batch_update_evidence`, `set_documents` = `scf_set_evidence_documents`
> - `scf_evidence_file_read` (core): `list` = `scf_list_evidence_files`, `get` = `scf_get_evidence_file`, `validation` = `scf_get_evidence_validation`, `validation_summary` = `scf_get_evidence_validation_summary`
> - `scf_evidence_file_write` (core): `review` = `scf_review_evidence_file`, `revalidate` = `scf_revalidate_evidence_file`, `delete` = `scf_delete_evidence_file`
> - `scf_list_evidence_tasks` — unchanged (core)
> - `scf_evidence_task_write` (core): `create` = `scf_create_evidence_task`, `update` = `scf_update_evidence_task`, `complete` = `scf_complete_evidence_task`, `add_step` = `scf_add_evidence_task_step`, `tick_step` = `scf_tick_evidence_task_step`
> - `scf_assessment_read` (core): `file_assessment` = `scf_get_evidence_assessment`, `file_summary` = `scf_get_evidence_assessment_summary`, `review_queue` = `scf_get_assessment_review_queue`, `list_windows` = `scf_list_window_assessments`, `window` = `scf_get_window_assessment`, `window_versions` = `scf_get_window_assessment_versions`, `window_summary` = `scf_get_window_assessment_summary`, `control_composite` = `scf_get_control_assessment_composite`, `list_control_composites` = `scf_list_control_assessment_composites`
> - `scf_assessment_write` (core): `assess_file` = `scf_trigger_evidence_assessment`, `assess_files_bulk` = `scf_bulk_assess_evidence`, `review_file_verdict` = `scf_review_evidence_assessment`, `assess_window` = `scf_trigger_window_assessment`, `assess_windows_bulk` = `scf_bulk_assess_windows`, `refresh_stale_windows` = `scf_refresh_stale_window_assessments`, `review_window` = `scf_review_window_assessment`, `review_window_verdict` = `scf_review_window_assessment_verdict`

The 47 tools in this domain split into nine concerns:

1. **CRUD & scope** — `scf_list_evidence`, `scf_get_evidence`, `scf_get_evidence_requiring_controls`, `scf_create_evidence`, `scf_update_evidence`, `scf_batch_update_evidence`, `scf_get_evidence_maturity`
2. **Tasks** — `scf_list_evidence_tasks`, `scf_create_evidence_task`, `scf_update_evidence_task`, `scf_complete_evidence_task`, `scf_list_evidence_task_steps`, `scf_add_evidence_task_step`, `scf_tick_evidence_task_step`
3. **Files** — `scf_list_evidence_files`, `scf_get_evidence_file`, `scf_review_evidence_file`, `scf_delete_evidence_file`
4. **Validation** — `scf_get_evidence_validation`, `scf_revalidate_evidence_file`, `scf_get_evidence_validation_summary`
5. **Per-file AI assessment** — `scf_trigger_evidence_assessment`, `scf_get_evidence_assessment`, `scf_bulk_assess_evidence`, `scf_get_evidence_assessment_summary`, `scf_get_assessment_review_queue` (both tiers), `scf_review_evidence_assessment`
6. **Windowed AI assessment** — `scf_trigger_window_assessment`, `scf_list_window_assessments`, `scf_get_window_assessment`, `scf_bulk_assess_windows`, `scf_get_window_assessment_summary`, `scf_refresh_stale_window_assessments`, `scf_review_window_assessment`, `scf_review_window_assessment_verdict`, `scf_get_window_assessment_versions` (and `scf_get_assessment_review_queue` with `tier=window`)
7. **Cadence health & maturity guidance** — `scf_get_upcoming_evidence`, `scf_get_frequency_health`, `scf_get_evidence_item_maturity`, `scf_get_evidence_upgrade_recommendations`, `scf_get_evidence_suggestions`, `scf_list_evidence_gaps`, `scf_get_evidence_health`
8. **Control assessment composites** — `scf_get_control_assessment_composite`, `scf_list_control_assessment_composites`
9. **Linked documents** — `scf_list_evidence_documents`, `scf_set_evidence_documents`

---

## `scf_get_evidence_item_maturity`

Get one evidence item's collection maturity: current level (1=Ad Hoc to 5=Optimized), contributing factors, upgrade potential, and tracking state.

| Parameter     | Type   | Required | Description                                                   |
| ------------- | ------ | -------- | ------------------------------------------------------------- |
| `org_id`      | string | Yes      | Organization ID (UUID) — get from `scf_list_organizations`    |
| `evidence_id` | string | Yes      | Evidence ID (e.g., `E-RSK-02`) — get from `scf_list_evidence` |

---

## `scf_get_evidence_upgrade_recommendations`

Get upgrade-path recommendations for maturing one evidence item's collection: target level, effort, impact, and step-by-step actions — the same guidance shown in the platform UI.

| Parameter     | Type   | Required | Description                                                   |
| ------------- | ------ | -------- | ------------------------------------------------------------- |
| `org_id`      | string | Yes      | Organization ID (UUID) — get from `scf_list_organizations`    |
| `evidence_id` | string | Yes      | Evidence ID (e.g., `E-RSK-02`) — get from `scf_list_evidence` |

---

## `scf_get_evidence_suggestions`

Get system-aware collection suggestions for one evidence item: which tracked system currently collects it, which in-scope systems are capable of collecting it, and tailored collection guidance.

| Parameter     | Type   | Required | Description                                                   |
| ------------- | ------ | -------- | ------------------------------------------------------------- |
| `org_id`      | string | Yes      | Organization ID (UUID) — get from `scf_list_organizations`    |
| `evidence_id` | string | Yes      | Evidence ID (e.g., `E-RSK-02`) — get from `scf_list_evidence` |

---

## `scf_list_evidence_documents`

List the generated documents linked to one evidence item, with type, lifecycle status and how each was linked (manual, suggested, migrated). Untracked: tracking_id null, no documents.

| Parameter     | Type   | Required | Description                                                    |
| ------------- | ------ | -------- | -------------------------------------------------------------- |
| `org_id`      | string | Yes      | Organization UUID — obtain from scf_list_organizations         |
| `evidence_id` | string | Yes      | Evidence ID (e.g., 'E-IAC-01') — obtain from scf_list_evidence |

---

## `scf_set_evidence_documents`

Replace the documents linked to one tracked evidence item (editor+). `document_ids` is the whole linked set: ids left out are unlinked, so read `scf_list_evidence_documents` first and send the current ids plus the new ones. Any document type or lifecycle status. 409 if the item is untracked; 404 if a document is not this organization's.

| Parameter      | Type     | Required | Description                                                                                                                                    |
| -------------- | -------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `org_id`       | string   | Yes      | Organization UUID — obtain from scf_list_organizations                                                                                         |
| `evidence_id`  | string   | Yes      | Evidence ID (e.g., 'E-IAC-01') — obtain from scf_list_evidence; must be tracked                                                                |
| `document_ids` | string[] | Yes      | Every document to be linked after this call (at most 200) — obtain ids from scf_list_documents. An unlinked document can be linked again later |

---

## `scf_list_evidence_gaps`

List the organization's evidence coverage gaps: evidence required by in-scope controls that is not yet tracked, with overall coverage percentage.

| Parameter | Type   | Required | Description                                                |
| --------- | ------ | -------- | ---------------------------------------------------------- |
| `org_id`  | string | Yes      | Organization ID (UUID) — get from `scf_list_organizations` |

---

## `scf_get_evidence_health`

Get evidence collection health for the organization: per-item freshness status (green/amber/red) against collection frequency, with a roll-up summary.

| Parameter | Type   | Required | Description                                                |
| --------- | ------ | -------- | ---------------------------------------------------------- |
| `org_id`  | string | Yes      | Organization ID (UUID) — get from `scf_list_organizations` |

---

## `scf_list_evidence`

List the organization's evidence tracking records: tracking status, maturity level, owner, system, file count and `required_by_scope` (whether any in-scope control requires the item). The list names no controls — for the in-scope controls that require one item, call `scf_get_evidence_requiring_controls`. Optionally filter by system or team.

| Parameter                | Type    | Required | Description                                                                                                                                                                                                                                |
| ------------------------ | ------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `org_id`                 | string  | Yes      | Organization ID (UUID) — get from `scf_list_organizations`                                                                                                                                                                                 |
| `system_id`              | string  | No       | Filter by system ID                                                                                                                                                                                                                        |
| `team_id`                | string  | No       | Filter to evidence this team is assigned to, accountable or consulted — get from `scf_list_teams`                                                                                                                                          |
| `my_teams`               | boolean | No       | Evidence assigned to any team the caller belongs to (default `false`); intersects with `team_id`. 'The caller' is the API key's identity — on a self-hosted instance a service account on no team, so this returns nothing; use `team_id`. |
| `function_id`            | string  | No       | Evidence assigned to any team aligned to this function — get from `scf_list_functions`                                                                                                                                                     |
| `accountable_owner_type` | string  | No       | Accountable team's primary owner: `internal` or `external_contractor`                                                                                                                                                                      |

---

## `scf_create_evidence`

Create an evidence tracking record from a catalog evidence ID (write — editor+ role). Starts tracking an evidence item for the organization.

| Parameter              | Type    | Required | Description                                                                   |
| ---------------------- | ------- | -------- | ----------------------------------------------------------------------------- |
| `org_id`               | string  | Yes      | Organization ID (UUID)                                                        |
| `evidence_id`          | string  | Yes      | Catalog evidence ID (e.g., `E-IAM-01`) — get from `scf_list_evidence_catalog` |
| `is_tracked`           | boolean | No       | Whether this evidence item is actively tracked (default `false`)              |
| `system_id`            | string  | No       | System ID (UUID) to link this evidence to — get from `scf_list_systems`       |
| `method_of_collection` | string  | No       | How evidence is collected (`automated`, `manual`, `hybrid`)                   |
| `collecting_system`    | string  | No       | System or tool used to collect the evidence                                   |
| `owner`                | string  | No       | Person responsible for this evidence item                                     |
| `frequency`            | string  | No       | `daily`, `weekly`, `monthly`, `quarterly`, `annually`                         |
| `maturity_level`       | string  | No       | Evidence maturity level `L0`–`L5` (e.g., `L3`)                                |
| `comments`             | string  | No       | Additional notes or context                                                   |

---

## `scf_update_evidence`

Upsert an evidence item's tracking fields (write — editor+ role). Creates the tracking row if missing. All body fields are optional; only provided fields are applied.

| Parameter              | Type    | Required | Description                                                               |
| ---------------------- | ------- | -------- | ------------------------------------------------------------------------- |
| `org_id`               | string  | Yes      | Organization ID (UUID)                                                    |
| `evidence_id`          | string  | Yes      | Catalog evidence ID (e.g., `E-IAM-01`)                                    |
| `is_tracked`           | boolean | No       | Whether this evidence item is actively tracked                            |
| `system_id`            | string  | No       | System ID (UUID) to link this evidence to                                 |
| `method_of_collection` | string  | No       | `automated`, `manual`, `hybrid`                                           |
| `collecting_system`    | string  | No       | System or tool used to collect the evidence                               |
| `owner`                | string  | No       | Person responsible for this evidence item                                 |
| `frequency`            | string  | No       | `daily`, `weekly`, `monthly`, `quarterly`, `annually`                     |
| `maturity_level`       | string  | No       | Evidence maturity level `L0`–`L5`; omitting never clears the stored value |
| `comments`             | string  | No       | Additional notes or context                                               |

---

## `scf_get_evidence_maturity`

Get the organization's evidence maturity summary: average maturity score, automation percentage, distribution by maturity level, and improvement opportunities.

| Parameter | Type   | Required | Description            |
| --------- | ------ | -------- | ---------------------- |
| `org_id`  | string | Yes      | Organization ID (UUID) |

---

## `scf_list_evidence_tasks`

List evidence collection tasks — the work queue showing what needs to be collected, by whom, and by when. Optionally filter by assignee or status. Name a task to people by its `display_id` (`TSK-0142`).

| Parameter              | Type    | Required | Description                                                                 |
| ---------------------- | ------- | -------- | --------------------------------------------------------------------------- |
| `org_id`               | string  | No       | Organization ID (UUID)                                                      |
| `assignee`             | string  | No       | Only tasks naming this person as assignee (user UUID)                       |
| `status`               | string  | No       | Filter by task status: `not_started`, `in_progress`, `completed`, `wont_do` |
| `overdue_only`         | boolean | No       | Only tasks past their due date                                              |
| `assigned_to_me`       | boolean | No       | Only tasks assigned to the caller                                           |
| `evidence_tracking_id` | string  | No       | Only tasks for one evidence tracking record                                 |

---

## `scf_list_evidence_files`

List all files uploaded or ingested for an evidence item. Returns filename, content type, upload timestamp, validation status, and a pre-signed download URL (15-min expiry).

| Parameter     | Type   | Required | Description                       |
| ------------- | ------ | -------- | --------------------------------- |
| `org_id`      | string | Yes      | Organization ID (UUID)            |
| `evidence_id` | string | Yes      | Evidence ID (e.g., `ERL-IAM-001`) |

---

## `scf_get_evidence_file`

Get metadata and a pre-signed download URL (15-min expiry) for a single evidence file. Use to inspect or retrieve a specific uploaded artifact.

| Parameter     | Type   | Required | Description                                                  |
| ------------- | ------ | -------- | ------------------------------------------------------------ |
| `org_id`      | string | Yes      | Organization ID (UUID)                                       |
| `evidence_id` | string | Yes      | Evidence ID                                                  |
| `file_id`     | string | Yes      | Evidence file ID (UUID) — get from `scf_list_evidence_files` |

---

## `scf_get_evidence_validation`

Get the validation result for a single evidence file: status (valid/warning/partial/invalid), completeness score, individual rule findings, source, and timestamp.

| Parameter     | Type   | Required | Description             |
| ------------- | ------ | -------- | ----------------------- |
| `org_id`      | string | Yes      | Organization ID (UUID)  |
| `evidence_id` | string | Yes      | Evidence ID             |
| `file_id`     | string | Yes      | Evidence file ID (UUID) |

---

## `scf_revalidate_evidence_file`

Re-run the validation engine against an evidence file (write — editor+ role). Checks catalog existence, content type, field coverage, freshness, storage. Returns the updated result.

| Parameter     | Type   | Required | Description             |
| ------------- | ------ | -------- | ----------------------- |
| `org_id`      | string | Yes      | Organization ID (UUID)  |
| `evidence_id` | string | Yes      | Evidence ID             |
| `file_id`     | string | Yes      | Evidence file ID (UUID) |

---

## `scf_get_evidence_validation_summary`

Get aggregate evidence validation metrics for the organization dashboard: total files validated, counts by status (valid/warning/partial/invalid), and overall pass rate.

| Parameter | Type   | Required | Description            |
| --------- | ------ | -------- | ---------------------- |
| `org_id`  | string | Yes      | Organization ID (UUID) |

---

## `scf_trigger_evidence_assessment`

Queue an AI assessment of a single evidence file (write — editor+ role, async). Returns a pending record; poll scf_get_evidence_assessment until status is sufficient/partial/insufficient.

| Parameter           | Type   | Required | Description                           |
| ------------------- | ------ | -------- | ------------------------------------- |
| `org_id`            | string | Yes      | Organization ID (UUID)                |
| `evidence_id`       | string | Yes      | Evidence ID                           |
| `file_id`           | string | Yes      | Evidence file ID (UUID)               |
| `assessment_source` | string | No       | `on_demand` (default), `auto`, `bulk` |

---

## `scf_get_evidence_assessment`

Get the AI assessment for an evidence file: status, relevance score (0–100), structured findings, summary, and audit metadata (model, tokens, cost). Poll after scf_trigger_evidence_assessment.

| Parameter     | Type   | Required | Description             |
| ------------- | ------ | -------- | ----------------------- |
| `org_id`      | string | Yes      | Organization ID (UUID)  |
| `evidence_id` | string | Yes      | Evidence ID             |
| `file_id`     | string | Yes      | Evidence file ID (UUID) |

---

## `scf_bulk_assess_evidence`

Queue AI assessments for multiple evidence files (write — editor+ role, async, max 50). Provide evidence_id, file_ids, and/or assess_unassessed. Returns count queued.

| Parameter           | Type    | Required | Description                                     |
| ------------------- | ------- | -------- | ----------------------------------------------- |
| `org_id`            | string  | Yes      | Organization ID (UUID)                          |
| `evidence_id`       | string  | No       | Assess all files for this evidence item         |
| `file_ids`          | array   | No       | Specific evidence file IDs (UUIDs) to assess    |
| `assess_unassessed` | boolean | No       | Assess all files without an existing assessment |

---

## `scf_get_evidence_assessment_summary`

Get aggregate AI assessment metrics for the organization dashboard: total assessed, counts by status, unassessed count, average relevance score, and total cost in cents.

| Parameter | Type   | Required | Description            |
| --------- | ------ | -------- | ---------------------- |
| `org_id`  | string | Yes      | Organization ID (UUID) |

---

## `scf_trigger_window_assessment`

Queue a windowed AI assessment that scores every file in the evidence item's frequency window as one portfolio (write — editor+ role, async). Returns 422 if tracking or frequency is missing.

| Parameter           | Type   | Required | Description                                           |
| ------------------- | ------ | -------- | ----------------------------------------------------- |
| `org_id`            | string | Yes      | Organization ID (UUID)                                |
| `evidence_id`       | string | Yes      | Evidence ID — must have tracking with a frequency set |
| `assessment_source` | string | No       | `on_demand` (default), `auto`, `bulk`                 |

---

## `scf_list_window_assessments`

List recent windowed AI assessments for an evidence item (newest first). Each entry includes window bounds, frequency, file IDs, coverage, status, relevance score, findings, and cost.

| Parameter     | Type   | Required | Description                   |
| ------------- | ------ | -------- | ----------------------------- |
| `org_id`      | string | Yes      | Organization ID (UUID)        |
| `evidence_id` | string | Yes      | Evidence ID                   |
| `limit`       | number | No       | 1–100, default 10             |
| `offset`      | number | No       | Pagination offset (default 0) |

---

## `scf_get_window_assessment`

Get one windowed AI assessment by ID. Returns full detail: window bounds, frequency, file IDs, coverage, expected artifact types, status, relevance score, findings, summary, hashes, tokens, cost.

| Parameter       | Type   | Required | Description                                                            |
| --------------- | ------ | -------- | ---------------------------------------------------------------------- |
| `org_id`        | string | Yes      | Organization ID (UUID)                                                 |
| `assessment_id` | string | Yes      | Windowed assessment ID (UUID) — get from `scf_list_window_assessments` |

---

## `scf_bulk_assess_windows`

Queue windowed AI assessments for up to 25 evidence IDs (write — editor+ role, async). Items without tracking or a frequency set are reported under `skipped_detail` in the response.

| Parameter      | Type   | Required | Description                                         |
| -------------- | ------ | -------- | --------------------------------------------------- |
| `org_id`       | string | Yes      | Organization ID (UUID)                              |
| `evidence_ids` | array  | Yes      | 1–25 evidence IDs (e.g., `['E-IAM-01','E-BCM-11']`) |

---

## `scf_get_window_assessment_summary`

Get aggregate windowed-assessment metrics for the organization dashboard: total windows assessed, counts by status (including `insufficient_sample`), average relevance score, and total cost in cents.

| Parameter | Type   | Required | Description            |
| --------- | ------ | -------- | ---------------------- |
| `org_id`  | string | Yes      | Organization ID (UUID) |

---

## `scf_get_evidence_requiring_controls`

Which of the organization's **in-scope** controls require one evidence item (read — viewer role). Works for untracked evidence: the requirement is a property of scope, not of the tracking row.

The SCF catalogue maps an evidence item to controls globally (`control_mappings`); that list says nothing about the organization. The web app's evidence page used to show it as "the controls this artifact is mapped to" next to a "required by" count computed from scope, and the two disagreed whenever only some mapped controls were in scope (`E-AST-09`: four mapped, one required). This tool makes the in-scope view primary and the catalogue mapping labelled context.

| Parameter     | Type   | Required | Description                                                                                          |
| ------------- | ------ | -------- | ---------------------------------------------------------------------------------------------------- |
| `org_id`      | string | Yes      | Organization ID (UUID) — get from `scf_list_organizations`                                           |
| `evidence_id` | string | Yes      | Catalog evidence ID (e.g., `E-AST-09`) — get from `scf_list_evidence` or `scf_list_evidence_catalog` |

Response:

| Field                           | Meaning                                                                                                                                                                            |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `required_by_in_scope_controls` | **Primary.** Each in-scope control that requires the item: `scf_id`, `control_name`, `implementation_status`, `maturity_level`, `scope_override`. `scf_id` order.                  |
| `required_by_scope`             | `true` when that list is non-empty.                                                                                                                                                |
| `catalog_control_mappings`      | **Context.** The SCF catalogue's global mapping for the item — not the organization's scope.                                                                                       |
| `catalog_mappings_not_in_scope` | The catalogue entries no in-scope control turns into a requirement.                                                                                                                |
| `scope_rule`                    | How membership is decided (below), stated on the wire so a reader does not have to infer it.                                                                                       |
| `source`                        | `platform` when the platform served the join (`GET …/evidence/{evidence_id}/requiring-controls`); `mcp-composition` when this server composed it on a platform without that route. |

The rule is the platform's own (`services.scoping_service.in_scope_evidence_requests`, which the evidence-gaps view and the task generator also use): a control requires the evidence when its scoped-control row is `selected`, whatever its implementation status — so a `not_applicable` or `deferred` control is listed **with that status** rather than silently dropped. On a platform that predates the route, the server reads `scf_get_catalog_evidence` and the in-scope `scoped-controls-paginated` listing for each mapped domain and applies the same rule.

Note: the platform's AI assessments (`scf_trigger_evidence_assessment`, `scf_trigger_window_assessment`) are still built from the catalogue's mapped controls, so their findings can name controls the organization has not scoped. Read verdicts next to this tool's output.

---

## `scf_get_evidence`

Get one evidence tracking record (read — viewer role): tracked flag, collection method, owner, assignee, frequency, system, maturity level and its catalog deprecation badge — plus the scope view from `scf_get_evidence_requiring_controls` merged in: `required_by_in_scope_controls` (primary), `catalog_control_mappings` and `catalog_mappings_not_in_scope` (labelled context), `scope_rule` and `in_scope_controls_source`. If that lookup fails the tracking record is still returned, with `in_scope_controls_error`. 404 when the item is not tracked; the requiring-controls tool works for untracked items too.

| Parameter     | Type   | Required | Description                                                                   |
| ------------- | ------ | -------- | ----------------------------------------------------------------------------- |
| `org_id`      | string | Yes      | Organization ID (UUID) — get from `scf_list_organizations`                    |
| `evidence_id` | string | Yes      | Catalog evidence ID (e.g., `E-IAM-01`) — get from `scf_list_evidence_catalog` |

---

## `scf_batch_update_evidence`

Create or update up to 500 evidence tracking records in one transaction (write — editor role). Each upserts by `evidence_id`; only fields given change. Use instead of 500 `scf_update_evidence` calls.

| Parameter                           | Type    | Required | Description                                           |
| ----------------------------------- | ------- | -------- | ----------------------------------------------------- |
| `org_id`                            | string  | Yes      | Organization ID (UUID)                                |
| `operations`                        | array   | Yes      | Upsert operations, 1–500, each keyed by `evidence_id` |
| `operations[].evidence_id`          | string  | Yes      | Catalog evidence ID (e.g., `E-IAM-01`)                |
| `operations[].is_tracked`           | boolean | No       | Toggle active tracking for this item                  |
| `operations[].method_of_collection` | string  | No       | `automated`, `manual`, or `hybrid`                    |
| `operations[].collecting_system`    | string  | No       | Tool or system that collects the evidence             |
| `operations[].assigned_user_id`     | string  | No       | Collector — becomes assignee on generated tasks       |
| `operations[].owner_user_id`        | string  | No       | Accountable owner — task assignee when assignee unset |
| `operations[].frequency`            | string  | No       | Collection frequency (e.g., `monthly`, `quarterly`)   |
| `operations[].comments`             | string  | No       | Free-text notes                                       |
| `operations[].maturity_level`       | string  | No       | `L0`–`L5`                                             |
| `operations[].system_id`            | string  | No       | Collecting system UUID — get from `scf_list_systems`  |

---

## `scf_create_evidence_task`

Create a manual evidence collection task against a tracking record (write — editor role). Due date and `evidence_tracking_id` are required; status defaults to `not_started`, priority to `medium`.

| Parameter              | Type   | Required | Description                                                                                                       |
| ---------------------- | ------ | -------- | ----------------------------------------------------------------------------------------------------------------- |
| `evidence_tracking_id` | string | Yes      | Tracking record UUID (the `id` from `scf_list_evidence`, not the `E-xxx` catalog ID)                              |
| `due_date`             | string | Yes      | Due date, `YYYY-MM-DD`                                                                                            |
| `title`                | string | No       | Task title                                                                                                        |
| `description`          | string | No       | What has to be collected and how                                                                                  |
| `task_type`            | string | No       | `feasibility`, `setup`, `collection`, `review`, `documentation`, `issue` (default `collection`)                   |
| `priority`             | string | No       | `low`, `medium`, `high`, `critical` (default `medium`)                                                            |
| `status`               | string | No       | `not_started`, `in_progress`, `completed`, `wont_do` (default `not_started`)                                      |
| `assigned_user_id`     | string | No       | Person doing the task, an org editor or admin (`scf_list_members`); omit or `null` leaves it with the owning team |
| `owning_team_id`       | string | No       | Owning team UUID — get from `scf_list_teams`                                                                      |

---

## `scf_update_evidence_task`

Update an evidence collection task (write — editor role). Only passed fields change: due date, status, type, priority, title, description, notes, assignee, owning team.

| Parameter          | Type   | Required | Description                                                                                                 |
| ------------------ | ------ | -------- | ----------------------------------------------------------------------------------------------------------- |
| `task_id`          | string | Yes      | Evidence task UUID (the task's `id`, not its `TSK-` short id) — get from `scf_list_evidence_tasks`          |
| `due_date`         | string | No       | Due date, `YYYY-MM-DD`                                                                                      |
| `title`            | string | No       | Task title                                                                                                  |
| `description`      | string | No       | What has to be collected and how                                                                            |
| `task_type`        | string | No       | `feasibility`, `setup`, `collection`, `review`, `documentation`, `issue`                                    |
| `priority`         | string | No       | `low`, `medium`, `high`, `critical`                                                                         |
| `status`           | string | No       | `not_started`, `in_progress`, `completed`, `wont_do` (closes the task without completing it)                |
| `assigned_user_id` | string | No       | Person doing the task, an org editor or admin (`scf_list_members`); `null` hands it back to the owning team |
| `owning_team_id`   | string | No       | Owning team UUID — get from `scf_list_teams`                                                                |
| `completion_notes` | string | No       | Notes recorded on completion                                                                                |

---

## `scf_complete_evidence_task`

Mark an evidence collection task completed (write — editor role). Sets status to `completed` and stamps the completion date; optional completion notes are stored with it.

| Parameter          | Type   | Required | Description                                                                                        |
| ------------------ | ------ | -------- | -------------------------------------------------------------------------------------------------- |
| `task_id`          | string | Yes      | Evidence task UUID (the task's `id`, not its `TSK-` short id) — get from `scf_list_evidence_tasks` |
| `completion_notes` | string | No       | Notes recorded on completion                                                                       |

---

## `scf_list_evidence_task_steps`

List a task's checklist steps in order: each step's id, text, whether it is ticked, and who ticked it and when. A task's `checklist_total` and `checklist_done` give the counts.

| Parameter | Type   | Required | Description                                                                                        |
| --------- | ------ | -------- | -------------------------------------------------------------------------------------------------- |
| `task_id` | string | Yes      | Evidence task UUID (the task's `id`, not its `TSK-` short id) — get from `scf_list_evidence_tasks` |

---

## `scf_add_evidence_task_step`

Add a checklist step to the end of a task's checklist (write — editor role). A task holds at most 50 steps; the platform refuses the 51st with 422.

| Parameter | Type   | Required | Description                                                                                        |
| --------- | ------ | -------- | -------------------------------------------------------------------------------------------------- |
| `task_id` | string | Yes      | Evidence task UUID (the task's `id`, not its `TSK-` short id) — get from `scf_list_evidence_tasks` |
| `text`    | string | Yes      | What the step is, 1 to 255 characters                                                              |

---

## `scf_tick_evidence_task_step`

Tick or untick one checklist step of a task (write — editor role). Ticking records who and when; unticking clears both. Completing a task is never blocked by unticked steps.

Rewording and removing a step are done in the platform's task page; there is no tool for either.

| Parameter | Type    | Required | Description                                                                                        |
| --------- | ------- | -------- | -------------------------------------------------------------------------------------------------- |
| `task_id` | string  | Yes      | Evidence task UUID (the task's `id`, not its `TSK-` short id) — get from `scf_list_evidence_tasks` |
| `step_id` | string  | Yes      | Step UUID — get from `scf_list_evidence_task_steps`                                                |
| `done`    | boolean | Yes      | `true` ticks the step, `false` unticks it                                                          |

---

## `scf_review_evidence_file`

Approve, reject or request revision on one uploaded file (write — editor). Rejecting raises a deficiency on each in-scope control it supports. 410 where per-window review is on.

| Parameter       | Type   | Required | Description                                                |
| --------------- | ------ | -------- | ---------------------------------------------------------- |
| `org_id`        | string | Yes      | Organization UUID — obtain from scf_list_organizations     |
| `evidence_id`   | string | Yes      | Catalog evidence ID the file belongs to (e.g., `E-IAM-01`) |
| `file_id`       | string | Yes      | Evidence file UUID — obtain from scf_list_evidence_files   |
| `review_status` | string | Yes      | Review decision                                            |
| `review_notes`  | string | No       | Reviewer notes                                             |

---

## `scf_delete_evidence_file`

Soft-delete an evidence file (destructive write — editor role). The record is marked deleted and drops out of listings; the stored object is retained for audit and retention.

| Parameter     | Type   | Required | Description                                                |
| ------------- | ------ | -------- | ---------------------------------------------------------- |
| `org_id`      | string | Yes      | Organization ID (UUID)                                     |
| `evidence_id` | string | Yes      | Catalog evidence ID the file belongs to (e.g., `E-IAM-01`) |
| `file_id`     | string | Yes      | Evidence file UUID — get from `scf_list_evidence_files`    |

---

## `scf_get_upcoming_evidence`

List evidence whose next collection falls due within N days (read — viewer role), computed from each item's frequency and last upload. The daily "what is due" view.

| Parameter | Type   | Required | Description                                  |
| --------- | ------ | -------- | -------------------------------------------- |
| `org_id`  | string | Yes      | Organization ID (UUID)                       |
| `days`    | number | No       | Look-ahead window in days (1–90, default 14) |

---

## `scf_get_frequency_health`

Report evidence whose declared frequency disagrees with the observed upload cadence over the last 90 days (read — viewer role). Only misaligned items are returned.

| Parameter | Type   | Required | Description            |
| --------- | ------ | -------- | ---------------------- |
| `org_id`  | string | Yes      | Organization ID (UUID) |

---

## `scf_get_assessment_review_queue`

List AI verdicts waiting for a human decision, worst first (read — viewer role): most gaps, then most unassessable objectives, then least relevant, then oldest. `tier=file` (default, the platform's own default) lists per-file verdicts; `tier=window` is the web app's **Awaiting confirmation** queue. Every entry says which it is in `kind`: window entries carry `window_assessment_id` (act with `scf_review_window_assessment_verdict`), file entries carry `file_id` (act with `scf_review_evidence_assessment`). Platforms older than v1.192.1 ignore `tier`; asking them for `window` returns an error rather than per-file entries mislabelled as window verdicts.

| Parameter | Type   | Required | Description                                        |
| --------- | ------ | -------- | -------------------------------------------------- |
| `org_id`  | string | Yes      | Organization ID (UUID)                             |
| `tier`    | string | No       | `file` (default) or `window`                       |
| `status`  | string | No       | `awaiting`, `reviewed`, `all` (default `awaiting`) |
| `limit`   | number | No       | Page size (1–200, default 50)                      |
| `offset`  | number | No       | Pagination offset (default 0)                      |

---

## `scf_review_evidence_assessment`

Record a human decision on a file's current AI assessment (write — editor role). `confirmed` keeps the verdict; `overridden` needs a reason and at least one objective re-designation.

| Parameter                          | Type   | Required | Description                                                                           |
| ---------------------------------- | ------ | -------- | ------------------------------------------------------------------------------------- |
| `org_id`                           | string | Yes      | Organization ID (UUID)                                                                |
| `evidence_id`                      | string | Yes      | Catalog evidence ID the file belongs to (e.g., `E-IAM-01`)                            |
| `file_id`                          | string | Yes      | Evidence file UUID — get from `scf_list_evidence_files`                               |
| `decision`                         | string | Yes      | `confirmed` (AI verdict stands) or `overridden`                                       |
| `reason`                           | string | No       | Why the verdict is overridden — required when `overridden`                            |
| `ao_overrides`                     | array  | No       | Objectives to re-designate — required (≥1) when overriding, forbidden when confirming |
| `ao_overrides[].ao_id`             | string | Yes      | Assessment objective ID                                                               |
| `ao_overrides[].human_designation` | string | Yes      | `appears_satisfied`, `gap_identified`, `not_applicable`, `cannot_assess`              |
| `ao_overrides[].note`              | string | No       | Why, for this objective specifically                                                  |

---

## `scf_refresh_stale_window_assessments`

Queue a fresh windowed AI assessment for every evidence item whose newest file postdates its last assessment (write — editor role). Capped per run; returns how many were queued.

| Parameter | Type   | Required | Description            |
| --------- | ------ | -------- | ---------------------- |
| `org_id`  | string | Yes      | Organization ID (UUID) |

---

## `scf_review_window_assessment`

Set a windowed assessment's acceptance review (write — editor): approved, rejected (raises a deficiency per in-scope control), needs_revision, or not_reviewed to revoke.

| Parameter       | Type   | Required | Description                                                      |
| --------------- | ------ | -------- | ---------------------------------------------------------------- |
| `org_id`        | string | Yes      | Organization UUID — obtain from scf_list_organizations           |
| `ewa_id`        | string | Yes      | Window assessment UUID — obtain from scf_list_window_assessments |
| `review_status` | string | Yes      | Review state to set; not_reviewed revokes                        |
| `review_notes`  | string | No       | Reviewer notes                                                   |

This records what the organisation decided to do with the evidence; to confirm or override the AI's verdict itself use `scf_review_window_assessment_verdict`.

---

## `scf_review_window_assessment_verdict`

Confirm or override a window's current AI verdict (write — editor role). `confirmed` keeps the verdict as the AI produced it; `overridden` needs a reason and at least one objective re-designation, after which the window's status and gap counts are re-derived. One decision per version — re-assessing the window produces a new version that starts unreviewed. Independent of the acceptance review (`scf_review_window_assessment`). The platform returns 403 when the reviewer is the sole uploader of the window's files (segregation of duties), 409 when the verdict is not reviewable or already decided, and 422 when an override names an objective the verdict does not have, lists one twice, or the version has no per-objective answers at all (windows backfilled as version 1) — in that last case confirm the verdict as it stands rather than re-assessing.

| Parameter                          | Type   | Required | Description                                                                                             |
| ---------------------------------- | ------ | -------- | ------------------------------------------------------------------------------------------------------- |
| `org_id`                           | string | Yes      | Organization ID (UUID)                                                                                  |
| `assessment_id`                    | string | Yes      | Window assessment UUID — `window_assessment_id` from the review queue, or `scf_list_window_assessments` |
| `decision`                         | string | Yes      | `confirmed` (AI verdict stands) or `overridden`                                                         |
| `reason`                           | string | No       | Why the verdict is overridden — required when `overridden`                                              |
| `ao_overrides`                     | array  | No       | Objectives to re-designate — required (≥1) when overriding, forbidden when confirming                   |
| `ao_overrides[].ao_id`             | string | Yes      | Assessment objective ID                                                                                 |
| `ao_overrides[].human_designation` | string | Yes      | `appears_satisfied`, `gap_identified`, `not_applicable`, `cannot_assess`                                |
| `ao_overrides[].note`              | string | No       | Why, for this objective specifically                                                                    |

---

## `scf_get_window_assessment_versions`

List every AI verdict a window assessment has received, newest first (read — viewer role). Each version is frozen as it was when the verdict was reached — model, prompt version, per-objective designations — plus any human confirm/override recorded against it.

| Parameter       | Type   | Required | Description                                                     |
| --------------- | ------ | -------- | --------------------------------------------------------------- |
| `org_id`        | string | Yes      | Organization ID (UUID)                                          |
| `assessment_id` | string | Yes      | Window assessment UUID — get from `scf_list_window_assessments` |

---

## `scf_get_control_assessment_composite`

Get the rolled-up assessment composite for one SCF control: composite score, status band, included/missing evidence IDs, mandatory gaps, per-window detail. 404 if no composite row exists yet (async).

| Parameter | Type   | Required | Description                                                     |
| --------- | ------ | -------- | --------------------------------------------------------------- |
| `org_id`  | string | Yes      | Organization ID (UUID) — get from `scf_list_organizations`      |
| `scf_id`  | string | Yes      | SCF control ID in `DOMAIN-NN` format (e.g., `AST-01`, `GOV-02`) |

---

## `scf_list_control_assessment_composites`

List rolled-up assessment composites for the org. Cursor-paginated, worst-band first (insufficient → sufficient). Filter by status/domain/computation_version. Pass `next_cursor` to page forward.

| Parameter             | Type   | Required | Description                                                              |
| --------------------- | ------ | -------- | ------------------------------------------------------------------------ |
| `org_id`              | string | Yes      | Organization ID (UUID)                                                   |
| `status`              | string | No       | Comma-separated `composite_status` values (e.g., `insufficient,partial`) |
| `domain`              | string | No       | Filter by SCF domain code (e.g., `BCD`, `GOV`, `AST`)                    |
| `computation_version` | number | No       | Restrict to composites computed at this algorithm version                |
| `limit`               | number | No       | Page size (1–500, default 100)                                           |
| `cursor`              | string | No       | Opaque pagination cursor — pass `next_cursor` from a prior response      |

---

## Example prompts

- "What evidence do I need to collect for SOC 2 audit?"
- "Run AI assessment on the latest file uploaded to `E-IAM-01`."
- "Give me this month's evidence validation pass rate."
- "Trigger windowed assessments for all my `daily`-frequency evidence items."
- "Show evidence maturity by control domain."
