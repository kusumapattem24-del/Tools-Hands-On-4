# Topic 3 | Twilio Integration
## Milestone assessment: Call Trigger with IVR and SMS Sync

**Tools Hands-On Course — Implementation and evidence guide**

Status: proposed implementation; live execution and screenshots not supplied. All examples use placeholders. Never publish an Auth Token or unredacted phone numbers.

## 1. Objective and architecture

Place an outbound appointment confirmation call, collect DTMF digit 1, and send a confirmation SMS automatically. Verify the result in n8n and the Twilio Console.

```text
Manual Trigger -> Twilio Calls API -> Call SID
                       |
                       v
Recipient answers -> TwiML Say + Gather
                       |
                       v
DTMF webhook -> Verify signature -> Parse input
                       |
                 Is Digits = 1?
                  /          \
                Yes           No
                 |             |
          Send SMS       No SMS / retry prompt
                 |
          Verify delivery and execution logs
```

## 2. Account setup and credentials (Exercises 1–2)

- Sign in to the Twilio Console and confirm the project dashboard is accessible.
- Locate the Account SID, Auth Token and SMS/voice-capable Twilio phone number.
- Use a verified recipient number if required by the trial account. Use only consenting test recipients.
- In n8n, create an HTTP Basic Auth credential: username = Account SID; password = Auth Token. Store secrets in credentials, not workflow JSON.
- Verify access with GET `https://api.twilio.com/2010-04-01/Accounts/{AccountSid}.json`. Expected: HTTP 200 and the matching account.

## 3. Outbound call (Exercise 3)

Connect Manual Trigger to an HTTP Request node. Select POST, the Basic Auth credential, and Form URLencoded body.

Endpoint: `https://api.twilio.com/2010-04-01/Accounts/{AccountSid}/Calls.json`

```text
To   = +<verified_recipient>
From = +<twilio_number>
Url  = https://<n8n-host>/webhook/twilio/voice
Method = POST
```

Expected: HTTP 201 with a Call SID. This confirms call creation, not that the recipient answered. Activate the production voice and IVR webhooks before initiating the call.

## 4. TwiML IVR design (Exercise 4)

Configure POST `/twilio/voice` in n8n. After validating the Twilio signature, return HTTP 200 with Content-Type `application/xml` and the following example. Replace the host with your public HTTPS host.

```xml
<Response>
  <Gather input="dtmf" numDigits="1" timeout="5"
          action="https://example.com/webhook/twilio/ivr"
          method="POST">
    <Say>Hello. Press 1 to confirm your appointment.</Say>
  </Gather>
  <Say>No input received. Goodbye.</Say>
</Response>
```

Expected: the recipient hears the prompt and can press one keypad digit.

## 5. Keypress processing (Exercise 5)

Create POST `/twilio/ivr` and validate its signature before processing the form-urlencoded body. Example payload for an outbound call (illustrative):

```text
Digits=1
CallSid=CA_EXAMPLE
From=+<twilio_number>
To=+<recipient_number>
Direction=outbound-api
```

Extract Digits, CallSid and the recipient number. For this outbound scenario the recipient is normally `To`, not `From`. Confirm the number against the original call record. Route digit 1 to the SMS branch; other digits must not send a confirmation. As an additional safeguard, deduplicate confirmations by CallSid using persistent storage if available.

## 6. Follow-up SMS (Exercise 6)

Use an HTTP Request node with POST, Basic Auth and Form URLencoded body.

Endpoint: `https://api.twilio.com/2010-04-01/Accounts/{AccountSid}/Messages.json`

```text
To   = <validated recipient number>
From = <Twilio SMS-capable number>
Body = Thank you! Your confirmation has been received successfully.
```

Expected: HTTP 201 and a Message SID. Return valid TwiML to the IVR callback, for example `<Response><Say>Thank you. Goodbye.</Say></Response>`. Keep the callback fast; for production, queue the SMS task if necessary. Confirm actual delivery separately in messaging logs or on the test handset.

## 7. Execution review (Exercise 7)

Review n8n execution history for the call request, voice webhook, IVR webhook and SMS request. Match CallSid across voice stages and record the Message SID from the SMS response. In Twilio Console, inspect call and messaging logs. Record actual statuses and timestamps; API acceptance is not proof of delivery.

## 8. TwiML fundamentals (Exercise 8)

- `Response`: root element containing Twilio instructions.
- `Say`: plays text-to-speech audio to the call participant.
- `Gather`: collects keypad digits or speech and submits input to an action URL.
- `Dial`: connects the current call to another destination; not needed for this appointment confirmation exercise.

## 9. Webhook security (Exercise 9)

Twilio supplies `X-Twilio-Signature` so the receiver can verify request authenticity. For form callbacks, use the official Twilio request validator with the Auth Token, exact externally visible URL (including query string), original form parameters and signature header. If implementing manually, the standard form signature uses HMAC-SHA1 and Base64 with Twilio's parameter canonicalization; prefer the SDK to avoid edge cases. Compare securely and reject invalid or missing signatures with HTTP 403 before any side effects. HTTPS protects transport. Skipping verification could allow forged keypresses, unwanted SMS and costs. n8n hosting must support the chosen validation method; otherwise use a trusted validation gateway. Never disable validation on a public production endpoint.

## 10. Lifecycle (Exercise 10)

Manual trigger calls Twilio; Twilio dials the recipient and requests voice instructions; Say plays the greeting; Gather collects a digit; Twilio posts the digit to the IVR webhook; the workflow validates the callback and checks digit 1; the Messages API sends the confirmation; execution and delivery logs provide evidence.

## 11. Mini project and test plan (Exercise 11)

| Test | Expected result | Actual |
|---|---|---|
| Valid credentials | Account API returns 200 | Not tested |
| Outbound call | Call SID created; phone rings | Not tested |
| Answer call | IVR prompt audible | Not tested |
| Press 1 | Valid callback; SMS submitted | Not tested |
| Press another digit | No confirmation SMS | Not tested |
| No input | Goodbye prompt; no SMS | Not tested |
| Invalid signature | HTTP 403; no SMS | Not tested |
| Delivery verification | SMS received; logs correlated | Not tested |

## 12. Practical assessment checklist

- [ ] Twilio Console accessed
- [ ] Account SID retrieved
- [ ] Auth Token retrieved securely
- [ ] Twilio phone number configured
- [ ] Outbound call workflow built
- [ ] TwiML IVR created
- [ ] Keypad input captured
- [ ] SMS confirmation sent
- [ ] Workflow execution verified
- [ ] TwiML components understood
- [ ] Webhook security explained
- [ ] Voice automation pipeline explained
- [ ] Mini project completed

## 13. Submission evidence and repository

Add real, redacted screenshots of: Console dashboard and number; n8n call configuration; TwiML response; digit 1 webhook output; SMS API response; call logs; SMS delivery on handset or Console; and successful execution history. No screenshots were supplied for this guide.

Suggested GitHub structure:

```text
README.md
workflow/twilio-ivr-sms.json
twiml/appointment.xml
examples/api-requests.md
docs/assessment.pdf
evidence/ (redacted screenshots and logs)
```

Export the actual workflow after testing. Do not publish credentials, private numbers or sensitive logs. Repository URL: [add after publishing].

## 14. Video demonstration

Record a Loom or YouTube video showing the Console, masked credential configuration, outbound call node, TwiML IVR, live call, pressing 1, captured DTMF payload, SMS receipt, and correlated execution logs. Explain signature validation and the complete pipeline. Video URL: [add after recording].

Completion criteria: demonstrate all stages successfully with real evidence; this document alone does not establish a passing result.
