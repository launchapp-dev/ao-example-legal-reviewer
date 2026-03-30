# Legal Reviewer

AI-powered contract review pipeline with multi-agent legal analysis, risk-level routing, and redline generation.

## What It Does

Drop a contract into `input/` and this pipeline runs six specialized AI agents to produce a complete review package:
parse the contract structure, check compliance against configurable rules, assess legal and commercial risk,
review business terms, draft specific redline suggestions, and write an executive summary memo.
Two manual gates let you approve redlines and handle critical-risk escalations before finalizing.

## Workflow

```
input/contract.md
      │
      ▼
┌─────────────────┐
│  intake-parse   │  Haiku — Extract clauses, parties, dates → workspace/parsed-contract.json
└────────┬────────┘
         │
    ┌────┴─────────────────────────────────────────┐
    │                                              │
    ▼                                              ▼
┌──────────────────┐                  ┌────────────────────────┐
│ compliance-check │  Sonnet           │    business-review     │  Sonnet
│ (rule-based)     │                  │  (payment, SLA, terms) │
└──────────────────┘                  └────────────────────────┘
         │                                              │
         └───────────────────┬──────────────────────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │  risk-assessment    │  Opus — Sequential thinking
                  │  verdict: low /     │         risk analysis
                  │  medium / high /    │
                  │  critical           │
                  └──────────┬──────────┘
                             │
              ┌──────────────┴──────────────┐
              │ risk-decision routing        │
              │                             │
         ─────┘critical                    low/medium/high─────┐
        │                                                       │
        ▼                                                       │
┌────────────────────┐                                         │
│ manual-escalation  │  MANUAL GATE — escalate to legal counsel │
│ (human: proceed /  │                                         │
│  rework / abort)   │                                         │
└──────────┬─────────┘                                         │
    proceed │                                                   │
            └───────────────────┬───────────────────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │    draft-redlines     │  Sonnet — Specific replacement language
                    └────────────┬──────────┘
                                 │
                    ┌────────────▼──────────┐
                    │   review-redlines     │  MANUAL GATE — approve or rework
                    │   (human: advance /   │  (max 2 rework attempts)
                    │    rework)            │
                    └────────────┬──────────┘
                           advance│
                                 ▼
                    ┌────────────────────────┐
                    │      write-memo        │  Haiku — Executive summary
                    └────────────┬───────────┘
                                 │
                    ┌────────────▼───────────┐
                    │       finalize         │  Command — Assemble output package
                    └────────────────────────┘
                                 │
                                 ▼
                         output/review-memo.md
                         output/redlines.json
                         output/MANIFEST.md
```

## Quick Start

```bash
# 1. Place your contract in the input directory
cp /path/to/your-contract.md examples/legal-reviewer/input/

# 2. Start the AO daemon from the example directory
cd examples/legal-reviewer
ao daemon start

# 3. The pipeline starts automatically
# Two manual gates will pause for your review:
#   - review-redlines (always)
#   - manual-escalation (only for CRITICAL risk contracts)

# 4. Final output
cat output/review-memo.md
```

A sample SaaS agreement is pre-loaded in `input/sample-saas-agreement.md` to demo the pipeline.

## Agents

| Agent | Model | Role |
|---|---|---|
| **intake-parser** | claude-haiku-4-5 | Reads raw contract, extracts all clauses and metadata into structured JSON |
| **compliance-analyst** | claude-sonnet-4-6 | Checks each clause against configurable compliance rules (GDPR, SOC2, liability, IP) |
| **risk-assessor** | claude-opus-4-6 | Evaluates legal and commercial risk across 8 risk areas; issues low/medium/high/critical verdict |
| **business-terms-reviewer** | claude-sonnet-4-6 | Reviews payment terms, SLAs, auto-renewal, exclusivity, termination rights |
| **redline-drafter** | claude-sonnet-4-6 | Drafts specific redlines with original text, proposed replacement, and justification |
| **memo-writer** | claude-haiku-4-5 | Produces executive summary memo for business leadership |

## AO Features Demonstrated

| Feature | Where |
|---|---|
| **Multi-agent pipeline** | 6 agents with different models and specializations |
| **Decision contracts** | `risk-assessment` issues `low/medium/high/critical` verdict |
| **Verdict-based routing** | `risk-decision` routes `critical` → escalation, others → redlines |
| **Manual approval gates** | `manual-escalation` (critical risk) + `review-redlines` (always) |
| **Rework loops** | `review-redlines` can send back to `draft-redlines` (max 2 attempts) |
| **Filesystem MCP** | Read contracts from `input/`, write JSON artifacts to `workspace/`, assemble `output/` |
| **Sequential-thinking MCP** | Structured step-by-step reasoning in `risk-assessment` |
| **Command phases** | `finalize` assembles output package with shell commands |
| **Multi-model routing** | Haiku (fast parse/memo), Sonnet (analysis), Opus (deep risk reasoning) |

## Configuration

### Compliance Rules

Edit `config/compliance-rules.yaml` to match your organization's requirements:

```yaml
rules:
  - id: DP-001
    name: GDPR Data Processing Agreement
    category: data_protection
    severity: critical
    description: |
      If personal data of EU residents is processed, a DPA must be present.
```

Rules cover: data protection, liability caps, IP ownership, confidentiality,
termination rights, dispute resolution, and indemnification.

### Risk Levels

| Level | Meaning | Pipeline Behavior |
|---|---|---|
| **low** | No material concerns | Proceeds directly to redline drafting |
| **medium** | Some unfavorable terms | Proceeds directly to redline drafting |
| **high** | Significant risk areas | Proceeds directly to redline drafting |
| **critical** | Unacceptable risk | Pauses at `manual-escalation` gate |

## Output Files

```
output/
├── review-memo.md          # Executive summary with findings and recommendations
├── redlines.json           # All proposed redlines with original/proposed language
├── risk-report.json        # Detailed risk assessment
├── compliance-report.json  # Clause-by-clause compliance findings
├── business-review.json    # Commercial terms assessment
└── MANIFEST.md             # Index of all deliverables
```

## Requirements

| Requirement | Details |
|---|---|
| **AO daemon** | `ao daemon start` |
| **Anthropic API key** | For Claude models (Haiku, Sonnet, Opus) |
| **Node.js** | For MCP servers |
| **MCP: filesystem** | `npm install -g @modelcontextprotocol/server-filesystem` |
| **MCP: sequential-thinking** | `npm install -g @modelcontextprotocol/server-sequential-thinking` |

## Supported Contract Formats

- Markdown (`.md`) — recommended for best parsing results
- Plain text (`.txt`)
- PDF (`.pdf`) — requires PDF extraction support in your AO installation

Place contract files in `input/` before starting the daemon.
