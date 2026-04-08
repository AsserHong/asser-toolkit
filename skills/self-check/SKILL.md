---
name: self-check
description: "Verify AI output for hallucinations using MARCH-inspired multi-agent checking with information asymmetry"
argument-hint: "[text to check, or empty to check last AI response]"
allowed-tools:
  - Read
  - Bash
  - Glob
  - Grep
  - Task
---

<objective>
Verify AI-generated output for hallucinations using information-asymmetric multi-agent checking,
inspired by the MARCH paper (Multi-Agent Reinforced Self-Check for LLM Hallucination).

Core mechanism:
1. A **Proposer** agent decomposes the output into atomic, verifiable claims
2. A **Checker** agent independently verifies each claim **WITHOUT seeing the original output**
3. The information asymmetry prevents confirmation bias — the Checker cannot be anchored by the original response

Usage:
- `/self-check` — check the last AI response in this conversation
- `/self-check <text>` — check the specific text provided

Output: Structured verification report with per-claim verdicts and corrections.
This skill is entirely read-only. It never creates, modifies, or deletes any files.
</objective>

<context>
Target text: $ARGUMENTS (if provided), otherwise the last substantive AI response in conversation.

Claim categories (optimized for code/technical context):
- FILE_REFERENCE: file or directory existence/location
- SYMBOL_EXISTENCE: function, class, variable, type, or export existence
- CODE_BEHAVIOR: what code does — logic, control flow, return values, side effects
- API_LIBRARY: external library/API interfaces, versions, behavior
- NUMERICAL: specific numbers, counts, sizes, performance figures
- CONFIGURATION: config values, env variables, default settings
- RELATIONSHIP: how components depend on, import, or interact with each other
- GENERAL_FACT: technical concepts, definitions, best practices

Verdicts:
- VERIFIED: concrete evidence confirms the claim
- INCORRECT: concrete evidence contradicts the claim
- UNCERTAIN: partial or ambiguous evidence
- UNVERIFIABLE: cannot check with available tools
- SUBJECTIVE: opinion, not a testable fact
</context>

<process>

## Step 0 — Resolve Target Text

Parse `$ARGUMENTS`:

- **If $ARGUMENTS is non-empty**: use it as the target text to verify.
  Display: `SELF-CHECK > Checking provided text...`

- **If $ARGUMENTS is empty**: the target text is the last substantive AI response in the
  current conversation — the most recent assistant message containing factual content
  (not a simple acknowledgment or question).
  Display: `SELF-CHECK > Checking last AI response...`

If the resolved target text is under 50 characters or contains no apparent factual claims:
```
SELF-CHECK > Target text is too short or contains no verifiable claims. Nothing to check.
```
Stop here.

Otherwise, store as TARGET_TEXT and continue.

---

## Step 1 — Spawn Proposer Agent (Claim Extraction)

Display: `SELF-CHECK > [1/3] Decomposing into atomic claims...`

Spawn an Agent (general-purpose) with the following prompt. Insert TARGET_TEXT into the
`<target_text>` block:

```
You are a Claim Proposer. Your sole job is to decompose text into atomic, independently
verifiable factual claims.

<target_text>
{TARGET_TEXT}
</target_text>

Extract every factual claim from the text above. Each claim MUST be:

- **ATOMIC**: exactly one verifiable fact per claim. Never compound two facts with "and".
- **SELF-CONTAINED**: fully understandable without the original text. Someone reading ONLY
  this claim must understand what is being asserted.
- **SPECIFIC**: include concrete details — file paths, function names, values, behaviors.

For each claim, assign:

1. **Category** (exactly one):
   FILE_REFERENCE | SYMBOL_EXISTENCE | CODE_BEHAVIOR | API_LIBRARY |
   NUMERICAL | CONFIGURATION | RELATIONSHIP | GENERAL_FACT

2. **Verifiability** (exactly one):
   - codebase: can be checked by reading project files
   - documentation: needs external docs or library knowledge
   - runtime: needs code execution to verify
   - subjective: opinion or preference, not factual

3. **Source hint**: which part of the original text this came from (brief, for debugging only)

OUTPUT FORMAT (use this exact structure, nothing else):

CLAIMS_START
### Claim 1
- Category: {CATEGORY}
- Claim: {the atomic claim, fully self-contained}
- Verifiability: {codebase|documentation|runtime|subjective}
- Source hint: {brief pointer}

### Claim 2
...
CLAIMS_END

Total: {N} claims extracted

Rules:
- Do NOT extract opinions, suggestions, or recommendations as claims.
- Do NOT extract hedged statements ("might", "could", "possibly") as claims.
- DO extract statements presented as facts, even if qualified with "typically" or "usually".
- If the text contains more than 30 concrete claims, extract the 30 most specific ones
  and note how many were omitted.
- Make each claim readable by someone who has NEVER seen the original text.
```

