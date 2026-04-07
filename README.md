# IntelliJ MCP Guide for Claude Code

A skill that teaches Claude Code how to efficiently use the JetBrains IntelliJ MCP server tools — avoiding wasteful calls, context bloat, and mis-parameterized requests.

## What it does

When Claude Code is connected to IntelliJ via MCP, it has access to 20+ IDE tools (search, read, edit, refactor, run, etc.). Without guidance, the agent tends to:

- Use `grep`/`cat`/`sed` via terminal instead of indexed IDE tools
- Forget `projectPath`, causing ambiguous resolution
- Read entire large files without truncation limits
- Search without `fileMask` or `directoryToSearch`, flooding context
- Use text replace instead of semantic `rename_refactoring`

This skill fixes all of that.

## Installation

### Option 1: Copy the skill file

```bash
# In your project root
mkdir -p .claude/skills
cp .claude/skills/intellij-mcp-guide.md /path/to/your/project/.claude/skills/
```

### Option 2: Reference in CLAUDE.md

Add to your project's `CLAUDE.md`:

```markdown
Read and follow the guidelines in .claude/skills/intellij-mcp-guide.md when using IntelliJ MCP tools.
```

### Option 3: User-level install

```bash
mkdir -p ~/.claude/skills
cp .claude/skills/intellij-mcp-guide.md ~/.claude/skills/
```

## Covered tools (20/20)

| Category | Tools |
|---|---|
| Navigation | `list_directory_tree`, `find_files_by_name_keyword`, `find_files_by_glob`, `get_all_open_file_paths`, `open_file_in_editor` |
| Reading | `get_file_text_by_path` |
| Searching | `search_in_files_by_text`, `search_in_files_by_regex` |
| Understanding | `get_symbol_info`, `get_file_problems` |
| Editing | `replace_text_in_file`, `create_new_file`, `rename_refactoring`, `reformat_file` |
| Running | `get_run_configurations`, `execute_run_configuration`, `execute_terminal_command` |
| Metadata | `get_project_dependencies`, `get_project_modules`, `get_repositories` |

## License

MIT
