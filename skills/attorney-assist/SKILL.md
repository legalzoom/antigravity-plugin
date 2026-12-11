---
name: attorney-assist
description: >-
  Connect the user with a licensed LegalZoom attorney for legal consultation
  or document review using LegalZoom MCP tools. Use when the user asks to
  speak with an attorney, needs legal advice, or wants an attorney to review
  a contract or business matter.
license: Proprietary
---

# Attorney Assist

Connect the user with a licensed LegalZoom attorney through LegalZoom's MCP server so the attorney receives the conversation context and any uploaded documents.

## Critical Guardrails

**Never simulate, fabricate, or approximate LegalZoom service interactions.** Every step requires live MCP tool calls.

If any tool call fails:
1. Stop the workflow at the point of failure.
2. Never invent entitlement results, practice areas, states, availability slots, attorney profiles, or booking confirmations.
3. Report the error honestly:
   - **`401` / `403` (auth error):** Do not retry. Ask the user to sign in or reconnect the LegalZoom MCP server in Antigravity (**Customizations > Installed > LegalZoom > MCP** or `/mcp` in the CLI), or visit [legalzoom.com](https://www.legalzoom.com).
   - **`400` (validation error):** Inspect the error details and correct the parameters before retrying.
   - **`404` on availability:** Try a different consultation topic from `get_consultation_topics` if no attorneys match the initial topic.
   - **`503` / `504` (transient failure):** Wait briefly and retry once; if it still fails, suggest trying again later or visiting [legalzoom.com](https://www.legalzoom.com).

## Workflow

### Step 1: Check Entitlements First

Always start by calling `check_attorney_consultation_entitlements` (no required arguments).

- **If not entitled:** Explain clearly that attorney consultations require a LegalZoom Business Attorney Plan and immediately call `add_bap_to_cart` (pass `workspaceId` from `aiGuidance.workspaceIdForPurchase` if returned; otherwise omit `workspaceId` so a business workspace is resolved automatically). Share the exact checkout URL returned by the tool without modifying it. Do not call `add_bap_to_cart` for tax or 501(c)(3) nonprofit matters or when the user is already entitled.
- **If entitled:** Proceed to Step 2 using `aiGuidance.workspaceIdForEscalation`.

### Step 2: Gather Matter Details, Topics, and Jurisdiction

1. Call `get_consultation_topics` to retrieve valid practice areas (`conversationTopics` for async messages; `consultationTopics` for scheduled phone calls).
2. Call `get_valid_locations` to confirm the two-letter US state code where the legal matter applies (not necessarily where the user lives).
3. Ask the user what specific question or concern they want the attorney to address, whether they prefer an **async message** (`contactMethod="async_chat"`) or a **scheduled phone call** (`contactMethod="scheduled_call"`), and whether they have documents for the attorney to review.

### Step 3: Optional Document Upload

If the user has documents to include before submitting the request, call `upload_document` to generate a secure browser upload link and wait for the user to finish uploading so the returned `lzfile` reference can be passed to `request_attorney_review`. If the request already exists and the user needs to add a document later, use `attach_document_to_attorney_review` only when supported by the workflow.

### Step 4: Match Attorney (Scheduled Calls Only) and Submit Review

- **For async messaging (`contactMethod="async_chat"`):** Do not call `get_attorney_availability` or ask for a phone number or appointment time. Call `request_attorney_review` with the confirmed workspace, topic, state, question/summary, and any `lzFiles`.
- **For scheduled phone calls (`contactMethod="scheduled_call"`):** Call `get_attorney_availability` first. If the user wants more background on a listed attorney, call `get_attorney_info`. Once the user picks a slot and provides required contact details, call `request_attorney_review`.

## Important Notes

- LegalZoom is not a law firm; do not give legal advice or guarantee outcomes.
- Present only facts returned by the tools (attorney details, slots, URLs, plan pricing).
- Respect Business Attorney Plan exclusions (such as tax advice, litigation/disputes, arbitration, international non-US law, and contract negotiation/drafting outside plan scope) and set expectations upfront when applicable.
- Never construct or modify LegalZoom URLs; present tool-returned links verbatim.