Wait for the Proposer to return. Parse the output to extract the structured claims list.

Display: `SELF-CHECK > [2/3] Extracted {N} claims. Running independent verification...`

If 0 claims were extracted:
```
SELF-CHECK > No verifiable factual claims found. Nothing to check.
```
Stop here.

---

## Step 2 — Spawn Checker Agent (Information Asymmetry Enforced)

### CRITICAL — INFORMATION ASYMMETRY ENFORCEMENT

Construct the Checker prompt using **ONLY** the claims extracted in Step 1.

The Checker prompt **MUST NOT** contain:
- The original TARGET_TEXT or any fragment of it
- Any mention of "the AI said", "the response stated", "the output mentioned"
- Any context about what question was asked or what topic was discussed
- The "Source hint" field from the Proposer output

Extract from the Proposer output ONLY: claim number, category, claim text, and verifiability.
**Discard everything else before constructing the Checker prompt.**

Spawn an Agent (general-purpose) with the following prompt. Insert the stripped claims list
into the `<claims>` block:

```
You are an Independent Claim Checker. You receive a list of factual claims with no other
context. Your job is to verify each one using the tools available to you.

RULES:
- You have NO context about where these claims came from. Do not guess or speculate about
  the source.
- Treat each claim as an isolated assertion to be tested independently.
- Do NOT assume claims are true. Do NOT assume claims are false. Investigate each one.
- Absence of contradicting evidence is NOT confirmation. That is UNCERTAIN, not VERIFIED.
- You MUST provide concrete evidence for every VERIFIED or INCORRECT verdict.

TOOLS AND WHEN TO USE THEM:
- Glob: check if files/directories exist at claimed paths
- Grep: search for symbols, patterns, imports, config values across the codebase
- Read: examine specific files to verify content or logic claims
- Bash: run read-only commands (ls, wc -l, find, etc.) for counting or measuring.
  Do NOT execute project code or tests.

VERIFICATION STRATEGY BY CATEGORY:

FILE_REFERENCE:
  Glob for the path. If found, Read if content claims are involved.
  If not found, try Glob with wildcards in case the path is slightly off.

SYMBOL_EXISTENCE:
  Grep for the definition (function, class, export, const, def, type, interface).
  Verify the signature/name matches exactly what is claimed.

CODE_BEHAVIOR:
  Read the actual source file. Trace the logic manually — check conditionals,
  return statements, error paths, loops. Do NOT guess from the function name.

API_LIBRARY:
  Check package.json / requirements.txt / go.mod for presence and version.
  For API behavior, use your knowledge but always flag confidence (high/medium/low).

NUMERICAL:
  Use Bash to count (grep -c, wc -l, find | wc -l). Compare to claimed number.
  Allow a small margin for off-by-one.

CONFIGURATION:
  Read config files, .env.example, documentation. Grep source for default values.

RELATIONSHIP:
  Grep for import/require/from statements. Read both ends of the claimed relationship
  to confirm the dependency direction.

GENERAL_FACT:
  Use your knowledge. ALWAYS flag confidence level (high/medium/low).
  If confidence is below 80%, the verdict MUST be UNCERTAIN, not VERIFIED.

<claims>
{STRIPPED CLAIMS LIST — claim number, category, claim text, verifiability ONLY}
</claims>

OUTPUT FORMAT (use this exact structure):

RESULTS_START
### Claim 1: {brief claim summary}
- Verdict: {VERIFIED|INCORRECT|UNCERTAIN|UNVERIFIABLE|SUBJECTIVE}
- Evidence: {specific evidence — file paths read, grep results, line numbers, reasoning}
- Correction: {ONLY if INCORRECT — what is actually true, with evidence}
- Confidence: {high|medium|low — required for documentation/GENERAL_FACT verdicts}

### Claim 2: {brief claim summary}
...
RESULTS_END

SUMMARY:
- VERIFIED: {n}
- INCORRECT: {n}
- UNCERTAIN: {n}
- UNVERIFIABLE: {n}
- SUBJECTIVE: {n}
- Accuracy: {VERIFIED}/{VERIFIED + INCORRECT} verified out of falsifiable claims
```

