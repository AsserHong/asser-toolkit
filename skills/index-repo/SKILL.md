---
name: index-repo
description: "Generate universal LLM index files for efficient AI-assisted codebase navigation across all major tools (Claude Code, Codex, Copilot, Cursor, Windsurf, Gemini CLI)"
argument-hint: "[--tools claude,codex,copilot,cursor,windsurf,gemini,all] [--benchmark] [--subdirs]"
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
  - Grep
  - Agent
  - AskUserQuestion
---

<objective>
Generate a universal concept-to-file index that helps any LLM tool navigate this repository
efficiently. The core artifact is `.llm-index/INDEX.md` — a structured lookup table mapping
concepts to file paths, line numbers, and type signatures. Thin wrapper files are generated
for each LLM tool (AGENTS.md, CLAUDE.md, GEMINI.md, .cursor/rules/, etc.).

Optionally generates a benchmark to quantify indexing effectiveness.
</objective>

<arguments>
Parse $ARGUMENTS for these flags:
- `--tools <list>`: Comma-separated tool targets. Options: claude, codex, copilot, cursor, windsurf, gemini, all. Default: claude,codex
- `--benchmark`: Generate benchmark questions and estimated efficiency scores
- `--subdirs`: Generate per-module subdirectory indexes in `.llm-index/modules/`
- `--size <tier>`: Override auto-detected size tier (small, medium, large, huge)
- `--merge`: Auto-merge with existing config files (no user prompt)
- `--force`: Overwrite existing config files (no user prompt)
- `--target <path>`: Target repo path. Default: current working directory

If no arguments, use defaults: --tools claude,codex, auto-detect size, prompt on conflicts.
</arguments>

<process>

## Phase 0: Assess Repository

### 0.1 Determine target directory
```
TARGET_DIR = $ARGUMENTS --target value, or current working directory
```

### 0.2 Count source files and LOC
Run Bash:
```bash
cd "$TARGET_DIR"
# Count source files (exclude node_modules, vendor, dist, build, .git, __pycache__, .next, .nuxt)
find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" -o -name "*.vue" -o -name "*.py" -o -name "*.rs" -o -name "*.go" -o -name "*.java" -o -name "*.kt" -o -name "*.swift" -o -name "*.rb" -o -name "*.php" -o -name "*.cs" -o -name "*.cpp" -o -name "*.c" -o -name "*.h" \) \
  -not -path "*/node_modules/*" -not -path "*/vendor/*" -not -path "*/dist/*" \
  -not -path "*/build/*" -not -path "*/.git/*" -not -path "*/__pycache__/*" \
  -not -path "*/.next/*" -not -path "*/.nuxt/*" -not -path "*/generated/*" \
  | wc -l

# Count LOC
find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" -o -name "*.vue" -o -name "*.py" -o -name "*.rs" -o -name "*.go" \) \
  -not -path "*/node_modules/*" -not -path "*/vendor/*" -not -path "*/dist/*" \
  -not -path "*/build/*" -not -path "*/.git/*" \
  -exec cat {} + 2>/dev/null | wc -l
```

### 0.3 Classify size tier
| Tier | Source Files | Strategy |
|------|-------------|----------|
| Small | <30 | All symbols, flat table, no subdirs |
| Medium | 30-300 | Top 10 concepts, module indexes if --subdirs |
| Large | 300-2000 | Parallel Agent scanning, top 20 concepts |
| Huge | >2000 | Entry points only, module stubs |

Override with `--size` flag if provided.

### 0.4 Detect language and framework
Read these files (whichever exist): package.json, Cargo.toml, go.mod, pyproject.toml, pom.xml, build.gradle, Makefile.
Determine: primary language, framework, package manager, build/test/lint commands.

### 0.5 Detect monorepo markers
Check for: pnpm-workspace.yaml, rush.json, lerna.json, nx.json, Cargo.toml [workspace], go.work.
If found, enumerate workspace packages.

