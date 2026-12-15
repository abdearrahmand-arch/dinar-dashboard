# Dinar Dashboard

A simple sales, stock and cash-on-delivery (COD) dashboard for Moroccan
Instagram and WhatsApp sellers — the sellers who run their whole shop from
DMs and a notebook.

Built by **Abderrahmane Dinar** for the AWS **Amplify Your Ideas** hackathon
(Commercial Potential category).

## The problem

Thousands of small Moroccan sellers take orders on Instagram and WhatsApp,
ship with cash on delivery, and track everything in chat threads. They lose
money on forgotten orders, returned parcels they never restock, and stock
they think they have but don't. Existing shop software is built for card
payments and warehouses, in English, priced in dollars.

## What it does

- **KPIs at a glance** — delivered sales, estimated profit (price − cost),
  COD money still in transit, low-stock alerts.
- **Products & stock** — add products with price, cost and stock; adjust
  stock with one tap; low stock (≤ 5) is flagged.
- **COD order pipeline** — new → confirmed → shipped → delivered / returned.
  A new order reserves stock, a return puts it back on the shelf, and only
  delivered orders count as money earned.
- **7-day sales chart** of delivered orders.
- **French / Darija toggle** — the language sellers actually speak.
- **CSV export** of orders for accounting or the delivery company.
- Data persists in the browser (`localStorage`) in this MVP; the Amplify
  backend (Postgres + auth + Data API) is the next step so each seller gets
  their own account and data.

## Run it locally

No build step, no dependencies:

```bash
python3 -m http.server 8000 --directory public
# open http://localhost:8000
```

## Deploy on AWS Amplify

This app is built for the new AWS Amplify (Gen 3) free tier, using the
`aws-amplify` skill from the AWS Agent Toolkit:

```bash
aws agent-toolkit add-skill --skill-name aws-amplify   # give your coding agent the skill
aws amplifygen3 create --name dinar-dashboard          # writes amplify.jsonc
aws amplifygen3 deploy --prebuilt public               # plain HTML: publish public/ to preview
aws amplifygen3 deploy --env production                # production (asks first)
```

See `docs/agent-toolkit-log.md` for the skill-install log and
`docs/ship-gate.md` for the hackathon submission checklist.

## Cost to run

Amplify free (Basic) tier: **$0/month** at hackathon/demo scale. The plan
pauses compute at its allowance instead of billing overages, so the demo
cannot run up a bill.

## Licence

MIT — see `LICENSE`.
