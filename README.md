# Vaulta

Operations software for container self-storage yards: bookings, billing, gate access and debt chasing in one place.

**Live demo:** https://hardiebrown07.github.io/vaulta/

![The 3D isometric yard view](docs/yard.png)

## What it does

Vaulta runs the day-to-day of a container storage business. Operators see their yard as a live map (2D floor plans or a 3D isometric view), with every unit coloured by its state: paid up, one payment behind, overdue, moving out, incoming or free. Clicking a unit shows the tenant, their billing history and their gate code.

Behind the map it handles the parts of the job that usually live in spreadsheets: monthly invoicing through Xero, Direct Debit collection through GoCardless, a ranked worklist of customers who owe money, automatic fees when a Direct Debit bounces, and revoking a customer's gate code when they fall too far behind.

It was built for, and is in daily use at, two real container yards in Glasgow and Paisley. This repository is a sanitised demo build: it runs entirely on generated sample data with no backend, so nothing in it touches a real customer, invoice or gate.

![The operator dashboard](docs/dashboard.png)

## How it works

The front end is a single-page app in plain JavaScript with no build step. The production version talks to Supabase (Postgres, row-level security, Edge Functions, scheduled jobs and Realtime). Xero is treated as the source of truth for invoices and payments, and the app mirrors it rather than competing with it.

Some of the parts that took the most work:

**Keeping a local copy of Xero honest.** Invoices arrive two ways: a signed webhook for instant updates and a sync job every ten minutes that catches anything the webhook missed. Voided invoices are kept as written off rather than deleted, so history never silently disappears. Realtime pushes changes to any open browser tab, so two people looking at the same customer see the same balance.

**The failed-payment fee engine.** When a Direct Debit bounces, the business adds a fee to the invoice. Doing that automatically was harder than it sounds. Fees are keyed on the GoCardless failure event, so a replayed webhook can never charge twice but a genuine second failure does. The fee is appended as a line on the original invoice, inheriting its tax treatment, and the engine refuses to create new invoices: if the original cannot be amended, the fee is flagged for a person to review instead. There is a hard 72-hour guard so it never charges for old history. The trickiest case was a race: the payment provider marks an invoice paid the moment it submits a collection, then reverses it after a bounce, so the fee can arrive while the invoice still looks paid. Those fees retry later in the day once Xero has settled, and fees on invoices that end up paid or voided resolve themselves rather than sitting in an error state.

**Integration health.** OAuth refresh tokens are single use, and two scheduled jobs once refreshed the Xero token at the same moment, which quietly broke the connection over a weekend. A monitor now checks Xero and GoCardless every fifteen minutes and emails the operator when either goes down, with a reminder every six hours and a recovery notice when it comes back.

**Gate access without an API.** The Glasgow yard uses Paxton Net2, which at the version installed has no cloud API. A Node and Playwright bot drives the Net2 web interface instead, triggered from the app through GitHub Actions, to create users, set PIN codes and bar customers who are overdue. The Paisley yard uses Tuya smart locks through their API.

**Debt chasing.** The customer list includes a worklist of anyone more than a month overdue, ranked by amount and age, with signals that matter for storage specifically: whether they still have goods on site, and whether their Direct Debit mandate has failed or been cancelled. Invoices that were never actually issued (no invoice number in Xero) are excluded from debt figures, after a batch of malformed invoices was found to be making paying customers look overdue.

**Security.** All tables use row-level security, views run with the caller's permissions, and the privileged key only ever lives in server-side functions. The browser only ever holds the public anon key.

## Stack

- Front end: HTML, CSS and vanilla JavaScript, Three.js for the isometric yard
- Back end: Supabase (Postgres, row-level security, Deno Edge Functions, pg_cron, Realtime)
- Integrations: Xero (accounting), GoCardless (Direct Debit), Paxton Net2 (gates, via Playwright), Tuya (smart locks), Resend (email)
- Automation: GitHub Actions
- Hosting: Vercel

## Running it locally

The demo is static files, so any web server will do:

```bash
git clone <this repo>
cd vaulta
python3 -m http.server 8000
```

Then open http://localhost:8000. The app loads straight into generated sample data. Actions that would call Xero, GoCardless or Paxton are disabled because there is no backend.

## Status

Demo build. The production system is private and in live use at two yards; this repository contains the front end only, with the backend replaced by an in-memory stub and all data generated at load time. Edge Functions, migrations and the gate bot are not included.

Live demo: https://hardiebrown07.github.io/vaulta/

Developed with AI coding assistance (Claude Code).
