# Contact form

[← Back to the README](../README.md)

The contact form is the only dynamic part of the site. It runs without any servers of its own: **CloudFront → API Gateway → Lambda → SES**.

## Request flow

![Contact form request flow](img/contact-form-sequence.png)

## Validation by layer

The same rule is checked on **both client and server**. The client is there for a good user experience; the server is the one that decides.

| Field | Client | Server (Lambda) |
|---|---|---|
| Name | required · ≥ 2 characters · `maxlength=100` | 2–100 characters |
| Email | required · basic format · `maxlength=254` | strict regular expression · ≤ 254 |
| Message | required · ≥ 10 characters · `maxlength=2000` | 10–2000 characters |
| Captcha | token required if a *site key* is set | verification against hCaptcha |
| Honeypot | discarded if filled in | responds `200` without sending anything |

## Design decisions

- **Relative URL (`/contact`).** The frontend does not know the real API Gateway endpoint. CloudFront resolves it, so there is no cross-domain CORS and the API is not exposed directly.
- **Deceptive honeypot response.** A bot that fills in the trap field gets a `200`, so it does not learn to avoid it.
- **Two-step sending without duplicates.** The team is notified first. Only if that succeeds is the confirmation sent to the user. If anything fails, the response is `500` and the user can retry without generating duplicate emails.
- **Retry on network failures.** Captcha verification retries once if hCaptcha does not respond, with short timeouts so the Lambda does not run out of time.
- **No `innerHTML` with user data.** The success message is built with text nodes, which prevents XSS.
- **UI locked while sending.** The button is disabled and its text changes. On error, the local 60 s limit is released and the captcha is reset.

## Response states

```mermaid
stateDiagram-v2
    [*] --> Validating
    Validating --> Rejected400: invalid data or captcha
    Validating --> Silent200: honeypot
    Validating --> NotifyingTeam: OK
    NotifyingTeam --> Error500: SES failure
    NotifyingTeam --> ConfirmingUser: sent
    ConfirmingUser --> Error500: SES failure
    ConfirmingUser --> Success200: sent
    Rejected400 --> [*]
    Silent200 --> [*]
    Error500 --> [*]
    Success200 --> [*]
```
