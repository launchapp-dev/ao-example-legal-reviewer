# Legal Reviewer — Example Plan

## Overview

A contract review pipeline that ingests legal documents (contracts, NDAs, service agreements),
extracts key clauses, flags risks, checks compliance against configurable rules, suggests
redlines, and produces a structured summary memo. Demonstrates multi-agent legal review with
a manual approval gate before finalizing recommendations.

## Agents

| Agent | Model | Role |
|---|---|---|
| **intake-parser** | claude-haiku-4-5 | Reads the raw contract, extracts clauses, metadata, and structure into a structured JSON format |
| **compliance-analyst** | claude-sonnet-4-6 | Checks extracted clauses against compliance rules (GDPR, SOC2, industry-standard terms). Flags violations. |
| **risk-assessor** | claude-opus-4-6 | Evaluates commercial and legal risk: liability caps, indemnification, termination, IP assignment. Issues risk-level verdict (low/medium/high/critical). |
| **business-terms-reviewer** | claude-sonnet-4-6 | Reviews payment terms, SLAs, renewal clauses, exclusivity. Ensures business terms are favorable. |
| **redline-drafter** | claude-sonnet-4-6 | Synthesizes all review findings into specific redline suggestions with alternative language. |
| **memo-writer** | claude-haiku-4-5 | Produces the final executive summary memo with key findings, risk rating, and recommended actions. |

## Phase Pipeline

```
intake-parse
    ↓
┌───────────────────────────────────┐
│  Parallel Review (conceptually)   │
│  compliance-check                 │
│  risk-assessment  → verdict       │
│  business-review                  │
└───────────────────────────────────┘
    ↓
risk-decision (decision contract: risk level)
    ↓ (if critical → manual-escalation gate)
    ↓ (if low/medium/high → continue)
draft-redlines
    ↓
review-redlines (manual approval gate)
    ↓
write-memo
    ↓
finalize (command: assemble output files)
```

## Phases Detail

### 1. `intake-parse` (agent: intake-parser)
- Read contract from `input/` directory via filesystem MCP
- Extract: parties, effective date, term, governing law, all numbered clauses
- Output structured JSON to `workspace/parsed-contract.json`
- Output contract metadata to `workspace/metadata.json`

### 2. `compliance-check` (agent: compliance-analyst)
- Read parsed contract + compliance rules from `config/compliance-rules.yaml`
- Check each clause against rules (data protection, liability limits, IP ownership, etc.)
- Output `workspace/compliance-report.json` with findings

### 3. `risk-assessment` (agent: risk-assessor)
- Read parsed contract + compliance report
- Evaluate overall legal and commercial risk
- Uses sequential-thinking MCP for structured risk reasoning
- **Decision contract**: must issue verdict: `low`, `medium`, `high`, or `critical`
- Output `workspace/risk-report.json`

### 4. `business-review` (agent: business-terms-reviewer)
- Read parsed contract
- Evaluate payment terms, SLAs, auto-renewal, exclusivity, termination rights
- Output `workspace/business-review.json`

### 5. `risk-decision` (routing phase)
- Based on risk-assessment verdict:
  - `critical` → route to `manual-escalation` (human must intervene)
  - `low` / `medium` / `high` → route to `draft-redlines`

### 6. `manual-escalation` (manual gate)
- Pauses workflow for human review when risk is critical
- Presents the risk report and compliance findings
- Human decides: proceed with redlines, rework risk assessment, or abort

### 7. `draft-redlines` (agent: redline-drafter)
- Read all review outputs (compliance, risk, business)
- Draft specific redline suggestions with:
  - Original clause text
  - Proposed replacement language
  - Justification referencing the review findings
- Output `workspace/redlines.json`

### 8. `review-redlines` (manual gate)
- Human reviews proposed redlines before memo generation
- Can approve or send back for rework

### 9. `write-memo` (agent: memo-writer)
- Read all workspace artifacts
- Produce executive summary memo in `output/review-memo.md`
- Include: parties, key dates, risk rating, top findings, redline summary, recommended actions

### 10. `finalize` (command phase)
- Assemble all outputs into `output/` directory
- Copy final memo, redlines, and reports
- Generate a manifest file listing all deliverables

## Workflow Definition

```yaml
id: contract-review
phases:
  - intake-parse
  - compliance-check
  - risk-assessment:
      on_verdict:
        critical:
          target: manual-escalation
        low:
          target: draft-redlines
        medium:
          target: draft-redlines
        high:
          target: draft-redlines
  - manual-escalation
  - business-review
  - draft-redlines
  - review-redlines:
      on_verdict:
        rework:
          target: draft-redlines
        advance:
          target: write-memo
      max_rework_attempts: 2
  - write-memo
  - finalize
```

## MCP Servers

| Server | Package | Purpose |
|---|---|---|
| filesystem | @modelcontextprotocol/server-filesystem | Read contracts from input/, write workspace and output files |
| sequential-thinking | @modelcontextprotocol/server-sequential-thinking | Structured reasoning for risk assessment |

## Supporting Files

### Config
- `config/compliance-rules.yaml` — Configurable compliance rules (GDPR, SOC2, standard terms)

### Sample Data
- `input/sample-saas-agreement.md` — A realistic SaaS service agreement for demo purposes

### Templates
- `templates/memo-template.md` — Template for the executive summary memo

### Output
- `output/` — Directory for final deliverables (created by workflow)
- `workspace/` — Intermediate artifacts (parsed contract, reports, redlines)

## AO Features Demonstrated

1. **Multi-agent pipeline** — 6 specialized agents with different models
2. **Decision contracts** — Risk-level verdict routing (low/medium/high/critical)
3. **Manual approval gates** — Two gates: escalation for critical risk + redline approval
4. **Rework loops** — Redline drafting can be sent back for revision
5. **Filesystem MCP** — Read contracts, write structured outputs
6. **Sequential-thinking MCP** — Structured reasoning for complex risk analysis
7. **Command phases** — Shell command for output assembly
8. **Output contracts** — Structured JSON outputs between phases
9. **Multi-model routing** — Haiku for parsing/summarization, Sonnet for analysis, Opus for risk assessment

## README Outline

1. One-liner: "AI-powered contract review pipeline with multi-agent legal analysis"
2. What it does (paragraph)
3. Workflow diagram (ASCII)
4. Quick start: `cd examples/legal-reviewer && ao daemon start`
5. Agents table
6. How it works (phase-by-phase walkthrough)
7. Configuration (compliance rules)
8. AO features demonstrated
9. Requirements
