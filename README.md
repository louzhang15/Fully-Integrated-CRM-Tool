![CRM Outreach Tool](docs/thumbnail.png)

# CRM Outreach Tool

An outreach CRM built for La Centrale Agricole, an urban agriculture organization in Montréal. It finds prospects, drafts a personalized message for each one with Google Gemini, sends the email, and tracks every contact from first message to confirmed visit.

## Demo

![Demo](docs/demo.gif)

[Watch the full 49 second video](docs/demo.mp4). The demo runs on the seed data that ships with the app, with no API keys set.

## Features

- **Campaigns** for 3 audience segments: corporate, schools, and institutions and media. Each campaign has a contact limit, a target geography and its own message template.
- **AI message generation** with Gemini 2.0 Flash. The template is rewritten for each contact from their name, role and organization.
- **Contact discovery and enrichment** through Apollo.io, plus CSV import and export.
- **Contact lookup** that turns a LinkedIn profile into an email address and a ready-to-send message.
- **Email sending** through Resend, with a demo mode that redirects every email to a test inbox.
- **Pipeline tracking** across 6 statuses: to contact, sent, in discussion, confirmed, refused, do not contact.
- **Google Sheets sync** so the team can follow the pipeline without opening the app.
- **Reservations** page that reads visit requests from a Google Form sheet and sends confirmation or refusal emails.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| Backend | Next.js API routes |
| AI | Google Gemini (`@google/genai`) |
| Integrations | Apollo.io, Resend, Google Sheets API |
| Storage | Browser `localStorage`, mirrored to Google Sheets |

## Project structure

```
src/
├── app/
│   ├── page.tsx          # Dashboard
│   ├── campaigns/        # Create and run campaigns
│   ├── contacts/         # Contact table, filters, CSV
│   ├── discover/         # Apollo search and CSV import
│   ├── lookup/           # LinkedIn profile to message
│   ├── bookings/         # Visit reservations
│   ├── settings/         # Sender, demo mode, Sheets setup
│   └── api/              # generate, send, lookup, discover, sheets, bookings
├── components/layout/    # App shell and sidebar
└── lib/                  # Types, seed data, data context
```

## Getting started

```bash
npm install
cp .env.example .env.local   # then fill in your keys
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The dashboard, contacts and campaign pages work without any keys.

### Environment variables

| Variable | Used for |
|---|---|
| `GEMINI_API_KEY` | Message generation |
| `RESEND_API_KEY`, `RESEND_FROM_EMAIL` | Email sending |
| `APOLLO_API_KEY` | Contact discovery and enrichment |
| `GOOGLE_SHEET_ID`, `GOOGLE_SERVICE_ACCOUNT_EMAIL`, `GOOGLE_PRIVATE_KEY` | Pipeline sync |
| `BOOKING_SHEET_ID`, `BOOKING_FORM_TAB` | Reservations |

All keys stay server-side in `.env.local`, which is gitignored.

## Author

Built by [Louis Zhang](https://www.louiszhang.app).
