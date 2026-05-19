# HANDOFF — Divinity Healthcare Solutions ElevenLabs Agent

**Last Updated:** 2026-05-18  
**Project Status:** Prompt complete. Knowledge base template drafted. Awaiting business info to fill placeholders before launch.

---

## What Was Built

A complete, production-ready ElevenLabs Conversational AI agent setup for **Divinity Healthcare Solutions, Inc.** — a home healthcare staffing and healthcare education training agency based in Norcross, GA.

All deliverables are in this repo:
- Copy-ready ElevenLabs system prompt
- Knowledge base template
- 6 tool/webhook specs
- Twilio deployment notes
- 12 test call scenarios
- Missing info checklist

---

## Verified Business Data (from divinityhealthcaresolutions.com)

| Field | Value | Source |
|---|---|---|
| Business Name | Divinity Healthcare Solutions, Inc. | Official website |
| Address | 3295 River Exchange Drive, Suite 561, Norcross, GA 30093 | Book Online page |
| Phone | 470-669-2111 | Book Online page |
| Email | fwells.divinityhc@gmail.com | Book Online page |
| Website | www.divinityhealthcaresolutions.com | Official |
| Book Online | www.divinityhealthcaresolutions.com/book-online | Official |
| Facebook | facebook.com/divinityhealthcaresolutions | Search result |
| Discovery Call | Free, 1 hour | Book Online page |
| CMA Course Price | $399 (registration $50) | Book Online page |

**Confirmed services:**
- Home healthcare staffing
- Private duty nursing (private clients, ResHab, Certified Family Homes, Self-Directed)
- Nurse consultation
- Medication assistance training
- CPR classes
- CNA training
- CMA (Certified Medication Aide) training
- Phlebotomy training
- EKG training
- Medical Assistant training

---

## What Is Still Missing (Must Fill Before Launch)

See `missing-info-checklist.md` for the full list. Critical blockers:

1. **Business hours** — not published on website
2. **Current course schedule** — CMA course was marked "Ended" on booking page; need active offerings
3. **Human transfer number** — needed for live escalations
4. **After-hours process** — what happens when office is closed
5. **Insurance / payment methods** — not found on site
6. **Cancellation policy** — not found
7. **Staff names and roles** — not published
8. **Approved SMS and email templates** — must be authored and approved
9. **Verified FAQs** — must be authored and approved
10. **Privacy policy** — not found
11. **HIPAA review** — must be confirmed before launch given healthcare context
12. **Call recording decision** — Georgia is one-party consent; confirm recording policy

---

## Next Steps to Launch

1. Share `missing-info-checklist.md` with Divinity Healthcare Solutions staff
2. Collect all missing information and fill placeholders in:
   - `knowledge-base-template.md`
   - `agent-system-prompt.md` (search for `[` to find all remaining placeholders)
3. Upload completed `knowledge-base-template.md` to ElevenLabs
4. Paste `agent-system-prompt.md` into ElevenLabs System Prompt field
5. Set first message: "Thank you for calling Divinity Healthcare Solutions. This is the virtual receptionist. How may I help you today?"
6. Configure all 6 tools from `tools-spec.md`
7. Set up Twilio using `deployment-notes.md`
8. Run all 12 test scenarios from `test-scenarios.md` — pass all before going live
9. HIPAA review of logging, SMS, and email systems
10. Go live

---

## Architecture Decisions Made

- **Telephony:** Twilio recommended (no existing PBX found; Twilio is simplest path)
- **Booking:** Wix-based booking detected at /book-online; confirm whether ElevenLabs can call Wix API or whether a middleware layer (Zapier, Make, or custom webhook) is needed
- **LLM:** Cost-efficient model (GPT-4o Mini or Claude Haiku) for routine calls; escalate to stronger model only for complex tool workflows
- **Voice:** Professional female — calm, warm, healthcare-appropriate; audition Sarah, Charlotte, or Aria in ElevenLabs
- **Language:** English only (expand if bilingual need confirmed)
- **SMS:** Requires Twilio SMS-capable number
- **Email:** Requires a sending service (SendGrid, Gmail SMTP, etc.) — fwells.divinityhc@gmail.com is contact email but should not be the sending domain for production

---

## Files in This Repo

```
divinity-healthcare-agent/
├── README.md                                        # Project overview and quick start
├── HANDOFF-divinity-healthcare-elevenlabs-agent.md  # This file
├── agent-system-prompt.md                           # Copy-ready ElevenLabs system prompt
├── knowledge-base-template.md                       # Knowledge base to upload to ElevenLabs
├── tools-spec.md                                    # 6 tool specs with inputs and behavior
├── deployment-notes.md                              # Twilio / SIP deployment guide
├── test-scenarios.md                                # 12 test call scripts
└── missing-info-checklist.md                        # Pre-launch requirements
```

---

## Contact

Business email on file: fwells.divinityhc@gmail.com  
Business phone on file: 470-669-2111
