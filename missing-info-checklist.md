# Divinity Healthcare Solutions — Pre-Launch Missing Information Checklist

Share this with Divinity Healthcare Solutions staff and collect all items before going live.
Items marked [VERIFIED] are confirmed from the official website. All others require staff input.

---

## Business Information

- [x] Business name — Divinity Healthcare Solutions, Inc. [VERIFIED]
- [x] Main phone — 470-669-2111 [VERIFIED]
- [x] Business address — 3295 River Exchange Drive, Suite 561, Norcross, GA 30093 [VERIFIED]
- [x] Contact email — fwells.divinityhc@gmail.com [VERIFIED]
- [x] Website — www.divinityhealthcaresolutions.com [VERIFIED]
- [x] Book online URL — www.divinityhealthcaresolutions.com/book-online [VERIFIED]
- [ ] **Business hours** — NOT PUBLISHED on website. Confirm Mon–Sun hours.
- [ ] **After-hours process** — What should the agent say or do when office is closed?
- [ ] **Holiday closures** — Any regular holiday closures to note?

---

## Services and Scheduling

- [x] Core services confirmed [VERIFIED] — home healthcare staffing, private duty nursing, nurse consultation, medication assistance training, CPR, CNA, CMA, phlebotomy, EKG, medical assistant training
- [x] Discovery Call confirmed — free, 1 hour [VERIFIED]
- [x] CMA course pricing confirmed — $399 (registration $50) [VERIFIED]
- [ ] **Current course schedule** — CMA course was marked "Ended" at time of build. What courses are actively enrolling and on what dates?
- [ ] **Cancellation policy** — How far in advance must a caller cancel? Is there a fee?
- [ ] **Rescheduling policy** — What is the process and timeline for rescheduling?
- [ ] **Calendar / scheduling system** — Wix booking was detected. Confirm if ElevenLabs should connect directly or if a middleware layer (Zapier, Make, or custom webhook) is needed.

---

## Financial and Insurance

- [ ] **Insurance accepted** — Does the business accept insurance for home healthcare services? Which plans?
- [ ] **Payment methods** — Credit card, ACH, check, HSA? Confirm all accepted methods.
- [ ] **Sliding scale or assistance programs** — Are any available?

---

## Communication Tools

- [ ] **Approved SMS message templates** — At minimum 2–3 templates needed for: discovery call confirmation, general info, and course info. Must be reviewed and approved before use.
- [ ] **Approved email message templates** — At minimum 2–3 templates needed. Must be reviewed and approved before use.
- [ ] **Email sending service** — Confirm which platform will send outbound emails: SendGrid, Mailgun, Gmail SMTP, or other. fwells.divinityhc@gmail.com should not be the production sending address.
- [ ] **SMS platform** — Confirm Twilio or alternative for outbound texts.

---

## Escalation and Staffing

- [ ] **Human transfer number** — What number should the agent transfer urgent calls to?
- [ ] **After-hours escalation path** — Should urgent after-hours calls go to voicemail, a backup number, or an on-call person?
- [ ] **Staff names and roles** — First names and titles only for the knowledge base (e.g., "Dr. [Name], Medical Director"). No clinical credentials needed.

---

## Legal and Compliance

- [ ] **Privacy policy** — Not found on website. A caller-facing summary is needed for the knowledge base.
- [ ] **HIPAA applicability review** — This business operates in home healthcare and medical training. Confirm HIPAA obligations and ensure all logging, SMS, and email tools used by the agent are compliant before launch.
- [ ] **Call recording decision** — Will calls be recorded? Georgia is a one-party consent state; only one party needs to consent. If recording, add a disclosure to the agent's first message.
- [ ] **Call recording consent language** — If recording: "This call may be recorded for quality and training purposes."
- [ ] **TCPA compliance for outbound calls** — Confirm callers have consented to receive calls and texts before the agent places outbound calls or sends SMS.
- [ ] **State-specific healthcare communication requirements** — Confirm with legal counsel whether any Georgia-specific rules apply to AI agent calls on behalf of a healthcare organization.

---

## Content and Knowledge Base

- [ ] **Verified FAQ list** — Collect and confirm answers to the most common caller questions. See knowledge-base-template.md for suggested questions.
- [ ] **Emergency disclaimer reviewed** — Confirm the 911 redirect language is approved by clinical or legal leadership.
- [ ] **All knowledge base content signed off** — Designate a staff member to review and approve knowledge-base-template.md before uploading to ElevenLabs.

---

## Final Go/No-Go

The agent must NOT go live until every item above is resolved. Any remaining placeholder [ ] in agent-system-prompt.md or knowledge-base-template.md is a launch blocker.

To find all remaining placeholders: search for "[" in both files.

Sign-off required from:
- [ ] Business owner or operations lead
- [ ] Legal / compliance review
- [ ] QA: all 12 test scenarios passed (see test-scenarios.md)
