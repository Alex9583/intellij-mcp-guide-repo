---
name: intellij-mcp-guide
description: >
  Guide for efficiently using the JetBrains IntelliJ MCP server tools when browsing, navigating, searching, editing, or running code in a JetBrains IDE (IntelliJ IDEA, PyCharm, WebStorm, GoLand, etc.). 
  ALWAYS consult this skill when any JetBrains/IntelliJ MCP tool is available in the session — including tools like get_file_text_by_path, search_in_files_by_text, search_in_files_by_regex, list_directory_tree, find_files_by_name_keyword, find_files_by_glob, get_file_problems, get_symbol_info, replace_text_in_file, create_new_file, execute_terminal_command, rename_refactoring, reformat_file, open_file_in_editor, get_run_configurations, execute_run_configuration, get_project_dependencies, get_project_modules, get_repositories, get_all_open_file_paths.
  Use this skill even if the user doesn't mention IntelliJ explicitly — if the MCP tools are present, follow these guidelines to avoid wasteful, redundant, or mis-parameterized calls that bloat context and burn tokens.
---

# IntelliJ MCP — Efficient Usage Guide

## Golden Rules

1. **ALWAYS pass `projectPath`** — Every single tool accepts it. Omitting it forces the IDE to guess, which can fail in multi-project setups or return wrong results. Use the working directory or the path the user gave you.
2. **Prefer IDE tools over shell commands** — `list_directory_tree` > `ls -R`, `search_in_files_by_text` > `grep -r`, `get_file_text_by_path` > `cat`. IDE tools are faster (they use indexes) and produce cleaner output.
3. **One purpose per call** — Don't chain unrelated work into one step. But also don't make 5 calls when 1 suffices.
4. **Read before you write** — Always read a file or search for context before editing. Never guess file contents.
5. **Minimize output volume** — Use `maxLinesCount`, `maxUsageCount`, `fileMask`, `directoryToSearch` parameters aggressively to avoid flooding your context with irrelevant data.

---

## Tool Reference & Best Practices

### Navigation & Discovery

| Tool | Use When | Key Tips |
|---|---|---|
| `list_directory_tree` | Understanding project structure | Set `maxDepth: 2-3`. Don't go deeper unless needed. Use this FIRST to orient yourself. |
| `find_files_by_name_keyword` | You know part of a filename | **Fastest** file finder — uses IDE indexes. Prefer over `find_files_by_glob` when possible. Searches names only, not paths. |
| `find_files_by_glob` | You need path-pattern matching (e.g. `src/**/*.java`) | Slower than name keyword. Use `subDirectoryRelativePath` to narrow scope. Set `fileCountLimit` low (10-20). Leave `addExcluded: false` to skip gitignored/build files. |
| `get_all_open_file_paths` | Knowing what the user is currently working on | Lightweight call. Good to orient yourself at the start of a session. |
| `open_file_in_editor` | Showing a file to the user in the IDE | Use to direct the user's attention. Path can be absolute or relative. Don't use just to "read" a file — use `get_file_text_by_path` for that. |

**Anti-patterns:**
- ❌ `list_directory_tree` with `maxDepth: 10` — generates massive output, wastes tokens
- ❌ `find_files_by_glob` with `**/*` — returns everything, useless
- ❌ Using `execute_terminal_command` with `find` or `ls -R` — slower, unindexed, noisier

### Reading Files

| Tool | Use When | Key Tips |
|---|---|---|
| `get_file_text_by_path` | Reading a specific file | Always set `maxLinesCount` (200-500 for exploration, higher only if needed). Use `truncateMode: "middle"` for large files to see both header/imports and end. |

**Anti-patterns:**
- ❌ Reading an entire 5000-line file without `maxLinesCount` — context explosion
- ❌ Reading the same file multiple times — cache what you read in your reasoning
- ❌ Using `execute_terminal_command` with `cat` instead of `get_file_text_by_path`

### Searching Code

| Tool | Use When | Key Tips |
|---|---|---|
| `search_in_files_by_text` | Exact substring match (class name, method name, string literal) | **Prefer this over regex** for simple searches — it's faster. Always set `fileMask` when you know the language (e.g. `*.java`, `*.kt`). Set `maxUsageCount: 20-50`. Use `directoryToSearch` to narrow to relevant module. |
| `search_in_files_by_regex` | Pattern matching (e.g. `TODO.*fix`, version patterns) | Only use when text search isn't enough. Keep regex simple. Same filtering params apply. |

**Anti-patterns:**
- ❌ `search_in_files_by_regex` for a simple string — use `search_in_files_by_text` instead
- ❌ Searching with no `fileMask` and no `directoryToSearch` on a large project — too many results
- ❌ Setting `maxUsageCount` too high (>100) — you won't read all of them anyway
- ❌ Searching, then reading every matched file in full — just use the search context snippets; only read files where you need more surrounding context

### Understanding Code

| Tool | Use When | Key Tips |
|---|---|---|
| `get_symbol_info` | Understanding a type, method, variable at a specific location | Equivalent to Ctrl+Q / Quick Documentation. Provide exact `line` and `column` (1-based). Great for understanding APIs without reading entire files. |
| `get_file_problems` | Checking a file for errors after editing | Set `errorsOnly: true` for a quick check. Use `timeout: 10000` as default. Run this AFTER making changes, not before (unless diagnosing an issue). |

**Anti-patterns:**
- ❌ Calling `get_symbol_info` without knowing the exact position — read the file first to find the right line/column
- ❌ Running `get_file_problems` on every file in the project — only check files you've changed or that the user asks about

### Editing Code