### 0.6 Detect existing LLM config files
Glob for: CLAUDE.md, AGENTS.md, GEMINI.md, .cursor/rules/*.mdc, .github/copilot-instructions.md, .windsurf/rules/*.md.
If found and neither --merge nor --force:
  - Use AskUserQuestion: for each existing file, ask merge/overwrite/skip.
If --merge: will append an `## LLM Index` section to existing files.
If --force: will overwrite.

Report findings to user before proceeding.

---

## Phase 1: Analyze Repository

### 1.1 Entry point detection

**TypeScript/JavaScript repos:**
- Read package.json fields: main, module, exports, types, bin
- Glob for: src/index.ts, src/main.ts, src/app.ts, src/server.ts, index.ts, app.ts
- For monorepos: repeat per workspace package

**Python repos:**
- Read pyproject.toml [project.scripts] and [project.entry-points]
- Glob for: __main__.py, app.py, main.py, cli.py, src/*/__init__.py

**Rust repos:**
- Read Cargo.toml [lib] and [[bin]] sections
- Check src/lib.rs, src/main.rs

**Go repos:**
- Find all main.go files; read go.mod for module name

### 1.2 Public API surface extraction

Use Grep to find exports. For each exported symbol, record:
- **name**: symbol name
- **kind**: function | class | interface | type | const | enum | composable | hook
- **file**: relative path from repo root
- **line**: line number of the declaration
- **signature**: the declaration line (trimmed to ~100 chars)

**TypeScript/JavaScript patterns:**
```
Grep: ^export\s+(function|class|const|type|interface|enum|default)
Grep: ^export\s+\{  (re-exports from barrel files)
```
For barrel files (index.ts), follow re-exports to find actual source files.

**Python patterns:**
```
Grep: ^(def|class|async def)\s+\w+  in __init__.py or files listed in __all__
```

**Rust patterns:**
```
Grep: ^pub\s+(fn|struct|enum|trait|type|const|mod)
```

**Go patterns:**
```
Grep: ^func\s+[A-Z]  or  ^type\s+[A-Z]  (exported = capitalized)
```

Cap extraction:
- Small repos: all symbols
- Medium repos: up to 100 symbols
- Large repos: up to 200 symbols (barrel file exports only)
- Huge repos: up to 100 entry-point symbols

### 1.3 Module boundary detection

**Single-package repos**: each immediate subdirectory under src/ = one module.
**Monorepos**: each workspace package = one module.

For each module, record:
- Name (directory name)
- Purpose (from barrel file comments, README, or first JSDoc/docstring)
- Export count
- Dependencies (grep import/require statements, map to module names)

### 1.4 Concept grouping

Group symbols into concepts using these rules (in priority order):
1. **Directory-based**: symbols in the same directory → same concept. Concept name = directory name in PascalCase.
2. **Naming-based**: symbols sharing a stem (AuthService, useAuth, authConfig → "Auth") → group.
3. **Import-based**: files heavily importing each other → likely one concept.

Each concept gets:
- Name (PascalCase, e.g., "PluginSystem")
- Description (1 line)
- List of (symbol, kind, file:line, signature)

Sort concepts by importance: entry-point concepts first, then by export count descending.

### 1.5 Key pattern detection

Grep for patterns to detect conventions:
- Factory functions: `createXxx`, `defineXxx`, `buildXxx`
- DI: `@injectable`, provide/inject, ServiceKey
- State management: createStore, defineStore, useReducer
- Testing framework: vitest, jest, pytest, cargo test
- Design patterns: observable, middleware, interceptor, adapter, plugin

Record top 5 patterns found.

---

## Phase 2: Generate Universal Index

### 2.1 Create `.llm-index/INDEX.md`

This is the CORE artifact. Use this template:

