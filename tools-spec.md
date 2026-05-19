# Divinity Healthcare Solutions — ElevenLabs Tool Specifications

Configure each tool in ElevenLabs as a webhook (HTTP POST) to your backend or middleware.
All tools require a confirmed response from the endpoint before the agent reports success to the caller.

---

## Tool 1: book_appointment_request

**Purpose:** Book a free discovery call or log a training enrollment inquiry. If connected to the Wix booking calendar, books directly. Otherwise creates a pending request for staff to confirm.

**HTTP Method:** POST

**Required inputs:**

| Parameter | Type | Description |
|---|---|---|
| full_name | string | Caller's full name, confirmed |
| phone_number | string | Confirmed digit by digit |
| email | string | Confirmed, spelled back (if provided) |
| inquiry_type | enum | "home_healthcare", "private_duty_nursing", "training_program", "cpr_class", "discovery_call", "other" |
| training_program_interest | string | "CNA", "CMA", "phlebotomy", "EKG", "medical_assistant" (if applicable) |
| preferred_date | string | Caller's preferred date |
| preferred_time | string | Caller's preferred time or range |
| notes | string | Any additional caller notes |

**Use when:** Caller wants to schedule a discovery call or inquire about enrolling in a training program.

**Do not use when:** Name and phone number have not been collected and confirmed.

**On success say:**
"Thank you. I have submitted your request. Someone from Divinity Healthcare Solutions will follow up to confirm."

**On failure say:**
"I am sorry, I am having trouble submitting that right now. I will make sure someone from our team follows up with you directly."
Then immediately call create_callback_task.

**What not to do:** Do not tell the caller the appointment is confirmed unless the tool explicitly returns a confirmed booking status.

---

## Tool 2: send_sms

**Purpose:** Send an approved text message to the caller's confirmed phone number. Used for appointment confirmations, general information, booking links, or follow-up instructions.

**HTTP Method:** POST

**Required inputs:**

| Parameter | Type | Description |
|---|---|---|
| phone_number | string | Confirmed digit by digit |
| message_type | enum | "appointment_confirmation", "general_info", "booking_link", "intake_form", "course_info" |
| message_body | string | Approved message content from knowledge base templates only |

**Use when:** Caller requests information by text, or appointment confirmation should be sent by SMS.

**Do not use when:** Phone number has not been confirmed.

**On success say:**
"I have sent that to your phone. You should receive it shortly."

**On failure say:**
"I am sorry, I am having trouble sending the text right now. I can have someone from our team follow up."

**What not to do:** Do not send unapproved content. Do not send protected health information by SMS.

---

## Tool 3: send_email

**Purpose:** Send an approved email to the caller's confirmed email address. Used for appointment details, general information, course details, intake forms, or follow-up instructions.

**HTTP Method:** POST

**Required inputs:**

| Parameter | Type | Description |
|---|---|---|
| email | string | Confirmed, spelled back clearly |
| subject | string | Approved subject line |
| message_body | string | Approved message content from knowledge base templates only |

**Use when:** Caller requests information by email.

**Do not use when:** Email address has not been confirmed.

**On success say:**
"I have sent that to your email. Please check your inbox."

**On failure say:**
"I am sorry, I am having trouble sending the email right now. I can have someone from our team follow up."

**What not to do:** Do not send unapproved content. Do not send protected health information unless the sending system is HIPAA-compliant and the business has approved it.

---

## Tool 4: create_callback_task

**Purpose:** Create a structured follow-up task for a human staff member to return the caller's call. Used whenever the agent cannot resolve the request, a tool fails, or a human needs to be involved.

**HTTP Method:** POST

**Required inputs:**

| Parameter | Type | Description |
|---|---|---|
| full_name | string | Caller's name |
| phone_number | string | Confirmed phone number |
| email | string | If provided |
| reason_for_callback | string | Brief summary of why a human needs to follow up |
| urgency_level | enum | "routine", "priority", "urgent" |
| notes | string | Any relevant call details |

**Use when:** Caller needs human follow-up, a tool fails twice, the caller has a sensitive question outside the knowledge base, or escalation is needed but live transfer is unavailable.

**On success say:**
"Thank you. I have made a note for our team and someone will follow up with you."

**On failure say:**
"I am sorry, I am having trouble logging that right now. Please call us back directly at 470-669-2111."

**What not to do:** Do not promise a specific callback time unless the business has a confirmed policy for that.

---

## Tool 5: transfer_to_human

**Purpose:** Transfer the live call to a human staff member or fallback number. Used for immediate escalation.

**HTTP Method:** POST

**Required inputs:**

| Parameter | Type | Description |
|---|---|---|
| caller_name | string | Name collected |
| phone_number | string | Confirmed phone number |
| reason_for_transfer | string | Why this call is being transferred |
| urgency_level | enum | "routine", "priority", "urgent" |
| summary | string | Brief summary of the call so the human has context |

**Use when:** Caller requests a person directly, caller is upset or in distress, issue is urgent, clinical, billing-related, legal, or outside the agent's safe scope.

**Transfer destination:** [HUMAN TRANSFER NUMBER NEEDED]

**On success say:**
"One moment please. I will connect you now with someone who can help."

**On failure say:**
"I am sorry, I am having trouble connecting you right now. I will make sure someone calls you back as soon as possible."
Then immediately call create_callback_task with urgency_level "urgent."

**What not to do:** Do not delay transfer when the caller is clearly distressed or has an urgent concern.

---

## Tool 6: log_call_summary

**Purpose:** Save a structured summary of the call to a logging system, CRM, or database. Provides a complete record of what happened and what the next step is.

**HTTP Method:** POST

**Required inputs:**

| Parameter | Type | Description |
|---|---|---|
| caller_name | string | Full name if collected |
| phone_number | string | Confirmed phone number if collected |
| email | string | If collected |
| call_reason | string | Classified intent category |
| action_taken | string | What the agent did (submitted request, sent SMS, escalated, etc.) |
| follow_up_needed | boolean | true or false |
| summary | string | Brief narrative of the call |

**Use when:** At the end of every meaningful call before the agent closes.

**On failure:** Log locally if possible. Do not block call close on a logging failure.

**What not to do:** Do not include clinical, diagnostic, or protected health details in the summary unless the logging system is HIPAA-compliant and the business has approved it.

---

## Integration Notes

- All tools should be wired to a backend webhook or middleware (e.g., Zapier, Make, or a custom Express/FastAPI server).
- The Wix booking calendar at /book-online may require a Wix API integration or a Make/Zapier step to receive booking data from ElevenLabs.
- SMS tool requires a Twilio SMS-capable number.
- Email tool requires a configured sending service (SendGrid, Mailgun, or Gmail SMTP). Do not use the contact email fwells.divinityhc@gmail.com as the production sending address — use a dedicated no-reply address.
- Logging tool destination: [CONFIRM CRM OR LOGGING SYSTEM BEFORE LAUNCH]
