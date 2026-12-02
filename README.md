# Multi-Business Enquiry Management

One place for every enquiry a business owner receives — business WhatsApp, calls, email and partner-app PDF reports (e.g. TVS, Bajaj) — sorted by business, with follow-ups and a daily morning brief.

This repository contains the **structure proposal** and a **clickable frontend prototype**. There is no backend yet; the prototype runs on sample data stored in the browser.

## Contents

| Path | What it is |
|---|---|
| `index.html` | Clickable frontend prototype (single file, no build step) |
| `docs/Enquiry-Dashboard-Structure.pdf` | Architecture, flows, roles and permissions, roadmap, client dependencies |
| `docs/structure.html` | Same document as a web page |

## Run the prototype

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`. It can also be deployed as a static site (e.g. Vercel, GitHub Pages).

## Prototype walkthrough

1. **Continue with Google** → choose **Owner** (full access) or a **Staff** account (restricted to their business).
2. **All queries** — every enquiry from every channel in one list, with business tabs and status cards.
3. **Send a test message** (sidebar) — see a WhatsApp message or forwarded email arrive and get sorted.
4. **+ Log a call** — record a phone call or walk-in; existing customers are recognised by number.
5. **Morning brief** — today's calls: new enquiries, follow-ups, 6-month service, insurance renewals, EMI.
6. Mark an enquiry **Won** → **Record a deal** to create service, insurance and EMI reminders automatically.
7. **Import** — partner app PDF reports and Excel registers, with a preview.
8. **Review** — possible duplicates (never merged automatically) and unassigned enquiries.
9. **Master Admin** (owner only) — connections, users and permissions, categories, activity log.

## Roles

| | Owner (Master Admin) | Staff (restricted) |
|---|---|---|
| Businesses | All | Own business only |
| Enquiries | All | Assigned to them + unassigned in their business |
| Review, import, export, archive, admin | Yes | No |

## Planned stack

Next.js frontend · Node.js API (extending the current prototype) · PostgreSQL · Google OAuth · n8n for email/PDF triggers · WhatsApp Cloud API · daily 8 AM job for the morning brief and reminders.

Business names and data in the prototype are samples.
