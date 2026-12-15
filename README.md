# FrogBill: invoicing and service management SaaS

**Live product:** [frogbill.com](https://frogbill.com)

FrogBill is a SaaS I designed, built and run on my own. It helps small service businesses in India and the Gulf (AC servicing, appliance repair, pest control, electrical, plumbing, solar and more) send quotes and invoices, schedule maintenance visits and get paid.

> The source code is private because FrogBill is a live product with paying users. This repository explains what I built and how it works. I'm happy to walk through the code in an interview.

![FrogBill dashboard](screenshots/dashboard.png)

## What it does

- **Quotes and invoices** with GST and VAT, a TRN field for the Gulf, 10 invoice templates and PDF generation
- **Payments** by UPI QR code on every invoice, or by card and netbanking through the business's own Razorpay account
- **Annual maintenance contracts** with visits every 3, 4 or 6 months and renewal alerts
- **WhatsApp** reminders for visits, renewals and payments, and one-tap document sharing
- **Technician app** with today's visits, check-in with time and location, and photos and notes
- **Service history** for every unit at every customer
- **Leads board and projects** to track enquiries, follow-ups and profit per job
- **Tally export**, multi-currency support and dark mode

## Screenshots

| Invoice editor | Invoice templates |
| --- | --- |
| ![Invoice editor](screenshots/invoice-editor.png) | ![Templates](screenshots/templates.png) |

| Technician app | Maintenance contracts |
| --- | --- |
| ![Technician app](screenshots/technician-app.png) | ![AMC schedule](screenshots/amc.png) |

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Vue 3 (Composition API), TypeScript, Vite |
| State | Pinia |
| Styling | SCSS with BEM, custom design system, light and dark themes |
| Backend | Laravel REST API |
| Payments | Razorpay, UPI QR |
| Messaging | WhatsApp |
| Hosting | DigitalOcean |

## Architecture

```mermaid
flowchart LR
    A[Vue 3 + TypeScript app] -->|REST API| B[Laravel API]
    T[Technician app] -->|REST API| B
    B --> D[(Database)]
    B --> P[PDF generation]
    B --> W[WhatsApp messages]
    B --> R[Razorpay]
```

## Engineering highlights

<!-- Replace each TODO with 2–3 sentences in your own words: the problem, what you did, the result. -->

### 1. Invoice templates and PDF generation
TODO: How do the 10 templates work? How do you make sure the PDF looks the same as the screen?

### 2. Frontend architecture
TODO: How is the Vue app organised (modules, Pinia stores, reusable components)? How did TypeScript help?

### 3. [The hardest problem you solved]
TODO: What was hardest to build, and how did you solve it?

## What I learned

TODO: 2–3 short points, for example running a product alone, working with real customer feedback, designing for mobile-first users.

## About me

I'm Sharon, a frontend engineer with 5+ years of experience in React and Vue. I also built [MyTokenLive](https://mytokenlive.com), a live queue system for clinics.

[Portfolio](https://shaaron.in) · [LinkedIn](https://www.linkedin.com/in/sharonv96/)
