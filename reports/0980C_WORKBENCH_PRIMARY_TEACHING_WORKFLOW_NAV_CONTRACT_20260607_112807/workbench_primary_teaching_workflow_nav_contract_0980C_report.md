# 0980C Workbench Primary Teaching Workflow Nav Contract

0980C defines the topbar primary teaching workflow navigation contract.

The temporary primary menu label `任务列表` is rejected. The registered primary domains are:

- 教学规划
- 课堂设计
- 课堂实施
- 评价复盘
- 方案资源

Dropdown menus select the work type inside the current domain. The lower context render strip shows current domain, current task type, secondary menu, progress, and the next required teacher action. The main workspace remains responsible for full cards, fields, candidate content, revisions, and preview artifacts.

This stage is contract-only. It does not modify frontend UI, runtime, backend, provider, memory, registry, database, endpoint, scoring, export, or deploy paths.

Next stage:

`0980D_WORKBENCH_PRIMARY_TEACHING_WORKFLOW_NAV_READONLY_PREVIEW_APPLY`

`next_stage_requires_explicit_decision=true`
