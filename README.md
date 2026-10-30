# Divinity Healthcare Solutions — ElevenLabs AI Receptionist

An AI phone receptionist designed for **Divinity Healthcare Solutions, Inc.**, a home healthcare staffing and training agency in Norcross, GA, built on ElevenLabs Conversational AI.

**Status:** design complete and ready to configure. The agent prompt, knowledge base, six tool specs, Twilio deployment plan, and 12 test scenarios are finished; the items in `missing-info-checklist.md` must be filled in before it takes live calls.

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
