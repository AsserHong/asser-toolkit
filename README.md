# asser-toolkit

AI productivity toolkit plugin for Claude Code. Hallucination detection, diagram generation, and a community skill store — all in one install.

## Installation

```bash
claude plugin install AsserHong/asser-toolkit
```

## Skills

### /self-check

Verify AI output for factual errors using MARCH-inspired information-asymmetric multi-agent checking.

**How it works:**
1. A **Proposer** agent decomposes AI output into atomic, verifiable claims
2. A **Checker** agent independently verifies each claim **without seeing the original output**
3. Information asymmetry prevents confirmation bias

**Usage:**
```
/self-check                     # Check last AI response
/self-check <text to verify>    # Check specific text
```

**Benchmark (3 test cases, 7 injected hallucinations):**

| Metric | Value |
|--------|-------|
| Precision | 100% |
| Recall | 100% |
| F1 Score | 1.00 |
| False Positives | 0 |

Based on: [MARCH: Multi-Agent Reinforced Self-Check for LLM Hallucination](https://arxiv.org/abs/2603.24579)

---

### /excalidraw-diagram-generator

Generate Excalidraw diagrams from natural language descriptions. Outputs `.excalidraw` JSON files that can be opened directly in Excalidraw.

**Supported diagram types:**
- Flowcharts, Relationship Diagrams, Mind Maps
- Architecture Diagrams, Data Flow Diagrams (DFD)
- Business Flow (Swimlane), Class Diagrams
- Sequence Diagrams, ER Diagrams

**Usage:**
```
/excalidraw-diagram-generator
"Create a flowchart for user registration"
"Draw the system architecture of a microservices app"
"Generate a mind map about machine learning concepts"
```

**Features:**
- Auto layout with consistent spacing and color scheme
- Optional icon library integration (AWS, GCP, etc.) via Python scripts
- Outputs standard `.excalidraw` format compatible with excalidraw.com and VS Code extension

---

### /skill-store

Browse, search, and install community skills from [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) — the largest open-source skill library with 233+ production-ready skills across 11+ domains.

**Usage:**
```
/skill-store                              # Browse skill categories interactively
/skill-store "CI/CD pipeline automation"  # Search by what you need
/skill-store list                         # List all categories
/skill-store list engineering             # List skills in a category
/skill-store install playwright-pro       # Install a specific skill
/skill-store installed                    # Show installed community skills
/skill-store update <skill-name>          # Update to latest version
```

**Available categories:**

| Category | Examples |
|----------|----------|
| Engineering | Architecture, Frontend, Backend, QA, DevOps, Security, AI/ML |
| Advanced Engineering | Agent Design, RAG, MCP Servers, CI/CD, Observability |
| Marketing | SEO, Content, Social Media, Email, Analytics |
| Product | Roadmaps, User Research, PRDs, Competitive Analysis |
| Project Management | Agile, Sprint Planning, Risk Management |
| Executive Advisory | CEO/CTO/CFO Strategic Frameworks |
| Regulatory & Quality | ISO, SOC, GDPR, FDA Compliance |
| Finance | Financial Modeling, Budgeting, Reporting |
| Business Growth | Sales, Partnerships, Growth Strategy |

**When to install this plugin:**
- You want to extend Claude Code with specialized domain skills without manually searching GitHub
- You need a curated "search by need, one-command install" experience for community skills
- You manage multiple projects that require different skill sets

## License

MIT
