# Technology Stack

## Framework
- BMad-Method framework for agent-based QA workflows
- Agent bundle system with YAML-based configuration

## File Formats
- Markdown (.md) for specifications and documentation
- CSV for manual test cases
- YAML for quality gate decisions and agent configurations

## Project Structure
- No build system or compilation required
- Documentation and test case generation workflow
- Agent-based task execution system

## Common Commands

Since this is a documentation and test case management system, there are no build or test commands. The workflow is agent-driven:

1. Specs are created in `projects/spec/<PBI-ID>/`
2. Test cases are generated in `projects/testcase/<PBI-ID>-<type>/`
3. Quality gates are managed through agent commands (gate, review, nfr-assess, etc.)

## Key Dependencies
- Agent skills located in `.agent/skills/`
- Agent workflows located in `.agent/workflows/`
- Reference templates in `.agent/skills/testcase-generator/references/`
