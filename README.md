# Travis Sleight

Airline pilot by day, and I run [PHXLINK](https://www.phxlink.com) on the side. It's a Starlink, EcoFlow, and solar rental shop in Phoenix / Queen Creek, AZ.

I'm not a career developer. I built PHXLINK with **Grok Build**, and the business runs day to day on about ten **Grok Bots**. It replaced Booqable, the SaaS booking platform I'd used for the previous three years, so now the whole shop runs on software I own. The code for the shop is private, since it handles real bookings and payments, so here's what's behind it.

## PHXLINK: the site and backend

Started in September 2026, now 900+ commits, all shipped to production.

- **Stack:** Next.js (App Router) + React, Supabase Postgres, Payload CMS, deployed on Vercel
- **Booking engine:** live inventory and availability checks, bundles, coupons, early-booking and returning-customer pricing, and delivery or pickup options
- **Payments:** Stripe checkout, saved cards, post-pickup balances, and custom receipts
- **Self-service:** customers can extend, modify, or cancel a rental from their own booking page, with live inventory re-checks and re-pricing
- **Admin app** (installable on my phone): today view, bookings, calendar, inventory, customers, inbox, reports, coupons, documents, email log, and push notifications
- **Starlink kit tracking:** each rental kit is tied to its Starlink line, with a daily usage pull, data-cap alerts while a kit is out on rent, Standby/active plan tracking, and auto-assigning the kit with the most data left
- **Site chat:** a custom live chat built on Supabase, with a Grok-powered assistant that answers when I'm unavailable
- **Email:** React Email templates through Resend for confirmations, receipts, return reminders, and review requests
- **Scheduled jobs:** rental and return reminders, left-cart follow-ups, Stripe sync, a morning summary, visitor digests and rollups, and DB backups
- **Analytics:** first-party visitor sessions, pageviews, clicks, and cart events, plus a renter-city heat map and Search Console data
- **Extras:** courier delivery via Uber Direct webhooks, QR check-in and check-out, PDF setup guides, and SEO/AEO work (structured data, llms.txt, IndexNow)

## The Grok Bots that run it

Each bot has its own job:

- **PHXLINK:** writes and ships the site code, runs QA on the live site, pulls Starlink usage, drafts customer emails for me to approve, and keeps a done-log
- **PHXLINK SEO:** technical and local SEO, plus AI-search visibility
- **PHXLINK Market Research:** competitors and pricing
- **Chief of Staff:** a morning digest of my calendar and what's coming up
- Plus a few more for my flying job, deals, the house, and the kids

Nothing customer-facing goes out without my OK.

## Also built with Grok

- **Starlink News:** includes an airline tracker for Starlink-equipped aircraft that updates weekly, and a live constellation globe

---
[phxlink.com](https://www.phxlink.com) · X: [@AwakenedPilot](https://x.com/AwakenedPilot) · [@starlinkrental](https://x.com/starlinkrental)
