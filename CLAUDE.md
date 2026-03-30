# Legal Reviewer — Agent Context

## What This Project Does

This is a contract review pipeline that ingests legal documents, performs multi-agent analysis,
and produces a structured review package: compliance report, risk assessment, business terms
review, redline suggestions, and an executive summary memo.

## Directory Layout

```
legal-reviewer/
├── input/               # Place contract files here (.md, .txt, .pdf)
│   └── sample-saas-agreement.md
├── config/
│   └── compliance-rules.yaml    # Edit to customize compliance requirements
├── templates/
│   └── memo-template.md         # Template for the executive summary memo
├── workspace/           # Created by workflow — intermediate artifacts
│   ├── parsed-contract.json
│   ├── metadata.json
│   ├── compliance-report.json
│   ├── risk-report.json
│   ├── business-review.json
│   └── redlines.json
└── output/              # Created by workflow — final deliverables
    ├── review-memo.md
    ├── risk-report.json
    ├── compliance-report.json
    ├── business-review.json
    ├── redlines.json
    └── MANIFEST.md
```

## How to Review a Contract

1. Drop your contract file into `input/` (supports .md or .txt)
2. Run `ao daemon start` from this directory
3. The pipeline runs automatically; two manual gates will pause for human review:
   - **manual-escalation**: Only triggered for CRITICAL risk contracts
   - **review-redlines**: Always triggered — review and approve/rework the proposed redlines
4. Final output appears in `output/review-memo.md`

## Customizing Compliance Rules

Edit `config/compliance-rules.yaml` to match your organization's requirements.
Each rule has:
- `severity`: critical, high, medium, low
- `category`: data_protection, liability, ip, confidentiality, termination, etc.
- Required terms and check conditions

## Understanding the Risk Levels

| Level | Meaning | Action |
|---|---|---|
| **low** | Standard terms, no material concerns | Can approve with optional minor redlines |
| **medium** | Some unfavorable terms | Proceed to redlines, negotiate key points |
| **high** | Significant risk areas | Redlines required before signing |
| **critical** | Unacceptable risk | Manual escalation gate — legal counsel required |

## Agent Roles

- **intake-parser** (Haiku): Fast structural extraction of contract text
- **compliance-analyst** (Sonnet): Rule-based compliance checking
- **risk-assessor** (Opus): Deep legal risk evaluation with verdict
- **business-terms-reviewer** (Sonnet): Commercial terms assessment
- **redline-drafter** (Sonnet): Produces specific replacement language
- **memo-writer** (Haiku): Synthesizes findings into executive memo

## Notes for Agents

- Always read `workspace/parsed-contract.json` rather than the raw input file
- The compliance rules in `config/compliance-rules.yaml` are the source of truth for compliance checks
- Redlines must reference exact text from `parsed-contract.json` to be useful
- The memo audience is business leadership — avoid legal jargon
