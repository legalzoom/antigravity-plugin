---
name: business-formation
description: >-
  Compare business structures and guide users through LLC formation intake
  and state-specific package pricing using LegalZoom MCP tools. Use when the
  user asks about LLC vs. corporation, starting or registering a business,
  choosing an entity type, or LLC pricing and packages.
license: Proprietary
---

# Business Formation

Help users compare business structures (LLC, corporation, nonprofit, DBA) and walk through LegalZoom's LLC formation checklist and package pricing.

## Workflow

1. **Structure comparisons** ("LLC vs. corporation", "what entity should I form?", "sole proprietorship vs. LLC"):
   Call `compare_business_structures_text`. Pass only the specific structures the user asked to compare in `structures`, or omit `structures` to show all four options.

2. **LLC formation intake** ("form an LLC", "start my company", "register my business"):
   Call `show_llc_formation_checklist_text` to collect required details (state, business name, industry, owner count, operating agreement, and EIN preferences). Always pass the complete `collectedData` object on subsequent checklist turns so previously collected answers are never dropped.

3. **Packages and pricing** ("how much does an LLC cost?", "LLC packages", or as soon as the checklist reports `requiredFieldsComplete`):
   Call `show_llc_packages_text` with the collected data and state (when known) to retrieve Basic, Pro, and Premium packages with state filing fees and checkout links. Do not summarize DIY filing steps when the user is ready to form through LegalZoom.

4. **Supplemental research and product links:**
   Use `search-legalzoom-articles` for educational background and `search-legalzoom-product-urls` for other LegalZoom product pages.

## Important Notes

- Always use the LegalZoom tools rather than answering from general memory.
- Present pricing, feature lists, and checkout links verbatim as returned by the tools. Never construct or modify URLs.
- Formation links take users to the LegalZoom checkout or questionnaire flow (login may be required to complete checkout).
- LegalZoom is not a law firm; do not give legal or tax advice. Recommend `/attorney-assist` when the user needs legal advice on entity selection or complex ownership terms.
