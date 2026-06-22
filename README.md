# Blue Crystal Painting Pty Ltd Website

Client-showable first website version for Blue Crystal Painting Pty Ltd.

## Pages

- `index.html`
- `services.html`
- `contact.html`
- `thanks.html`
- `privacy.html`

## Form

The quote form posts to `/api/quote-request` and is wired for Vercel serverless functions plus Resend.

Set `QUOTE_TO_EMAIL` in Vercel before testing live enquiries. No public direct email was confirmed during research, so the visible contact path is phone-first.

## Local Preview

Open `index.html` directly in a browser for visual review. The form will send only after the Vercel environment variables are configured.
