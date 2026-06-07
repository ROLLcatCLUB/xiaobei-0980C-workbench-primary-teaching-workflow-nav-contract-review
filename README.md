# 0980C Workbench Primary Teaching Workflow Nav Contract Review

This review area contains the 0980C contract-only package for registering Xiaobei Workbench topbar teaching workflow domains.

## Review Scope

- Stage: `0980C_WORKBENCH_PRIMARY_TEACHING_WORKFLOW_NAV_CONTRACT`
- Status: `CONTRACT_PASS`
- Purpose: reject the temporary topbar primary label `任务列表` and define five primary workflow domains:
  - `教学规划`
  - `课堂设计`
  - `课堂实施`
  - `评价复盘`
  - `方案资源`

## Placement Rule

- Topbar: primary workflow domains only.
- Dropdown: work type selection inside the current domain.
- Lower context render strip: current domain, current task type, secondary menu, progress, and next required teacher action.
- Main workspace: candidate cards, field collection, generated content, revision workspace, and preview artifacts.

## Boundaries

- `contract_only=true`
- `visible_ui_apply_performed=false`
- `frontend_modified=false`
- `backend_modified=false`
- `runtime_modified=false`
- `provider_called=false`
- `memory_write=false`
- `registry_written=false`
- `route_created=false`
- `endpoint_created=false`

## Validation

Run from this review root:

```powershell
python -m py_compile scripts/validate_workbench_primary_teaching_workflow_nav_contract_0980C.py
python scripts/validate_workbench_primary_teaching_workflow_nav_contract_0980C.py
python scripts/validate_workbench_primary_teaching_workflow_nav_contract_0980C.py --root .
```

Expected marker:

```text
ALL_0980C_WORKBENCH_PRIMARY_TEACHING_WORKFLOW_NAV_CONTRACT_CHECKS_OK
```

## Key Files

- `docs/foundation/workbench_primary_teaching_workflow_nav_contract_0980C.json`
- `docs/foundation/workbench_primary_teaching_workflow_nav_schema_0980C.json`
- `outputs/workbench_primary_teaching_workflow_nav_0980C/primary_teaching_workflow_nav_registry_sample_0980C.json`
- `reports/0980C_WORKBENCH_PRIMARY_TEACHING_WORKFLOW_NAV_CONTRACT_20260607_112807/workbench_primary_teaching_workflow_nav_contract_0980C_result.json`
- `reports/0980C_WORKBENCH_PRIMARY_TEACHING_WORKFLOW_NAV_CONTRACT_20260607_112807/workbench_primary_teaching_workflow_nav_contract_0980C_review_package.zip`

## Next Stage

`0980D_WORKBENCH_PRIMARY_TEACHING_WORKFLOW_NAV_READONLY_PREVIEW_APPLY`

`next_stage_requires_explicit_decision=true`
