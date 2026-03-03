---
description: Create comprehensive test scenarios with appropriate test level recommendations for story implementation.
---

## Workflow

1. Identify the project root and PBI ID.
   - If either is missing, ask for them before reading or writing files.
2. Locate the input specs at `<project>/spec/<PBI-ID>`.
   - Read all files in that folder as the source requirements.
   - If the folder is missing or empty, ask for the correct path.
3. Determine requested testcase types.
   - Supported types: manual (UI/UX, functional, integration, e2e), BDD (e2e), API.
   - If not specified, ask which types to generate.
4. Resolve output folders under `<project>/testcase/` using the naming rule:
   - `<PBI-ID>-manual`
   - `<PBI-ID>-bdd`
   - `<PBI-ID>-api`
   - If the user wants different naming, confirm and follow their instruction.
5. Confirm testcase format before writing.
   - For manual test cases, always use the CSV template in `.agent/skills/testcase-generator/references/manual.csv`.
   - If a requested type has no provided format (fields, file type, templates), ask for it and wait.
   - Once provided, keep formatting consistent across files for the same type.
6. Generate test cases and write outputs into the resolved folders.
   - Load `.agent/skills/testcase-generator/SKILL.md` for detailed create manual test case.
   - Keep traceability to the source requirements (e.g., include requirement IDs or references).
   - Keep each PBI isolated; do not mix multiple PBIs in the same output.

## Output Expectations

- Create only the testcase folders needed for the requested types.
- Do not modify or overwrite input specs.
- If requirements are ambiguous or missing acceptance criteria, ask clarifying questions before final output.