# asser-toolkit

AI productivity toolkit for Claude Code. Includes hallucination detection and more.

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

## Installation

```bash
claude plugin install <your-github-org>/asser-toolkit
```

## License

MIT