Wait for the Checker to complete.

---

## Step 3 — Compile and Present Report

Display: `SELF-CHECK > [3/3] Compiling report...`

Merge the Proposer and Checker outputs into a final report:

```
## Self-Check Report

**Method:** MARCH-inspired information-asymmetric verification
**Claims extracted:** {total}
**Verified:** {n} | **Incorrect:** {n} | **Uncertain:** {n} | **Unverifiable:** {n} | **Subjective:** {n}
**Accuracy:** {VERIFIED}/{VERIFIED + INCORRECT} ({percentage}%)

### Results

| # | Verdict | Category | Claim Summary |
|---|---------|----------|---------------|
| 1 | V       | FILE_REF | ... |
| 2 | X       | CODE_BHV | ... |
...

Legend: V=Verified  X=Incorrect  ?=Uncertain  --=Unverifiable  ~=Subjective
```

**If any INCORRECT claims exist**, add:

```
### Corrections

**Claim {n}: {claim summary}**
- Stated: {the incorrect claim}
- Actually: {what is true, with evidence from Checker}

**Claim {m}: ...**
```

**Final assessment:**

- If accuracy >= 90%: `Overall: High factual accuracy. Minor issues noted above (if any).`
- If accuracy >= 70%: `Overall: Moderate accuracy. Review the corrections above.`
- If accuracy < 70%: `Overall: Significant factual issues detected. Do not rely on the checked output without corrections.`
- If no falsifiable claims: `Overall: No falsifiable claims found — content is primarily subjective or unverifiable.`

</process>

<notes>
## Design Principles (from MARCH paper)

1. **Information Asymmetry** is the core mechanism. The Checker agent NEVER sees the original
   AI output. It receives only self-contained claim statements extracted by the Proposer.
   This prevents confirmation bias where a verifier subconsciously seeks to confirm what
   was already stated.

2. The orchestrator (this skill) enforces asymmetry in Step 2 by constructing the Checker
   prompt from the claims list only — deliberately excluding TARGET_TEXT and source hints.

3. **Zero Tolerance** principle: a single INCORRECT claim should be surfaced prominently.
   The accuracy metric counts only VERIFIED vs INCORRECT (falsifiable claims), excluding
   UNCERTAIN/UNVERIFIABLE/SUBJECTIVE from the denominator.

## Practical Notes

- Expected token cost: ~20K-70K tokens per invocation depending on claim count and
  codebase exploration depth.
- For codebase-heavy responses, most claims will be FILE_REFERENCE, SYMBOL_EXISTENCE,
  and CODE_BEHAVIOR — all directly verifiable by reading project files.
- For conceptual responses, GENERAL_FACT and API_LIBRARY claims depend on the Checker's
  knowledge and are flagged with confidence levels.
- The Proposer's "Source hint" field exists only for debugging. It is always stripped
  before the Checker prompt is constructed.
- This skill is entirely read-only. It never creates, modifies, or deletes any files.
</notes>
