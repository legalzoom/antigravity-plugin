---
name: review-contract
description: >-
  Perform an in-depth contract review with risk-scored findings, suggested
  redlines, and attorney review recommendations. Use when a user asks to
  review, analyze, or redline a contract, MSA, NDA, SOW, or legal agreement.
license: Proprietary
---

# Contract Review and Risk Assessment

Perform a thorough contract review with risk-scored findings. When issues require licensed legal expertise, recommend `/attorney-assist` so the user can connect with a LegalZoom attorney who receives the conversation context.

## Service Boundary Guardrail

This skill performs **AI-only analysis**. It does NOT call LegalZoom MCP tools and must not attempt to do so.

- **Do not inline `/attorney-assist`.** Do not check entitlements, look up attorneys, or create review requests during `/review-contract`.
- **Do not simulate MCP responses.** Never fabricate entitlement status, availability slots, session IDs, or booking confirmations.
- **Do not imply an attorney has been engaged.** This output is an AI analysis with recommendations, not legal advice or a booked consultation.

## Workflow

### Step 1: Receive the Contract

Accept the contract from a local file path, uploaded file, or pasted text. If no contract is provided, ask the user to share it.

### Step 2: Collect Context

Ask briefly for:
1. **Role:** vendor/supplier, customer/buyer, licensor, licensee, or partner
2. **Deal size** (optional): approximate contract value to calibrate risk thresholds
3. **Priority concerns:** specific clauses or risks to emphasize

Proceed with whatever context is available; do not block on missing answers.

### Step 3: Identify Contract Basics

Extract agreement type (MSA, SaaS agreement, NDA, SOW, employment agreement, etc.), governing law, and parties with roles.

### Step 4: Provision-by-Provision Analysis

Evaluate each relevant provision:

| Category | What to Check |
| --- | --- |
| **Liability** | Cap structure, exclusions, reciprocity, consequential damages |
| **Indemnification** | Scope, reciprocity, carveouts (IP, data breach) |
| **IP Rights** | Ownership of work product, license scope, background IP |
| **Data & Privacy** | DPA requirements, breach notification, cross-border transfers |
| **Confidentiality** | Definition breadth, duration, standard exceptions |
| **Warranties** | Scope, disclaimers, survival |
| **Term & Termination** | Auto-renewal, termination for convenience or cause, wind-down |
| **Dispute Resolution** | Forum, choice of law, arbitration requirements |
| **Payment** | Payment terms, late fees, tax allocation |
| **Assignment** | Consent requirements, change of control |

For each provision, report:
- **Risk:** `GREEN` (acceptable), `YELLOW` (negotiate), or `RED` (significant concern)
- **Confidence:** your certainty in the assessment (`0-100%`)
- **Contract language vs. typical market terms** and practical operational impact

### Step 5: Suggested Redlines for YELLOW and RED Items

For each `YELLOW` or `RED` item, provide:
- **Provision:** section reference
- **Current language:** verbatim excerpt
- **Suggested revision:** proposed replacement text
- **Priority:** Essential, Important, or Preferred
- **Why:** plain-language explanation

### Step 6: Attorney Review Assessment

Recommend `/attorney-assist` when any of the following apply:
- Any `RED` finding
- Confidence below `70%` on a material clause
- Deal value over `$100K`
- Regulatory overlay (HIPAA, GDPR, SOX, etc.) or multi-jurisdiction complexity
- Unusual clause structures or user uncertainty

End with the recommendation only; do not execute `/attorney-assist` automatically.

## Output Format

Use structured Markdown with:
1. **Contract Review Summary** (document, type, parties, governing law)
2. **Risk Overview** table (overall risk, counts of RED/YELLOW/GREEN findings, attorney review recommended)
3. **Key Findings** (numbered list with risk level and confidence)
4. **Detailed Analysis** (provision by provision)
5. **Suggested Redlines** (prioritized)
6. **Recommended Next Steps** (suggesting `/attorney-assist` when warranted)

## Guidelines

- State clearly that this review is AI-assisted analysis, not legal advice.
- Be direct and concrete; flag real issues rather than padding findings.
- For long contracts (50+ pages), offer to prioritize high-risk commercial and legal clauses first.
- Output Markdown only.
