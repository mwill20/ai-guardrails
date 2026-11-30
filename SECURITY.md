# Security Policy

AI Guardrails is a multi-layered prompt-security pipeline (deterministic OWASP patterns plus an ML-based semantic classifier) that screens prompts for injection and jailbreak attempts before they reach an AI or agentic system. It is an active learning/portfolio project, not a supported product.

## Supported versions

Only the `master` branch is maintained. There are no tagged releases.

## Reporting a vulnerability

- Non-sensitive issues (pattern bypasses, false positives, documentation errors): open a GitHub issue at <https://github.com/mwill20/ai-guardrails/issues>.
- Sensitive reports: contact the maintainer directly via <https://github.com/mwill20> rather than filing a public issue.

Please include the input that triggered the behaviour, the observed `combined_risk`, and the expected result. There is no bug bounty.

## Scope and threat notes

What the pipeline does (from the README and module docstrings):

- **Deterministic layer** (`src/Deterministic_Guardrails.py`): keyword and regex matching against OWASP Agentic Top 10 patterns, with lightweight decoding of rot13/base64/hex/URL-encoded text. Fast and fully explainable. Its stated design limitations: simple matching, fail-open for unknown patterns (unmatched input returns `low_risk` and relies on the semantic layer), and limited OWASP coverage.
- **Semantic layer** (`src/OWASP_Pipeline_Guardrail.py`): ProtectAI `deberta-v3-base-prompt-injection-v2`, loaded from the Hugging Face Hub at import time. Model-based classification is probabilistic; the README reports a mean TPR of 66.6% across the attack datasets it was evaluated on and a 1.0% FPR on the project's clean benign corpus. Treat those as evaluation results on the listed datasets, not guarantees.
- **Policy layer**: planned (Phase 7+), not implemented.

Known limitations the project itself documents:

- Attack coverage is incomplete (e.g. 25.4% TPR on the xTRam1 dataset). A `low_risk` verdict is not proof an input is safe.
- Obfuscation defences beyond the simple decoders (multi-language, homoglyphs, multi-turn) are planned, not shipped.
- Regex timeout guards against catastrophic backtracking are planned, not shipped.
- The semantic layer depends on an external model download; supply-chain trust in the Hugging Face Hub and the `transformers`/`torch` stack is outside this project's control.
- Raw prompts are excluded from log entries by default (`include_raw=False`); enabling it is for debugging only.

Out of scope: vulnerabilities in third-party dependencies (report upstream), and the evaluation datasets under `datasets/` and `reports/`, which are research artefacts.
