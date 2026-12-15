# Support Ticket Triage AI

An interactive workflow-automation demo for e-commerce and customer-service teams. It turns incoming customer messages into prioritised, assigned support tickets with SLA targets and ready-to-send reply drafts.

## Live demo

Expected GitHub Pages URL after publishing:

https://issamzedka.github.io/support-ticket-triage/

## What it does

- Captures a ticket with customer name, order/reference, channel, customer language, and message.
- Classifies the ticket category:
  - Refund / Return
  - Delivery / Shipping
  - Payment / Billing
  - Product / Quality
  - Account / Login
  - Order Change / Cancellation
  - General Inquiry
- Detects sentiment: frustrated, negative, neutral, or positive.
- Scores urgency from 0–100 using intent, urgency language, sentiment, channel, and order context.
- Assigns priority **P1–P4** and an SLA first-response target:
  - P1 Critical — 1 hour
  - P2 High — 4 hours
  - P3 Medium — 24 hours
  - P4 Low — 48 hours
- Routes the ticket to the right team, such as Logistics, Billing & Refunds, Payments, Quality Assurance, Technical Support, or Order Operations.
- Generates a recommended next action for the agent.
- Drafts professional replies in **English and Arabic** for human approval.
- Includes a support dashboard with sample tickets, priority counts, negative-sentiment count, and fastest SLA.
- Exports the full ticket queue to CSV, including classification, assignment, SLA, message, and both reply drafts.
- Supports English, Arabic, French, and Darija-style keywords in the demo classifier.

## Business value

Support teams often lose time reading, sorting, and assigning every message manually. This workflow helps companies:

- respond to urgent and frustrated customers first;
- reduce missed or forgotten tickets;
- route each case to the correct department immediately;
- keep SLA deadlines visible;
- reply faster in English and Arabic;
- maintain a structured ticket history for reporting and follow-up.

## How to use

1. Enter the customer and order details.
2. Select the channel and customer language.
3. Paste the customer message.
4. Click **Run AI triage**.
5. Review category, priority, sentiment, team, SLA, and next action.
6. Copy the English or Arabic reply after human approval.
7. Use the dashboard to inspect tickets or download the CSV.

## Technology

- Single-file HTML, CSS, and JavaScript
- No dependencies or build step
- Responsive dark-green interface for desktop and mobile
- Client-side demo classification; no customer data is sent to a server

## Production version

A production implementation can connect this workflow to WhatsApp Business, email, live chat, Shopify, a CRM/helpdesk, Google Sheets, and an AI model/API. Human approval should remain in place before customer-facing replies are sent.

## Author

**IssamZedKa** — Shopify, e-commerce, customer service, and AI automation specialist.

- Portfolio: https://issamzedka.github.io/issam-services/
- GitHub: https://github.com/IssamZedKa
- Fiverr: https://www.fiverr.com/issam_zedka
