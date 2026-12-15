# FrogBill: invoicing and service management SaaS

**Live product:** [frogbill.com](https://frogbill.com)

FrogBill is a SaaS I designed, built and run on my own. It helps small service businesses in India and the Gulf (AC servicing, appliance repair, pest control, electrical, plumbing, solar and more) send quotes and invoices, schedule maintenance visits and get paid.

> The source code is private because FrogBill is a live product with paying users. This repository explains what I built and how it works. I'm happy to walk through the code in an interview.

![FrogBill dashboard](dashboard.png)

## What it does

- **Quotes and invoices** with GST and VAT, a TRN field and ZATCA QR for the Gulf, 10 invoice templates and PDF generation
- **Payments** by UPI QR code on every invoice, or by card and netbanking through the business's own Razorpay account
- **Annual maintenance contracts** with visits every 3, 4 or 6 months and renewal alerts
- **WhatsApp** reminders for visits, renewals and payments, and one-tap document sharing
- **Technician app** with today's visits, check-in with time and location, and photos and notes
- **Service history** for every unit at every customer
- **Leads board and projects** to track enquiries, follow-ups and profit per job
- **Roles:** owner, admin, member, accountant (read-only) and site staff
- **Tally export**, amounts in words in English and Arabic, and light and dark themes

## Screenshots

| Invoice editor | Invoice templates |
| --- | --- |
| ![Invoice editor](invoice-editor.png) | ![Templates](templates.png) |

| Technician app | Maintenance contracts |
| --- | --- |
| ![Technician app](technician-app.png) | ![AMC schedule](amc.png) |

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Vue 3, TypeScript, Vite, vue-router |
| State | Pinia (small, focused stores) |
| Styling | Own design tokens and BEM classes (`fb-` prefix), light and dark themes. No UI kit, no Tailwind |
| UI components | About 30 shared components built from scratch (`FbButton`, `FbTable`, `FbModal`, `FbDrawer`, `FbCombobox`, `FbPhoneInput`…) |
| API layer | Typed services on a custom `fetch` wrapper (no axios) |
| Testing | Vitest, with spec files next to the code they test |
| Backend | Laravel REST API |
| PDF | Gotenberg (headless Chromium) |
| Payments and messaging | Razorpay, UPI QR, WhatsApp |
| Hosting | DigitalOcean |

## Architecture

```mermaid
flowchart LR
    A[Vue 3 + TypeScript app] -->|REST API| B[Laravel API]
    B --> D[(Database)]
    B -->|signed print URL, 5 min| G[Gotenberg<br/>headless Chromium]
    G -->|opens| T[Print page:<br/>same Vue template]
    G -->|A4 PDF| S[(Private storage<br/>hash-named cache)]
    B --> W[WhatsApp]
    B --> R[Razorpay]
```

## Engineering highlights

### 1. Making the PDF match the live preview exactly

This was the hardest problem. Server-side PDF libraries lay out pages differently from the browser, so the PDF never quite matched what users saw on screen. My solution was to let the browser do the work: a headless Chromium service (Gotenberg) renders the **same Vue template** the user sees in the editor.

- **Flow:** Laravel creates a signed print URL that expires after 5 minutes. Gotenberg opens it and renders an A4 page with a "Page X of Y" footer.
- **No blank PDFs:** Gotenberg waits until the page sets `window.__FROGBILL_READY__ = true`, which happens only after the template, fonts and images have loaded.
- **No stale PDFs:** each PDF is cached under a hash of exactly what gets printed (items, customer, totals, template and settings). If nothing changed, the saved file is served. If anything changed, the hash changes and a new PDF is rendered. Timestamps would miss some edits; the hash doesn't.
- **Graceful fallback:** if the PDF service is down, the API returns `409` with the print URL, and the browser prints the page itself. The user still gets a PDF.

### 2. A template system that is easy to extend

Each of the 10 templates (modern, professional, minimal, classic, elegant, bold, creative, compact, executive, simple) is a Vue component in its own folder.

- A single `registry.ts` lists every template with its name, "best for" text and capabilities, such as logo position, accent band, UPI QR and compact density. The backend keeps the same ids.
- Templates share building blocks such as `DocItems`, `DocTotals`, `DocTaxSummary`, `DocUpiQr` and `DocZatcaQr`, so each template only changes the layout.
- `TemplateRenderer.vue` loads templates lazily and sizes everything in `em`, with 1em equal to the sheet width divided by 60. The same template therefore works as a small thumbnail, as the live preview and as a full A4 page.
- **Adding a template takes three steps:** one folder, one registry entry and one backend id.

### 3. Tax and totals that match to the paisa on frontend and backend

The live preview calculates totals in TypeScript, and the backend recalculates them in PHP. If the two differ by even one paisa, the invoice on screen and the saved invoice disagree.

- Money is stored as integer paise, never as floating-point numbers.
- Both calculators must pass the **same shared JSON test cases**, including a 1-paisa item, a discount larger than the subtotal, half-up rounding, two tax rates and very large values.

### 4. Frontend architecture

- `pages/` for routes, `components/<area>/` for feature areas (invoices, contracts, leads, projects) and `components/common/` for shared UI.
- `composables/` for reusable logic, such as `useDocumentEditor`, `usePdfDownload` and `useListQuery`.
- `domain/` for pure logic with no UI: money, tax calculation, dates, phone numbers and amounts in words.
- Pinia stores are small: auth (user, business and role), billing (plan hints) and UI state. **The server enforces every limit**; the client only shows hints.

## What I learned

- **Reuse the browser instead of fighting it.** Rendering PDFs from the same Vue template removed a whole class of layout bugs.
- **Never use floats for money.** Integer minor units and shared test cases keep the frontend and backend in agreement.
- **The client gives hints; the server decides.** Plans, limits and roles are checked on the server, so the UI can stay simple.

## About me

I'm Sharon, a frontend engineer with 5+ years of experience in React and Vue. I also built [MyTokenLive](https://mytokenlive.com), a live queue system for clinics.

[Portfolio](https://shaaron.in) · [LinkedIn](https://www.linkedin.com/in/sharonv96/)
