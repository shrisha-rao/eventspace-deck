# Project Overview: EventSpace (Paris)

## 1. Executive Summary

**EventSpace** is a high-velocity, modular marketplace for short-term venue rentals in Paris. It is designed to disrupt legacy players (Peerspace, Storefront) by offering a "Stripe-like" instant booking experience with significantly lower overhead and fees. The platform is built on a **"Serverless Monolith"** architecture that costs **$0/month** to maintain until the first transaction.

## 2. Core Purpose & Goal

* **Problem:** Paris venue booking is fragmented, slow (manual quotes), and expensive (15-20% fees).
* **Solution:** An "Instant Book" utility that allows creators and brands to book showrooms, galleries, and studios in seconds.
* **Wedge Strategy:** Target the Paris "Ground-Floor" economy (Le Marais, Canal Saint-Martin) during high-demand periods like Fashion Week.
* **Goal:** Scale to 2,500 active Paris venues and €38M GMV within 3 years using a developer-centric, high-performance aesthetic.

## 3. Technical Manifesto (The "Power" Stack)

The project follows **Power Design** principles: high performance, modularity, and vendor-agnosticism.

### The Stack

* **Framework:** Next.js 14 (App Router) + tRPC for end-to-end typesafety.
* **Backend-as-a-Service:** Supabase (PostgreSQL, Auth, Storage, Realtime).
* **Payments:** Stripe (using a `manual capture` flow to protect hosts).
* **Jobs/Workflows:** Inngest (Serverless cron jobs and background event orchestration).
* **Styling:** Tailwind CSS with a "Power" aesthetic (High-contrast, bold typography).

### Key Architectural Patterns

* **Adapter Pattern:** Every external service (Auth, Email, Payments, Storage) is hidden behind an interface.
* *Agent Note:* To swap a provider, implement the interface in `packages/[service]/src/implementations/` and update the export.


* **JSONB Availability:** Booking logic utilizes PostgreSQL `jsonb` for high-speed availability checks and atomic slot locking.
* **$0 Infrastructure:** Optimized for Vercel + Supabase free tiers. No persistent servers; everything is event-driven.

## 4. Key Workflows for Agents

When generating code or features, adhere to these flows:

To integrate the "Request to Book" flow (24h host approval) alongside your "Instant Book" utility, add this section to your project overview. This flow utilizes your existing manual capture logic with an added Inngest timer.
4.2 Guest Flow: The "Request to Book" Pattern

For non-instant venues, the platform supports a "Request" flow to give hosts ultimate control.

### A.1 The Guest Experience

    Request Initiation: Guest selects dates and clicks "Request to Book."

    Pre-Authorization: Stripe creates a PaymentIntent for the full amount (including fees). Funds are "held" on the guest's card but not captured.

    Pending State: Guest sees a "Pending Host Approval" status in their dashboard.

    The 24h Clock: A countdown timer is displayed: "Host has 24:00 to respond or the request expires."
	
	
### A.2 The "Instant Book" Flow

1. Guest selects time slots (validated via DB-level overlap checks).
2. `paymentsAdapter.createIntent()` authorizes funds on Stripe.
3. `bookings.create` creates a "Pending" record.
4. Host has X hours to auto-confirm; once confirmed, `paymentsAdapter.capture()` is triggered via Inngest.

	

### B.1 The Host Workflow

    Notification: Host receives an SMS/Email via the IEmailAdapter.

    Decision: Host has two buttons in their dashboard:

        Accept: Triggers paymentsAdapter.capture() and converts the record to status: confirmed.

        Decline: Immediately releases the Stripe hold and sets status: declined.

### B.2 The Host Experience

* **Minimalist Onboarding:** Use Stripe Connect for onboarding.
* **Dashboard:** High-velocity management of listings, focusing on "Availability Precision."

## 5. Coding Principles & Style

* **Performance First:** Minimize client-side JS. Use Server Components by default.
* **Types over Docs:** Ensure tRPC routers and DB schemas are perfectly typed.
* **The "Power" UI:**
* Black (#050505) and White backgrounds.
* Accents in "Power Lime" (#bcff00).
* Bold, uppercase headers (Inter Tight/Black).
* Monospaced utility text (JetBrains Mono).


* **Safety:** Use Supabase RLS (Row Level Security) for all data access. Never trust the client for pricing or availability logic.

## 6. Roadmap for Agents

1. **MVP Phase:** Perfect the Paris-specific search (filter by Arrondissement) and the "€1 Fee" Stripe logic.
2. **Growth Phase:** Implement "Multi-calendar Sync" (iCal/Google) to prevent host friction.
3. **Scale Phase:** Implement the "Host Pro" subscription tier and advanced analytics using the `adapter-pattern` for data warehousing.

---

**Current Status:** Development of MVP Engine.
**Primary Tech Contact:** [Your Name] (CTO)
**Business Context:** [Person B] (COO) - Paris Operations
