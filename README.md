# FreelanceFlow — Freelancer Business Toolkit

A responsive, static website for creating and managing freelancer invoices, proposals/quotations, freelance service agreements and client records. Design palette: white, warm gray and orange.

## Included functionality

- Dashboard with invoice totals, unpaid amounts, active proposals, client count and due-payment follow-ups.
- Invoice creator: automatic invoice numbering, saved client selection, multiple currencies, line items, tax, fixed/percentage discount, issue/due/reminder dates, payment status, recurring schedule, print/save as PDF, email draft and mark-as-paid workflow.
- Proposal/quotation creator: project title, overview, services, itemised pricing, tax, discount, validity date, timeline, terms, PDF output and internal accept/reject status.
- Freelance contract generator: service agreement template, scope, payment terms, revisions, IP ownership, confidentiality, termination and additional clauses, print/save as PDF.
- Client address book, reusable client details, search/filter, editable business profile, JSON backup export/import and local data deletion.
- Responsive desktop/mobile layout, semantic labels, confirmation prompts and basic input validation.

## Run locally

Open `index.html` in a modern browser, or serve the folder with any static web server. No build step, npm install or environment variables are required.

## Deploy (domain not included)

Upload the **contents of this folder** to a static host such as Netlify, Cloudflare Pages or GitHub Pages. Set the publish directory to the folder containing `index.html`. No build command is needed. HTTPS is recommended. Add your custom domain in the host dashboard when you are ready.

## Important production scope and limitations

This is a deployable **single-browser/local-first release**, not a multi-user SaaS backend. The browser stores data in `localStorage` on the current device/profile. Records do not sync between devices or users, and clearing browser storage can remove them. Encourage users to export regular JSON backups.

- Email actions open a `mailto:` draft. The user must review it and attach the PDF manually. No email is sent automatically.
- Recurring invoices are prepared as drafts when the app is reopened after a recurrence date. This is not a background scheduler. Payment reminders are surfaced in the dashboard and open an email draft; automatic scheduled reminders require a backend scheduler and email provider.
- Proposal accept/reject is an internal status control, not a public client approval portal.
- Contract signature lines are printable signature spaces, not a verified e-signature or identity workflow.
- PDF output uses the browser print dialog: choose “Save as PDF”.
- The contract wording is a general template, not jurisdiction-specific legal advice.
- Subscription billing, user authentication, cloud database, admin console, analytics, payment processing and email delivery are not included. Do not advertise those capabilities until they are integrated and tested.

## Before offering as a commercial SaaS

1. Add authenticated accounts and a server-side database with per-user authorization and row-level access controls.
2. Add secure cloud file storage only if required; define retention and deletion policies.
3. Integrate a transactional email provider for invoices and scheduled reminders; verify sender domain (SPF, DKIM, DMARC).
4. Add a background scheduler/queue for recurring invoices and reminders, with idempotency and user time zones.
5. Add a hosted client approval flow and a legally appropriate e-signature provider if needed.
6. Integrate a payment provider available in your business country; test subscriptions, cancellations, refunds and webhooks.
7. Replace starter privacy/terms with reviewed policies, add support/contact details, cookie/analytics disclosures if applicable, and conduct security/accessibility testing.
8. Test on target browsers and mobile devices, configure backups/monitoring, and use a custom domain.

## Files

- `index.html` — app shell and page structure
- `styles.css` — responsive gray/white/orange styling
- `app.js` — application logic and local persistence
- `privacy.html`, `terms.html` — starter policy pages to customize
- `robots.txt` — basic crawler policy

No user data is transmitted to a FreelanceFlow application server in this static release. Google Fonts may be requested by the browser for typography.
