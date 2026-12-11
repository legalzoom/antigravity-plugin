# LegalZoom

AI-powered legal assistance for Antigravity: review contracts, research legal topics, compare business structures, explore LLC formation packages, and connect with licensed LegalZoom attorneys.

> **Disclaimer:** LegalZoom is not a law firm and does not provide legal advice. AI-generated analysis is for informational purposes only and should be reviewed by a qualified attorney before you rely on it for legal decisions.

## Skills

| Skill | Description |
| --- | --- |
| `/review-contract` | Provision-by-provision contract review with risk-scored findings, suggested redlines, and attorney review triggers |
| `/attorney-assist` | Check Business Attorney Plan entitlements, browse attorney availability, upload documents, and request attorney review |
| `/business-formation` | Compare business structures (LLC, corporation, nonprofit, DBA), walk through LLC formation intake, and view state-specific package pricing |
| `/legal-research` | Search LegalZoom legal education articles and product information with source citations |

## Bundled MCP Server

This plugin connects to LegalZoom's hosted Streamable HTTP MCP server (`https://www.legalzoom.com/mcp/antigravity/v1`) using OAuth 2.0 with PKCE.

Included tool groups:
- **Knowledge:** legal article search, product URL lookup, and product catalog descriptions
- **Business formation:** business structure comparison, LLC formation checklist, and LLC package pricing
- **Attorney assist:** entitlement checks, Business Attorney Plan checkout, consultation topics, valid states, attorney availability and profiles, document upload, and attorney review requests

## Prerequisites

- A LegalZoom account (you will be prompted to sign in via browser OAuth when the MCP server connects)
- An active LegalZoom Business Attorney Plan to book attorney consultations (the plugin can provide a checkout link if you do not yet have a plan)

## Local Validation and Install

```bash
agy plugin validate --strict ./legalzoom-antigravity-plugin
agy plugin install ./legalzoom-antigravity-plugin
agy plugin list
```

## Troubleshooting

- **Authentication errors (`401` / `403`):** Open **Customizations > Installed > LegalZoom > MCP** in the Antigravity App (or run `/mcp` in the Antigravity CLI) and re-authenticate the LegalZoom server.
- **Support:** Visit [legalzoom.com/contact](https://www.legalzoom.com/contact) for account and plan assistance.
