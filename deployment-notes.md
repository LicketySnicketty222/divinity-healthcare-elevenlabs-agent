# Divinity Healthcare Solutions — Twilio / SIP Deployment Notes

## Which to Use

**Use Twilio** — No existing PBX or VoIP system was found for Divinity Healthcare Solutions.
Twilio is the simplest path for a new dedicated inbound/outbound number connected directly to ElevenLabs.

**Use SIP Trunking** only if Divinity Healthcare Solutions already has a PBX or hosted VoIP system
(e.g., RingCentral, 8x8, Vonage) and wants to route calls through it to the AI agent.

---

## Twilio Setup Steps

1. Create a Twilio account at twilio.com.
2. Provision a phone number in the 470 or 404 area code to match the existing Georgia presence.
3. Enable the number for Voice and SMS.
4. In ElevenLabs, go to Agent Settings > Phone Numbers.
5. Click "Add Phone Number" and select Twilio.
6. Enter Twilio Account SID and Auth Token.
7. Select the provisioned number.
8. ElevenLabs will provide an inbound webhook URL — paste it into the Twilio number's Voice Configuration as the "A call comes in" webhook (HTTP POST).
9. Set outbound caller ID to display 470-669-2111 or the new Twilio number (confirm preference with business).

---

## SIP Trunking Setup Steps (if applicable)

1. In ElevenLabs, enable SIP Trunking and copy the provided SIP URI endpoint.
2. In the existing PBX or hosted phone system, create a new SIP trunk.
3. Point the trunk at the ElevenLabs SIP URI.
4. Route the desired inbound numbers to the AI agent via this trunk.
5. Test two-way audio, DTMF, and call transfer before going live.

---

## Pre-Launch Configuration Checklist

| Item | Notes | Done |
|---|---|---|
| Inbound call routing active | Route main number to ElevenLabs agent | |
| Outbound caller ID set | Display 470-669-2111 or new Twilio number | |
| Business hours call routing | Route to agent during hours | |
| After-hours routing | Route to after-hours message or voicemail | |
| Fallback human transfer number | [HUMAN TRANSFER NUMBER NEEDED] | |
| SMS-enabled Twilio number | Required for send_sms tool | |
| Webhook endpoints for all 6 tools | Point each tool to backend middleware | |
| Booking / calendar integration | Wix API or Make/Zapier layer for book_appointment_request | |
| Email sending service configured | SendGrid, Mailgun, or SMTP for send_email tool | |
| Call logging destination | CRM or database for log_call_summary tool | |
| Emergency guardrail tested | Confirm 911 redirect fires correctly | |
| Tool failure fallback tested | Confirm callback task fires on tool failure | |
| HIPAA review complete | Logging, SMS, and email systems reviewed | |
| Call recording decision | Georgia = one-party consent; confirm record/no-record | |
| Consent language (if recording) | Add disclosure to first message if recording | |

---

## Recommended ElevenLabs Agent Settings

| Setting | Recommendation |
|---|---|
| Voice | Professional female — audition Sarah, Charlotte, or Aria |
| Stability | 0.65–0.75 |
| Similarity Boost | 0.70–0.80 |
| Style | 0.10–0.20 |
| Speed | 0.90–1.00 |
| First Message | "Thank you for calling Divinity Healthcare Solutions. This is the virtual receptionist. How may I help you today?" |
| Language | English |
| Allow Interruptions | Yes — caller can interrupt naturally |
| Latency Priority | Balanced |
| LLM | GPT-4o Mini or Claude Haiku for routine calls. Escalate to GPT-4o or Claude Sonnet for complex tool workflows or compliance-sensitive routing only. |
| Max Call Duration | 10–12 minutes |
| Text Normalization | Enabled — phone numbers digit by digit, emails spelled out, dates in natural language, times with AM/PM |

---

## Post-Launch Monitoring

- Review call logs weekly for missed escalations, tool failures, and unanswered questions.
- Add new FAQs to the knowledge base as patterns emerge.
- Monitor SMS and email delivery rates.
- Check ElevenLabs usage dashboard for LLM model tier distribution and costs.
- Run emergency guardrail test call monthly.
