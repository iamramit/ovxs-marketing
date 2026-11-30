# Apply form spec · Business development partner (commission)

Form on the studio site for applicants to the commission-based business development role. The job post (`commission-marketer-post.md`) links here.

Goal: about 3 minutes to complete. 8 required fields, 3 optional, plus contact details.

## Page copy

- **Heading:** Business development partner
- **Intro:** Commission-based, remote, US time zones. Tell us a bit about you, who you know and how you'd find our first clients. We read every application.
- **Submit button:** Send application
- **Success message:** Thanks — we've got your application. We read every one and reply within 5 working days.

## Fields

### About you

| # | Label | Name | Type | Required | Validation / options |
|---|---|---|---|---|---|
| 1 | Full name | `name` | Text | Yes | 2–100 characters |
| 2 | Email | `email` | Email | Yes | Valid email format |
| 3 | Phone / WhatsApp | `phone` | Tel | No | |
| 4 | LinkedIn profile | `linkedin` | URL | Yes | Must contain `linkedin.com` |
| 5 | Location and time zone | `timezone` | Dropdown | Yes | Eastern (ET) / Central (CT) / Mountain (MT) / Pacific (PT) / Other |

### Experience

| # | Label | Name | Type | Required | Validation / options |
|---|---|---|---|---|---|
| 6 | Years in sales, marketing or business development | `years` | Dropdown | Yes | 0–2 / 3–5 / 6–10 / 10+ |
| 7 | What have you sold before, and to whom? | `sold_before` | Textarea | Yes | 50–500 characters |
| 8 | Shopify or web experience | `shopify_exp` | Radio | Yes | None / Some / A lot |

### The important bit

| # | Label | Name | Type | Required | Validation / options |
|---|---|---|---|---|---|
| 9 | Who do you already know who might need a Shopify store built, moved or improved? | `network` | Textarea | Yes | 50–800 characters. Helper text: "Types of people or businesses, not names." |
| 10 | How would you find our first three clients? | `first_three` | Textarea | Yes | 50–800 characters |

### Fit

| # | Label | Name | Type | Required | Validation / options |
|---|---|---|---|---|---|
| 11 | Hours per week you can give | `hours` | Dropdown | Yes | Under 5 / 5–10 / 10–20 / 20+ |
| 12 | I understand this role is commission-only to start | `commission_ack` | Checkbox | Yes | Must be ticked |
| 13 | Anything else, or a portfolio link | `notes` | Textarea | No | Up to 800 characters |
| 14 | How did you hear about this? | `source` | Dropdown | No | LinkedIn / Wellfound / Upwork / Referral / Other |

## Behaviour

- **Spam protection:** hidden honeypot field (e.g. `company_website`, reject if filled) and/or Cloudflare Turnstile.
- **Notification:** email Ramit on each submission with all fields.
- **Auto-reply to applicant:** "Thanks for applying to Studio OVXS. We read every application and reply within 5 working days."
- **Storage:** save each submission somewhere sortable (sheet, Shopify metaobject or database), with a submitted-at timestamp.
- **Errors:** inline, next to the field, in plain words ("Please add your LinkedIn profile").
- **Privacy line under the button:** "We only use your details to review your application."

## Leave out

- CV upload (LinkedIn covers it)
- Salary expectations
- Date of birth, address or other personal details not needed for hiring