```markdown
# Repository Index

> Auto-generated by /index-repo on {DATE}.
> Concept-to-file lookup for LLM-assisted development.
> Regenerate after major refactors: `/index-repo`

## Quick Reference

| Command | Purpose |
|---------|---------|
| `{build_cmd}` | Build |
| `{test_cmd}` | Run tests |
| `{lint_cmd}` | Lint |
| `{dev_cmd}` | Dev server |

## Architecture

{ASCII_DIAGRAM — 10-20 lines showing module/layer structure}

{LAYER_RULE — e.g., "Dependency direction: L4 -> L2 -> L1 -> L0, never upward"}

## Concept Index

### {ConceptName}
> {one-line description}

| Symbol | Kind | Location | Signature |
|--------|------|----------|-----------|
| `{name}` | {kind} | `{file}:{line}` | `{signature}` |

{repeat for each concept}

## Entry Points

| Entry | File | Purpose |
|-------|------|---------|
| {name} | `{path}` | {description} |

## Module Map

| Module | Path | Exports | Depends On |
|--------|------|---------|------------|
| {name} | `{dir}/` | {count} | {deps} |

## Key Patterns

- **{pattern}**: {one-line explanation}
```

**Constraints:**
- Maximum 250 lines for INDEX.md
- Concept Index section: cap at 10 concepts (medium), 20 (large)
- Each concept: cap at 8 symbols (show most important, add "... and N more" note)

### 2.2 Create `.llm-index/ARCHITECTURE.md` (~80-120 lines)

Module dependency graph, data flow diagrams, layer rules, key design decisions.
Only generated for medium+ repos.

### 2.3 Create `.llm-index/API-SURFACE.md` (~100-200 lines)

Every public export with full type signature, grouped by module.
Only generated for medium+ repos.

---

## Phase 3: Generate Tool-Specific Wrappers

Each wrapper is intentionally thin (30-60 lines). It provides:
1. Repo overview (1-2 sentences)
2. Essential commands
3. Pointer to `.llm-index/INDEX.md` for detailed navigation

### 3.1 AGENTS.md (always generated)

This is the emerging cross-tool standard (Codex, Gemini CLI, Zed read this).

```markdown
# {repo-name}

## Overview
{1-2 sentence description}

## Commands
- Build: `{build_cmd}`
- Test: `{test_cmd}`
- Lint: `{lint_cmd}`

## Architecture
{3-5 line summary}

## Navigation
For concept-to-file lookup: see `.llm-index/INDEX.md`
For architecture details: see `.llm-index/ARCHITECTURE.md`
For full API surface: see `.llm-index/API-SURFACE.md`

## Conventions
{3-5 key coding conventions}
```

### 3.2 CLAUDE.md (default, merge-aware)

If existing CLAUDE.md found:
- **merge mode**: append an `## LLM Index` section at the end
- **overwrite mode**: generate fresh
- **no existing**: generate fresh

Claude Code auto-loads this file. Include slightly more inline content than AGENTS.md:

```markdown
# CLAUDE.md

## Overview
{description}

## Commands
{build/test/lint in code blocks}

## Architecture
{inline ASCII diagram, 15-20 lines}

## Key Patterns
{top 5 patterns, inline}

## LLM Index
Concept-to-file lookup: `.llm-index/INDEX.md`
Full API: `.llm-index/API-SURFACE.md`
Architecture: `.llm-index/ARCHITECTURE.md`
```

### 3.3 Other tool wrappers (opt-in via --tools)

**GEMINI.md**: Same structure as AGENTS.md.

**.cursor/rules/llm-index.mdc**:
```
---
description: Codebase index for navigation
globs: "**/*"
alwaysApply: true
---
# {repo-name} Index
{commands}
For concept-to-file lookup: .llm-index/INDEX.md
```

**.github/copilot-instructions.md**: Standard Copilot format, similar to AGENTS.md.

**.windsurf/rules/llm-index.md**: Standard Windsurf format, similar to AGENTS.md.

---

## Phase 4: Subdirectory Indexes (opt-in)

Triggered by: --subdirs flag, or automatically for large/huge repos.

For each detected module, create `.llm-index/modules/{module-name}.md`:

```markdown
# Module: {name}

> {one-line purpose}

## Exports

| Symbol | Kind | Line | Signature |
|--------|------|------|-----------|
{all exports from this module}

## Internal Structure
{directory tree, 5-10 lines}

## Dependencies
- Depends on: {list}
- Used by: {list}

## Key Files
| File | Purpose |
|------|---------|
{3-5 most important files in the module}
```

