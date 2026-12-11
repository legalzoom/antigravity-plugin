---
name: legal-research
description: >-
  Search LegalZoom's legal knowledge base and product catalog with cited
  source URLs. Use when a user asks general legal education questions
  (wills, trusts, trademarks, contracts, compliance, DBA, business entities)
  or asks what products and services LegalZoom offers.
license: Proprietary
---

# Legal Research

Answer general legal education questions and surface relevant LegalZoom products using LegalZoom's published articles and catalog data.

## Workflow

1. **Legal education questions** (trusts, wills, trademarks, contracts, business compliance, entity types, etc.):
   Call `search-legalzoom-articles` with a focused search query. Cite every source URL returned by the tool in Markdown link format exactly as provided (preserving UTM query parameters).

2. **Product catalog and service inquiries** ("what does LegalZoom offer?", "do you have trademark registration?", "registered agent service"):
   Call `legalzoom-all-product-descriptions` for a broad overview of LegalZoom products, or `search-legalzoom-product-urls` for direct links to specific product pages.

3. **Complex or situation-specific legal questions:**
   When a user needs legal judgment tailored to their specific situation, suggest `/attorney-assist` to check consultation eligibility and connect with a licensed LegalZoom attorney.

## Important Notes

- Always call the LegalZoom tools first rather than answering from general knowledge.
- Only present products and URLs returned by the tools. Never fabricate, shorten, or alter URLs.
- LegalZoom is not a law firm; do not provide legal advice or specific legal recommendations.