| Tool | Use When | Key Tips |
|---|---|---|
| `replace_text_in_file` | Targeted find-and-replace | **Preferred editing method.** Use `replaceAll: false` for single replacements to avoid unintended changes. Provide enough context in `oldText` to be unique. Set `caseSensitive: true` (default). File auto-saves after edit. Check return value: `"no occurrences found"` means your `oldText` doesn't match — re-read the file to get the exact text. |
| `create_new_file` | Creating a new file | Set `overwrite: false` unless you explicitly intend to replace. Parent dirs are created automatically. |
| `rename_refactoring` | Renaming a symbol (variable, class, method) | **Always prefer over text replace for symbol renaming** — it's semantic, updates all references project-wide. Provide the exact current `symbolName`. |
| `reformat_file` | Applying IDE code style | Run after creating or heavily editing a file. Uses the project's configured code style. |

**Anti-patterns:**
- ❌ Using `replace_text_in_file` to rename a class/method across files — use `rename_refactoring` instead
- ❌ `oldText` that matches multiple locations + `replaceAll: true` — causes unintended edits
- ❌ Creating a file with `overwrite: true` without reading the existing file first
- ❌ Using `execute_terminal_command` with `sed` for edits — loses IDE integration, no undo, no auto-save

### Running & Executing

| Tool | Use When | Key Tips |
|---|---|---|
| `get_run_configurations` | Listing available run/test configs | Call once, cache the result. Don't call repeatedly. |
| `execute_run_configuration` | Running a specific config (app, test) | Always call `get_run_configurations` first to get exact names. Set a reasonable `timeout` (30000-60000 ms). Use `truncateMode: "end"` for build output (errors are usually at the end). Set `maxLinesCount: 100-200`. |
| `execute_terminal_command` | Arbitrary shell commands | Last resort for things not covered by other tools. Set `timeout` appropriately. Use `reuseExistingTerminalWindow: true` to avoid terminal spam. Set `maxLinesCount: 100` and `truncateMode: "end"`. Set `executeInShell: true` if the command needs the user's shell env (PATH, aliases, nvm, sdkman, etc.). |

**Anti-patterns:**
- ❌ Using `execute_terminal_command` for `gradle build` when a run configuration exists — use `execute_run_configuration`
- ❌ Forgetting `timeout` — commands hang indefinitely
- ❌ `maxLinesCount` not set — build logs dump thousands of lines into context

### Project Metadata

| Tool | Use When | Key Tips |
|---|---|---|
| `get_project_dependencies` | Understanding what libraries are available | Call once per session. |
| `get_project_modules` | Understanding project structure in multi-module builds | Call once per session. |
| `get_repositories` | Identifying VCS roots | Call once per session. |

---

## Workflow Patterns

### Pattern 1: Orientation (start of any task)
```
1. get_all_open_file_paths          → know what user is working on
2. list_directory_tree (maxDepth:2) → project structure overview
3. (optional) get_project_modules   → if multi-module project
```

### Pattern 2: Find and understand code
```
1. search_in_files_by_text (with fileMask + directoryToSearch + maxUsageCount:20)
2. get_file_text_by_path on 1-2 most relevant matches (with maxLinesCount)
3. get_symbol_info on specific symbols if needed
```

### Pattern 3: Edit code safely
```
1. get_file_text_by_path            → read current state
2. replace_text_in_file             → make targeted edit
3. get_file_problems (errorsOnly)   → verify no errors introduced
4. (optional) reformat_file         → clean up formatting
```

### Pattern 4: Rename a symbol
```
1. rename_refactoring               → one call, all references updated
2. get_file_problems on affected files → verify
```
Do NOT search-and-replace across files manually. The IDE's refactoring handles imports, references, and string usages.

### Pattern 5: Run and diagnose
```
1. get_run_configurations            → list available configs
2. execute_run_configuration         → run with truncateMode:"end", maxLinesCount:200
3. If failure: get_file_problems on implicated files
4. Fix → rerun
```

---

## Context Budget Rules

Your context window is finite. Every tool response consumes tokens. Follow these rules:

1. **Cap search results**: `maxUsageCount: 20-30` for exploratory searches, `5-10` when you know what you're looking for.
2. **Cap file reads**: `maxLinesCount: 300` default. Only increase if you genuinely need more.
3. **Cap directory trees**: `maxDepth: 2` default. Go to 3-4 only for specific subdirectories.
4. **Cap terminal output**: `maxLinesCount: 100`, `truncateMode: "end"`.
5. **Don't re-read**: If you already have a file's content in your context, don't read it again unless it was modified.
6. **Don't over-search**: One well-targeted search > three broad searches. Use `fileMask` and `directoryToSearch`.
7. **Batch your understanding**: Orient once, then work. Don't interleave discovery with every small edit.

---

## Common Mistakes to Avoid

| Mistake | Why It's Bad | Do This Instead |
|---|---|---|
| Omitting `projectPath` | Ambiguous resolution, wrong project | Always pass it |
| `grep -r` via terminal | Slow, unindexed, messy output | `search_in_files_by_text` |
| `cat` via terminal | No truncation control | `get_file_text_by_path` |
| `sed` via terminal | No undo, no IDE awareness | `replace_text_in_file` |
| Reading entire large files | Context bloat | Set `maxLinesCount` |
| Regex search for literal text | Slower, risk of regex escaping bugs | `search_in_files_by_text` |
| Manual multi-file rename | Misses references, breaks imports | `rename_refactoring` |
| Repeated `list_directory_tree` | Structure doesn't change mid-task | Call once, remember |
| `find` command in terminal | Slow, not indexed | `find_files_by_name_keyword` |
| No `fileMask` on search | Returns results from test files, configs, generated code | Always scope by file type |