---

## Phase 5: Benchmark (opt-in)

Triggered by: --benchmark flag.

### 5.1 Generate questions

Auto-generate 12-15 questions based on Phase 1 findings:

**Easy (5 questions)** — answerable from INDEX.md alone:
- Pick 3 random symbols → "What file contains {Symbol}?"
- Pick 1 command → "What command runs {action}?"
- Pick 1 entry point → "What is the main entry point?"

**Medium (5 questions)** — INDEX.md + 1 file read:
- Pick 2 constructors/factories → "What parameters does {factory}() accept?"
- Pick 2 interfaces → "What methods does {Interface} define?"
- Pick 1 type → "What are the fields of {Type}?"

**Hard (2-5 questions)** — cross-file reasoning:
- Pick 1 data flow → "Trace the flow from {input} to {output}"
- Pick 1 extension point → "How would you add a new {extensible thing}?"

### 5.2 Estimate tool call counts

For each question, estimate:
- **without_index**: typical Glob/Grep/Read calls needed from scratch
  - Easy: 2 (1 Glob + 1 Read)
  - Medium: 3 (1 Grep + 2 Read)
  - Hard: 5 (2 Grep + 3 Read)
- **with_index**: calls needed with INDEX.md available
  - Easy: 1 (1 Read of INDEX.md, answer is inline)
  - Medium: 2 (1 Read INDEX.md + 1 Read target file)
  - Hard: 3-4 (1 Read INDEX.md + 2-3 Read target files)

### 5.3 Output files

`.llm-index/benchmark/questions.json`:
```json
{
  "repo": "{repo-name}",
  "generated": "{DATE}",
  "questions": [
    {
      "id": "E1",
      "difficulty": "easy",
      "question": "What file contains the GraphModel interface?",
      "gold_answer": "src/core/model/types.ts",
      "gold_line": 125,
      "verification": "exact_file_match",
      "estimated_tools_without_index": 2,
      "estimated_tools_with_index": 1
    }
  ]
}
```

`.llm-index/benchmark/BENCHMARK-RESULTS.md`:
```markdown
# Index Benchmark Results

## Methodology

**Efficiency Score** = sum(tools_without) / sum(tools_with)
- Score > 2.0 = significant improvement
- Score > 3.0 = excellent

## Estimated Results

| ID | Difficulty | Question | Without | With | Savings |
|----|-----------|----------|---------|------|---------|
| E1 | Easy | What file contains GraphModel? | 2 | 1 | 50% |
{all questions}

**Overall Efficiency Score: {score}x**

## Manual Verification Protocol

To verify with actual LLM sessions:

1. Rename `.llm-index/` to `.llm-index.bak/` and hide wrapper files
2. Open a fresh LLM session in this repo
3. Ask each question from questions.json, record actual tool calls used
4. Restore `.llm-index/` and wrapper files
5. Open a new fresh LLM session
6. Ask the same questions, record tool calls
7. Compare: actual_without / actual_with = measured efficiency score
```

---

## Completion

After all phases complete, report to user:
1. Files generated (list with line counts)
2. Estimated benchmark score (if --benchmark)
3. Suggested .gitignore additions
4. Reminder: "Regenerate with `/index-repo` after major refactors"

Suggest adding to .gitignore (uncommitted tool-specific files):
```
# Uncomment tools your team doesn't use:
# .cursor/rules/llm-index.mdc
# .windsurf/rules/llm-index.md
# GEMINI.md
```

Recommend committing: `.llm-index/`, `AGENTS.md`, `CLAUDE.md`

</process>

<success_criteria>
- [ ] `.llm-index/INDEX.md` generated with at least 5 concepts
- [ ] `AGENTS.md` generated (always)
- [ ] Requested tool-specific wrappers generated
- [ ] All generated files under 300 lines each
- [ ] No existing files overwritten without user consent (unless --force/--merge)
- [ ] If --benchmark: questions.json + BENCHMARK-RESULTS.md generated
- [ ] If --subdirs: per-module index files generated
- [ ] User informed of generated files and next steps
</success_criteria>
