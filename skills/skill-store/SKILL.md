---
name: skill-store
description: "Browse, search, and install community skills from alirezarezvani/claude-skills. Use when you need new capabilities like engineering workflows, marketing automation, project management, compliance frameworks, or any specialized agent skill."
argument-hint: "[search query describing what you need, or 'list' to browse categories]"
allowed-tools:
  - WebFetch
  - WebSearch
  - Write
  - Read
  - Bash
  - Glob
  - Grep
  - Agent
  - AskUserQuestion
---

<objective>
Help the user discover and install skills from the alirezarezvani/claude-skills community repository
(https://github.com/alirezarezvani/claude-skills) — the largest open-source library of Claude Code skills
with 233+ production-ready skills across 11+ domains.

This skill acts as a package manager: it searches the catalog, recommends skills based on the user's
needs, explains when and why to use each skill, and installs them locally.

Usage:
- `/skill-store` — browse available skill categories interactively
- `/skill-store <need>` — search by need, e.g. "API testing", "security audit", "project planning"
- `/skill-store install <skill-name>` — install a specific skill by name
- `/skill-store list` — list all available categories
- `/skill-store list <category>` — list skills in a specific category
- `/skill-store update <skill-name>` — re-download latest version of an installed skill
- `/skill-store installed` — show all locally installed community skills
</objective>

<constants>
REPO_OWNER: alirezarezvani
REPO_NAME: claude-skills
REPO_BRANCH: main
REPO_BASE_URL: https://raw.githubusercontent.com/alirezarezvani/claude-skills/main
GITHUB_API_BASE: https://api.github.com/repos/alirezarezvani/claude-skills
LOCAL_SKILL_DIR: ~/.claude/skills
</constants>

<categories>
The community repository organizes skills into these top-level domains:

| Category Directory     | Domain                        | Description                                                        |
|------------------------|-------------------------------|--------------------------------------------------------------------|
| `engineering/`         | Software Engineering          | Architecture, frontend, backend, QA, DevOps, security, AI/ML, data |
| `engineering-team/`    | Advanced Engineering          | Agent design, RAG, MCP servers, CI/CD, observability, platform ops |
| `marketing-skill/`     | Marketing                     | SEO, content, social media, email, analytics, brand strategy       |
| `product-team/`        | Product Management            | Roadmaps, user research, competitive analysis, PRDs                |
| `project-management/`  | Project Management            | Agile, sprint planning, risk management, resource allocation       |
| `c-level-advisor/`     | Executive Advisory            | CEO/CTO/CFO/CMO/COO strategic guidance and decision frameworks     |
| `ra-qm-team/`          | Regulatory & Quality          | ISO, SOC, GDPR, FDA compliance, audit preparation                 |
| `finance/`             | Finance                       | Financial modeling, budgeting, reporting                           |
| `business-growth/`     | Business Growth               | Sales, partnerships, growth strategy                               |
| `agents/`              | Agent Personas & Orchestration| Pre-configured agent identities and multi-skill coordination       |
| `orchestration/`       | Orchestration                 | Multi-skill coordination protocols                                 |
</categories>

<workflow>

## Phase 1: Parse User Intent

Determine the user's goal from $ARGUMENTS:

1. **No arguments or general question** → Go to Phase 2 (Interactive Browse)
2. **"list"** → Go to Phase 3 (List Categories)
3. **"list <category>"** → Go to Phase 4 (List Skills in Category)
4. **"install <skill-name>"** → Go to Phase 6 (Install)
5. **"update <skill-name>"** → Go to Phase 6 (Install with overwrite)
6. **"installed"** → Go to Phase 7 (Show Installed)
7. **A descriptive need** (e.g. "API testing", "security audit") → Go to Phase 5 (Search & Recommend)

---

## Phase 2: Interactive Browse

Present the category table from <categories> to the user.
Ask which domain interests them using AskUserQuestion.
Once they pick a category, proceed to Phase 4.

---

## Phase 3: List Categories

Display the category table from <categories> with a brief one-line description of each.
Tell the user they can:
- Pick a category to explore: `/skill-store list engineering`
- Search by need: `/skill-store I need help with CI/CD pipelines`

---

## Phase 4: List Skills in Category

Fetch the directory listing for the chosen category:

```
WebFetch: https://github.com/alirezarezvani/claude-skills/tree/main/<category-dir>
Prompt: List all subdirectories in this directory. Each subdirectory is a skill. Return just the names.
```

Present the skill list to the user. For each skill, fetch its SKILL.md frontmatter to show the description:

```
WebFetch: https://raw.githubusercontent.com/alirezarezvani/claude-skills/main/<category-dir>/<skill-name>/SKILL.md
Prompt: Extract only the YAML frontmatter (name and description fields) from this SKILL.md file.
```

Format as a table:
| Skill | Description | Install Command |
|-------|-------------|-----------------|
| name  | description | `/skill-store install <name>` |

---

## Phase 5: Search & Recommend

This is the most important phase — the user described a need and wants recommendations.

### Step 5.1: Understand the Need
Parse the user's description. Identify:
- **Domain**: which category/categories are relevant
- **Keywords**: specific technologies, frameworks, or concepts mentioned
- **Task type**: what kind of work (building, testing, auditing, planning, etc.)

### Step 5.2: Search the Repository

Use multiple strategies in parallel:

**Strategy A — Category-based browsing:**
Based on the identified domain, fetch the relevant category directory listing and scan skill names/descriptions.

**Strategy B — README search:**
```
WebFetch: https://raw.githubusercontent.com/alirezarezvani/claude-skills/main/README.md
Prompt: Find all skills related to "<user's need>". Return skill names, their category, and descriptions.
```

**Strategy C — STORE.md search (if available):**
```
WebFetch: https://raw.githubusercontent.com/alirezarezvani/claude-skills/main/STORE.md
Prompt: Find all skills related to "<user's need>". Return skill names, categories, and descriptions.
```

### Step 5.3: Rank and Present Recommendations

Present the top 3-5 most relevant skills in this format:

For each recommended skill:
```
### <Skill Name>
- **What it does**: <one-line summary>
- **When to use it**: <specific scenarios where this skill is valuable>
- **Category**: <domain category>
- **Install**: `/skill-store install <skill-name>`
```

Then ask the user which skill(s) they want to install using AskUserQuestion.

---

## Phase 6: Install Skill

### Step 6.1: Locate the Skill

Search for the skill across category directories:
```
WebFetch: https://github.com/alirezarezvani/claude-skills/search?q=<skill-name>+path%3A**%2FSKILL.md
```

Or try common category paths:
- `engineering/<skill-name>/SKILL.md`
- `engineering-team/<skill-name>/SKILL.md`
- `marketing-skill/<skill-name>/SKILL.md`
- `product-team/<skill-name>/SKILL.md`
- `project-management/<skill-name>/SKILL.md`
- `c-level-advisor/<skill-name>/SKILL.md`
- `ra-qm-team/<skill-name>/SKILL.md`
- `finance/<skill-name>/SKILL.md`
- `business-growth/<skill-name>/SKILL.md`
- `agents/<skill-name>/SKILL.md`
- `orchestration/<skill-name>/SKILL.md`

### Step 6.2: Download Skill Content

Fetch the SKILL.md:
```
WebFetch: https://raw.githubusercontent.com/alirezarezvani/claude-skills/main/<category>/<skill-name>/SKILL.md
Prompt: Return the COMPLETE raw content of this file. Do not summarize or truncate.
```

IMPORTANT: The SKILL.md content must be preserved exactly as-is. Do not modify, summarize, or reformat it.

### Step 6.3: Check for Additional Files

Check if the skill has scripts/ or references/ directories:
```
WebFetch: https://github.com/alirezarezvani/claude-skills/tree/main/<category>/<skill-name>
Prompt: List all files and subdirectories in this skill directory. Include scripts/, references/, and any other files.
```

### Step 6.4: Write to Local Directory

```bash
# Create the skill directory
mkdir -p ~/.claude/skills/<skill-name>
```

Write the SKILL.md file using the Write tool:
```
Write: ~/.claude/skills/<skill-name>/SKILL.md
Content: <exact content fetched from GitHub>
```

If scripts/ or references/ exist, download each file similarly:
```bash
mkdir -p ~/.claude/skills/<skill-name>/scripts
mkdir -p ~/.claude/skills/<skill-name>/references
```

### Step 6.5: Verify Installation

```bash
# Verify the file was written
cat ~/.claude/skills/<skill-name>/SKILL.md | head -5
```

Read the installed SKILL.md and extract the frontmatter to confirm:
- name matches
- description is present
- file is not truncated

### Step 6.6: Post-Install Guidance

After successful installation, provide:

1. **How to use**: Show the slash command (e.g., `/<skill-name>`)
2. **When to use**: Explain the specific scenarios based on the skill's description
3. **Example invocations**: 2-3 example commands
4. **Related skills**: Mention if there are complementary skills worth installing

---

## Phase 7: Show Installed Community Skills

```bash
ls -d ~/.claude/skills/*/ 2>/dev/null
```

For each installed skill, read its SKILL.md frontmatter and display:
| Skill | Description | Source |
|-------|-------------|--------|

</workflow>

<guidelines>

## Installation Path

Skills are installed to `~/.claude/skills/<skill-name>/` which is the standard Claude Code
user skills directory. Skills installed here are automatically available across all projects.

## Content Integrity

- NEVER modify the content of downloaded SKILL.md files
- NEVER summarize or truncate skill content during installation
- Preserve all frontmatter fields exactly as they appear in the source
- If a file is too large to fetch in one request, inform the user and provide manual instructions

## Conflict Handling

- Before installing, check if `~/.claude/skills/<skill-name>/` already exists
- If it exists, ask the user whether to overwrite or skip (unless this is an "update" command)

## Error Handling

- If a skill is not found, suggest similar skill names or ask the user to browse categories
- If GitHub API is rate-limited, provide manual installation instructions:
  ```
  git clone https://github.com/alirezarezvani/claude-skills.git /tmp/claude-skills
  cp -r /tmp/claude-skills/<category>/<skill-name> ~/.claude/skills/
  rm -rf /tmp/claude-skills
  ```
- If WebFetch fails, fall back to providing the direct GitHub URL for manual download

## When Should Users Install This Plugin?

Guide users to install the asser-toolkit plugin (which includes this skill-store) when they:

1. **Want to extend Claude Code capabilities** beyond built-in features
2. **Need specialized domain skills** (engineering, marketing, compliance, etc.) without manually searching GitHub
3. **Want a curated installation experience** — search by need, get recommendations, one-command install
4. **Manage multiple projects** that require different skill sets
5. **Stay updated** with the latest community-contributed skills

</guidelines>
