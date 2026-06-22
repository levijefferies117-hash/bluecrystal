# Resend Form Setup

The Blue Crystal Painting quote form uses the standard Vercel serverless function plus Resend pattern.

## Required Vercel Environment Variables

```text
RESEND_API_KEY=your Resend API key
RESEND_FROM_EMAIL=Blue Crystal Painting Website <enquiries@your-verified-domain.com>
QUOTE_FROM_EMAIL=Blue Crystal Painting Website <enquiries@your-verified-domain.com>
QUOTE_TO_EMAIL=owner-or-studio-recipient@example.com
```

Use a sender address from a verified Resend domain. Do not use a random Gmail address as the sender.

## Endpoint

Frontend forms post JSON to:

```text
/api/quote-request
```

The API sends:

- Name
- Phone
- Email if provided
- Suburb
- Service type
- Message

The customer email is used as `reply_to`, so the recipient can reply directly from the enquiry email.

## Launch Test

1. Add the Vercel environment variables.
2. Open the deployed site.
3. Submit one quote request.
4. Confirm the email arrives at `QUOTE_TO_EMAIL`.
5. Confirm the subject starts with `New Blue Crystal Painting quote request`.
6. Confirm the thank-you page loads.
