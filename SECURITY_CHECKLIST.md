# Security Checklist

## MVP Security Posture

HYLY PowerOS MVP should be a mostly static client-side calculator with no login, no database, no payment processing, and no sensitive personal data collection.

This keeps the attack surface small.

No product can be guaranteed to have zero vulnerabilities, but the MVP should be built with security-first defaults.

## Do Not Include In MVP

- User accounts
- Passwords
- Payment forms
- Card processing
- Admin dashboard
- File uploads
- Database writes
- Hidden tracking scripts from unknown vendors
- User-generated HTML

## Input Safety

- Validate all numeric inputs.
- Clamp impossible values.
- Never divide by zero.
- Reject or sanitize invalid strings.
- Keep AC model/name fields as plain text only.
- Do not render user input as HTML.

## React Safety

- Do not use `dangerouslySetInnerHTML`.
- Do not inject arbitrary scripts.
- Do not build links by unsafe string concatenation.
- Use typed functions for URL generation.

## Outbound Link Safety

For WhatsApp, Amazon, AliExpress, and any external link:

```tsx
target="_blank"
rel="noopener noreferrer"
```

Encode URL parameters:

```ts
encodeURIComponent(message)
```

Never place raw user input directly into a URL without encoding.

## Affiliate Disclosure

Show a short disclosure near buying links:

```txt
Some product links may be affiliate or partner links. Recommendations are based on your inputs and should be confirmed before purchase.
```

## Dependency Safety

Before production deployment:

- Run dependency audit.
- Remove unused dependencies.
- Use reputable packages only.
- Keep package versions updated.
- Avoid heavy libraries unless needed.

## Deployment Safety

- Deploy over HTTPS.
- Use secure hosting such as Vercel, Netlify, or GitHub Pages.
- Do not expose private keys in frontend code.
- Store no secrets in the repo.
- Use environment variables only for non-public server-side config in future versions.

## Future Features Requiring Extra Security

If adding these later, review security again:

- AC label image upload
- OCR extraction
- User saved profiles
- Login
- Payments
- Admin controls
- Database storage
- Email or WhatsApp automation

## Manual Test Checklist

- Enter very large numbers.
- Enter zero values.
- Enter negative values if input allows typing.
- Enter text into text fields with symbols.
- Click all external links.
- Confirm WhatsApp message is encoded correctly.
- Confirm no console errors.
- Confirm site works without network calls except outbound links.

