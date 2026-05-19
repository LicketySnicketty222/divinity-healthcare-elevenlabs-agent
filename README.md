# Divinity Healthcare Solutions — ElevenLabs AI Receptionist

Production-ready ElevenLabs Conversational AI agent for **Divinity Healthcare Solutions, Inc.** — a home healthcare staffing and healthcare education training agency in Norcross, GA.

## What This Repo Contains

| File | Purpose |
|---|---|
| `agent-system-prompt.md` | Copy-ready ElevenLabs system prompt — paste directly into ElevenLabs |
| `knowledge-base-template.md` | Knowledge base document to upload to ElevenLabs |
| `tools-spec.md` | Full specs for all 6 agent tools / webhooks |
| `deployment-notes.md` | Twilio and SIP deployment setup guide |
| `test-scenarios.md` | 12 test call scripts with expected behavior |
| `missing-info-checklist.md` | Everything still needed before production launch |
| `HANDOFF.md` | Current project state for handoff |

## Verified Business Info

| Field | Value |
|---|---|
| Business | Divinity Healthcare Solutions, Inc. |
| Address | 3295 River Exchange Drive, Suite 561, Norcross, GA 30093 |
| Phone | 470-669-2111 |
| Email | fwells.divinityhc@gmail.com |
| Website | www.divinityhealthcaresolutions.com |
| Book Online | www.divinityhealthcaresolutions.com/book-online |
| Facebook | facebook.com/divinityhealthcaresolutions |

## Quick Start

1. Complete all items in `missing-info-checklist.md`
2. Fill in placeholders in `knowledge-base-template.md`
3. Upload `knowledge-base-template.md` to ElevenLabs as a knowledge base source
4. Paste `agent-system-prompt.md` into ElevenLabs System Prompt field
5. Configure all 6 tools from `tools-spec.md`
6. Set up Twilio using `deployment-notes.md`
7. Run all 12 test scenarios from `test-scenarios.md`
8. Go live

## Agent Overview

- **Agent Name:** Divinity Healthcare Reception Assistant
- **Type:** AI receptionist / virtual front desk
- **Platform:** ElevenLabs Conversational AI
- **Telephony:** Twilio (recommended)
- **Language:** English
- **Voice:** Professional female — calm, warm, healthcare-appropriate
