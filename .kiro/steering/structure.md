# Project Structure

## Root Organization

```
.agent/                    # Agent configuration and resources
  skills/                  # Reusable agent skills
    testcase-generator/    # Test case generation skill
      SKILL.md            # Skill definition
      references/         # Templates and reference files
        manual.csv        # CSV template for manual test cases
  workflows/              # Agent workflow definitions
    create-manual-test.md # Manual test creation workflow

.kiro/                    # Kiro IDE configuration
  steering/               # Steering documents (this folder)

projects/                 # Main project workspace
  spec/                   # Specification documents by PBI
    <PBI-ID>/            # Each PBI has its own folder
  testcase/               # Generated test cases by PBI
    <PBI-ID>-manual/     # Manual test cases
    <PBI-ID>-bdd/        # BDD test cases
    <PBI-ID>-api/        # API test cases
```

## Naming Conventions

### PBI Identifiers
- Use descriptive names with underscores or spaces
- Examples: `PBI_point-management`, `Point Expiration feature`, `Upload_MO_File_screen`

### Test Case Folders
- Format: `<PBI-ID>-<type>`
- Types: `manual`, `bdd`, `api`
- Examples: `Point Expiration feature-manual`, `Upload_MO_File_screen-manual`

### File Naming
- Specs: Descriptive markdown files in `projects/spec/<PBI-ID>/`
- Manual tests: `manual.csv` or `manual_testcases.csv` in testcase folders
- Quality gates: `{epic}.{story}-{slug}.yml` in qa location

## Key Patterns

### Spec Files
- Written in markdown with clear section headers
- May include Japanese text for UI labels and messages
- Focus on feature requirements and acceptance criteria
- Organized by screen or feature area

### Test Case Files
- Manual tests use CSV format with specific columns:
  - Main Category
  - Sub Category
  - Pre-conditions
  - Steps to Perform (include Data test)
  - Expected Results
- Each PBI's test cases are isolated in separate folders
- Maintain traceability to source requirements

### Agent Resources
- Skills define reusable capabilities
- Workflows orchestrate multi-step processes
- Reference files provide templates and examples
- All agent resources use markdown with YAML frontmatter
