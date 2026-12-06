# Pennywise — Product Requirements Document

**A double-entry financial life OS that feels like a game, not an ERP.**

| Field                  | Value                                 |
| ---------------------- | ------------------------------------- |
| Product name (working) | **Pennywise**                         |
| Document version       | v1.1 (Draft for review)               |
| Owner                  | Product — [Your Name]                 |
| Contributors           | Design, Engineering, Data, Compliance |
| Status                 | Ready for stakeholder review          |
| Last updated           | 2026-02-14                            |
| Target release         | MVP → v1.0 in 2 quarters              |

---

## 1. Executive Summary

Most people fail at personal finance not because they lack discipline, but because **bookkeeping is a chore and existing tools make it worse**. Budgeting apps give you a flat list of categories; enterprise accounting systems give you correctness but require an accountant to operate.

**Pennywise** is a consumer financial app that borrows SAP's core idea — *every transaction is a balanced, double-entry posting against accounts* — and hides all of that complexity behind a Google-material design language and a cute, character-driven interface. The user never types a journal entry. They just live their life; Pennywise captures, classifies and reconciles automatically, then tells them one thing that matters.

> **The one-line pitch:** SAP-grade financial truth, Duolingo-grade friendliness.

**Core bet:** if the accounting engine is genuinely correct (double-entry, reconciled, auditable), then trust goes up, and trust is what makes a finance app sticky for years rather than weeks.

---

## 2. Problem Statement

### 2.1 The user's reality

- **Money is scattered.** Salary lands in a bank, spending goes out via 3–6 cards and e-wallets, savings sit in 2 platforms, investments in a brokerage, and cash exists in a pocket. Nobody has one true number.
- **Manual tracking dies in week 3.** Category-based budgeting apps require the user to be the data-entry clerk. Compliance collapses, the app becomes a guilt machine, and it gets deleted.
- **Auto-tracking is shallow.** Bank-aggregator apps categorise transactions but cannot answer real questions: *"Did I actually save money this month?"* vs *"Did my net worth go up?"* — because they treat cash flow as a single stream.
- **Existing finance apps are ugly or cold.** Either a spreadsheet with a coat of paint, or a wall of numbers in dark mode designed for traders. Nothing feels *pleasant* to open daily.
- **Couples and families are an afterthought.** Shared spending lives in a chat log ("I paid for dinner, you owe me half") and is never reconciled.

### 2.2 Why now

- Open banking / account-aggregation APIs (Plaid, Tink, TrueLayer, Basiq) and SMS/notification parsing are mature enough for near-complete auto-capture.
- On-device LLMs make merchant normalisation and natural-language entry cheap and private.
- A generation raised on Duolingo and Headspace expects software to be *emotionally* designed, not just functionally complete.

### 2.3 Problem statement (formal)

> People with income from multiple sources and spending across multiple instruments cannot maintain an accurate, trustworthy picture of their financial life, because capturing data is manual, classifying it is tedious, and reconciling it into a single truth is a specialist skill. They abandon tools that demand effort and distrust tools that hide their logic.

---

## 3. Goals & Non-Goals

### 3.1 Goals

| #  | Goal                                                                               | Success signal                                     |
| -- | ---------------------------------------------------------------------------------- | -------------------------------------------------- |
| G1 | Zero-effort capture: ≥90% of transactions land in the app without user action      | Auto-capture coverage ≥90% by month 3              |
| G2 | Correctness the user can trust: every balance traces back to a double-entry ledger | 100% of accounts reconcile; ledger invariants hold |
| G3 | Make the app pleasant enough to open daily                                         | D7 retention ≥35%, D30 ≥20%                        |
| G4 | Turn bookkeeping into insight, not homework                                        | ≥60% of MAU view the monthly review                |
| G5 | Shared finances without spreadsheets                                               | ≥25% of accounts are household/shared              |

### 3.2 Non-Goals (v1)

- ✗ Full statutory accounting, VAT filing, or audit-ready books for businesses (we are *double-entry inspired*, not a compliance product).
- ✗ Tax advice or automated tax filing.
- ✗ Investment trading, order placement, or brokerage.
- ✗ Lending, credit scoring, or buy-now-pay-later.
- ✗ Multi-currency FX trading (multi-currency *tracking* is in scope; conversion is display-only).
- ✗ Desktop-native or web-first experience — mobile-first, web read-only in v1.

---

## 4. Target Users & Personas

### Persona A — "Maya, the Juggler" (primary)

- 29, product designer, urban, salaried + freelance side income.
- 4 payment instruments, 2 bank accounts, 1 investment app.
- Wants: to know if she's actually saving; to stop dreading month-end.
- Pain: tried 3 budgeting apps, quit all. Hates manual entry. Loves good UI.
- Success: opens app 4×/week, sees a green "you saved ¥2,140 more than last month" card.

### Persona B — "Daniel & Wei, the Household" (primary)

- Couple, 34 & 33, one child, joint mortgage, separate and shared accounts.
- Wants: split shared costs fairly without a group chat ledger; see household net worth.
- Pain: "who paid what" arguments; no shared visibility.
- Success: a shared space where each partner sees the household position, and reimbursements settle in one tap.

### Persona C — "Uncle Ravi, the Freelancer" (secondary)

- 41, consultant, irregular income, needs to set aside tax and see runway.
- Wants: cash-flow forecast, tax-reserve buckets, "how many months can I survive".
- Success: a runway number he trusts and a tax bucket that fills itself.

### Persona D — "Sam, the Beginner" (secondary, high volume)

- 22, first job, no financial literacy.
- Wants: to be told what to do, gently. Learns by doing.
- Success: completes onboarding, sets 1 goal, keeps a 30-day streak.

---

## 5. Positioning & Differentiation

|                           | Budgeting apps (YNAB, Mint-like) | Bank aggregators | Spreadsheets   | **Pennywise**                             |
| ------------------------- | -------------------------------- | ---------------- | -------------- | ----------------------------------------- |
| Auto-capture              | Partial                          | Strong           | None           | **Strong**                                |
| Accounting correctness    | Envelope, not ledger             | Display only     | User-dependent | **Double-entry ledger**                   |
| Net worth & balance sheet | Rare                             | Sometimes        | Manual         | **Native**                                |
| Feel                      | Functional / guilt               | Utility          | Cold           | **Playful, cute, warm**                   |
| Shared finances           | Weak                             | Weak             | DIY            | **First-class spaces**                    |
| Explainability            | Low                              | Low              | High           | **Every number is drillable to postings** |

**Moat:** the ledger. Anyone can draw a pie chart. Very few consumer apps can say *"this number is derived from 412 balanced postings, here they are, and you can correct any of them."*

---

## 6. Product Principles

1. **The ledger is the source of truth.** Every screen is a *view* over postings. No screen may hold its own private numbers.
2. **Zero-typing by default, one-tap to correct.** Automation proposes; the user disposes.
3. **Explain every number.** Tap any figure → see how it was computed → drill to the postings behind it.
4. **Cute, never childish.** Warmth through character, colour and motion — not through condescension or baby talk. Money is serious; the wrapper can be kind.
5. **Never shame.** No red "you failed your budget" states. Use neutral language and forward-looking suggestions.
6. **Progressive disclosure.** A beginner sees three numbers. A power user can open the trial balance.
7. **Offline-first, sync-safe.** The app must work on a plane and reconcile on landing.

---

## 7. The Accounting Model (the SAP part, made invisible)

This section is the technical heart of the product. It is what makes Pennywise different, and it must be implemented as real infrastructure — not simulated.

### 7.1 Chart of accounts (5 types, auto-provisioned)

| Type          | Normal balance | Examples                                    | User-visible?             |
| ------------- | -------------- | ------------------------------------------- | ------------------------- |
| **Asset**     | Debit          | Checking, Savings, Wallet, Cash, Brokerage  | Yes (as "Accounts")       |
| **Liability** | Credit         | Credit card, Mortgage, Student loan, BNPL   | Yes (as "Debts")          |
| **Income**    | Credit         | Salary, Freelance, Interest, Gifts received | Yes (as "Income sources") |
| **Expense**   | Debit          | Groceries, Transport, Rent, Dining          | Yes (as "Categories")     |
| **Equity**    | Credit         | Opening balances, Retained savings          | Hidden (system)           |

Users only ever see friendly names. Underneath, each is a ledger account with a stable ID, type, currency and normal-balance rule.

### 7.2 Posting rules

- Every economic event creates a **journal entry** containing ≥2 **postings**, where `Σ debits = Σ credits` per currency.
- Postings are **immutable**. Corrections are made by posting a **reversing entry** plus a new entry — exactly as in real accounting. This preserves the audit trail.  
  |  |  |  |  |  |  |  
  | --- | --- | --- | --- | --- | --- |
- Each posting carries: `entry_id`, `account_id`, `amount` (minor units, integer), `currency`, `direction` (D/C), `booked_at`, `value_date`, `source` (bank_feed | sms | receipt_ocr | manual | recurring | transfer_match), `confidence`, `merchant_id`, `raw_ref`.
- **Transfers are not income or expense.** Moving ¥500 from checking to savings debits Savings and credits Checking; both are assets, so net worth is unchanged. This is the single most common bug in consumer finance apps and we design it out.

### 7.3 Standard event templates

| User action                       | Debit                              | Credit                             |
| --------------------------------- | ---------------------------------- | ---------------------------------- |
| Card purchase ¥45 at a café       | Expense: Dining 45                 | Asset: Credit card 45              |
| Salary ¥12,000                    | Asset: Checking 12,000             | Income: Salary 12,000              |
| Pay credit card bill              | Liability: Card 800                | Asset: Checking 800                |
| Transfer to savings               | Asset: Savings 500                 | Asset: Checking 500                |
| Split dinner with partner         | Asset: Receivable-from-partner 120 | Expense: Dining 120                |
| Partner reimburses                | Asset: Checking 120                | Asset: Receivable-from-partner 120 |
| Accrue monthly rent (due, unpaid) | Expense: Rent 4,000                | Liability: Accrued rent 4,000      |

*Every row above also carries an `instrument_id` on the asset/liability leg — that is what makes "which bank" answerable. The same purchase on a DBS card vs a Visa card produces an identical set of postings with different instrument attribution, so source reporting never contaminates the ledger.*



### 7.4 Derived views

| View              | Derivation                                                           |
| ----------------- | -------------------------------------------------------------------- |
| Account balance   | Σ postings on that account                                           |
| Instrument balance| Σ postings on the instruments linked to that instrument's account    |
| Net worth         | Σ assets − Σ liabilities (all currencies, converted at display rate) |
| Monthly cash flow | Income postings − Expense postings (transfers excluded)              |
| Category spend    | Σ expense postings per category, net of refunds; rolls up to parent  |
| Source spend      | Σ postings grouped by `instrument_id`, per category or in total      |
| Budget remaining  | Budget − (category spend + committed recurring + accruals)           |
| Runway            | Liquid assets ÷ trailing-90-day average burn                         |

### 7.5 Data integrity guarantees

- **Invariant I1:** every journal entry balances to zero. Enforced at write time; a nightly job re-verifies and alerts.
- **Invariant I2:** no posting may reference a closed period without an adjustment flag.
- **Invariant I3:** deleting anything user-visible creates a reversing entry, never a hard delete.
- **Invariant I4:** balances are always computed, never stored as a mutable field (a materialised cache is allowed, but must be rebuildable from postings).

### 7.6 Periods & reconciliation

- Books close monthly. A closed month is read-only except for **adjustment entries** which are visibly tagged.
- Reconciliation flow: for each asset/liability account, the user (or the auto-matcher) confirms `ledger balance = statement balance`. Unmatched items surface as a friendly "3 things need a look" task.

---

## 8. Feature Requirements

Priorities: **P0** = MVP blocker, **P1** = v1.0, **P2** = later.

### 8.1 Auto-capture & ingestion (P0)

**FR-1 Bank & card connections.** Connect accounts via aggregator (Plaid/Tink/TrueLayer/Basiq by region). Store only tokens; never credentials. Incremental sync every 4h + on app foreground.

**FR-2 Notification & SMS parsing.** On-device parser for bank push notifications and SMS alerts. Regex + on-device classifier extract amount, merchant, instrument, timestamp. **Requires explicit OS notification-access permission and a plain-language explainer.** Raw messages never leave the device; only structured fields sync.

**FR-3 Receipt & statement OCR.** Photo a receipt → extract total, merchant, date, line items. Statement PDF/CSV import with column mapping and dedupe.

**FR-4 Recurring detection.** Detect subscriptions and bills from ≥2 occurrences with stable amount/merchant; propose as recurring rules with next-due dates.

**FR-5 Deduplication.** When the same purchase arrives from both a card feed and a notification, collapse into one entry using amount + time-window + merchant fuzzy match. Confidence-scored; low-confidence pairs surface as a merge prompt.

**FR-6 Manual entry, fast path.** 3-tap entry: amount pad → suggested category chips → done. Optional note/photo.

**Acceptance:** a card purchase made with the app backgrounded appears in the ledger within 60s (notification path) or 4h (bank sync path), correctly categorised ≥85% of the time, with no duplicate.

### 8.2 Smart classification (P0)

**FR-7 Merchant normalisation.** "SQ *BLUE BOTTLE 4412" → merchant *Blue Bottle Coffee* → category *Dining / Coffee*.

**FR-8 Learning loop.** Every user correction is stored as a rule (`merchant → category`, `amount range`, `account`) and applied to future matches. One correction should fix all future occurrences.

**FR-9 Confidence & review queue.** Postings below a confidence threshold enter a "Needs a look" queue with swipe-to-confirm/correct. The queue must be clearable in <60s.

**FR-10 Split transactions.** One purchase → multiple categories (e.g. supermarket run split into Groceries / Household / Pet). Splits must still balance.

**Acceptance:** after 30 days of use, ≥80% of new transactions are auto-categorised correctly with no user action.

### 8.2a Category management (P0)

Users must be able to shape the taxonomy to their own life — not accept a fixed list of 12 generic buckets.

**FR-10a Create custom categories.** Settings → Categories → **+ New**. User picks type **Expense** or **Income** first (this is immutable after creation), then supplies name, colour, icon/glyph, and an optional parent category. Under the hood a new `Expense` or `Income` ledger account is provisioned immediately.

**FR-10b Two-level hierarchy.** Each type supports a two-level tree, e.g. `Food & Drink → Coffee`, `Income → Freelance → Design`. Parents are grouping-only and cannot receive postings directly; only leaf categories can be posted to. This keeps the ledger clean and makes roll-ups unambiguous.

**FR-10c Category editor fields.**

| Field | Required | Notes |
|---|---|---|
| Type | Yes | Expense / Income. Locked after creation (changing it would corrupt historical aggregates) |
| Name | Yes | Unique within its type, case-insensitive, max 40 chars |
| Parent | No | Must be same type; max depth 2 |
| Colour | No | Defaults from a 12-swatch palette drawn from the Google four + tonal variants |
| Icon | No | Defaults to the parent's icon, else a type default |
| Monthly limit | No | If set, creates a linked budget (FR-18) |
| Include in reports | No | Exclude e.g. `Transfers` or `Reimbursements` from spend totals |
| Archived | — | System-managed, not user-edited |

**FR-10d Rename & re-icon.** Free at any time; historical postings keep their `category_id`, so renaming never rewrites history — the new name simply displays everywhere.

**FR-10e Merge categories.** Pick two categories of the same type → all postings move to the target, the source is archived. Must be reversible for 24h via an undo that re-splits on the original `posting_id` mapping. Prevents duplicate-category sprawl ("Coffee", "Coffees", "Coffee Shop").

**FR-10f Archive, never delete.** A category with postings cannot be deleted — only archived. Archived categories disappear from pickers but remain in reports and exports for their historical period. A category with zero postings may be hard-deleted.

**FR-10g Reorder & pin.** Drag to reorder; pinned categories appear first in the quick-entry chip row and the Home carousel.

**FR-10h Default seed set.** On onboarding, provision ~14 expense and 4 income categories (Housing, Groceries, Transport, Dining, Health, Shopping, Bills, Subscriptions, Travel, Education, Gifts, Pets, Personal Care, Other / Salary, Freelance, Interest, Gifts received). All editable, all archivable. **"Other" cannot be archived** — it is the fallback for unclassified postings.

**FR-10i Category picker behaviour.** The chip row ranks by recency + frequency for that merchant, then by global usage. Typing filters instantly. A "Create 'X'" affordance appears inline when the typed name matches nothing.

**Acceptance:** a user can create a custom expense category, assign it to a transaction, and see it roll up into its parent's total in the monthly report — all within 30 seconds and without leaving the entry flow.

### 8.2b Source attribution — "which bank did this come from?" (P0)

Every posting must answer *where the money physically moved from*, not just *what it was for*. This is a first-class data requirement, not a display detail.

**FR-10j Instrument-level source on every posting.** Each posting records the **instrument** it settled against: the specific bank account, card, e-wallet, or cash pocket. The instrument carries institution name, masked account number (last 4), account type, and the connection it arrived through. Surfaced in the UI as a **source badge** on every transaction row: e.g. `DBS ••4821` for a bank account or `Visa ••3390` for a card, each preceded by a small institution glyph.

**FR-10k Source is distinct from category.** Category answers *what for* (Dining); source answers *from where* (which card). Both are mandatory filters and both are shown together on the detail screen. The two must never be conflated in the data model — a common failure in budgeting apps that stuff the bank name into a note field.

**FR-10l Multi-bank dashboard.** A dedicated **Sources** screen listing every connected instrument with: current balance, month-to-date in/out, transaction count, last sync time, connection health, and a sparkline. Tap → filtered ledger for that instrument only.

**FR-10m Filter and group by source.** The Activity timeline supports filtering by instrument, institution, and account type; and grouping by either category or source — so a user can see "all Dining across every card" *or* "everything that hit the DBS account this month".

**FR-10n Source breakdown in reports.** Monthly review and category drill-downs show a source split — e.g. *Groceries ¥1,840: DBS card ¥1,100 (60%), Cash ¥440 (24%), Wallet ¥300 (16%)*. Answers the real question: *"am I overspending on the card or in cash?"*

**FR-10o Manual & cash instruments.** Users can create instruments that have no bank connection: `Cash (wallet)`, `Cash (home)`, a prepaid card, a friend's IOUs. These behave identically for attribution but are labelled **manual** and never show a sync status.

**FR-10p Source correction.** If a notification parse attributes a purchase to the wrong card, the user can re-point the posting to the correct instrument in one tap. The correction feeds a rule (`merchant + last-4 → instrument`) so future matches self-correct.

**FR-10q Instrument lifecycle.** Instruments can be archived (closed account) without losing history. Balances remain in net worth for closed periods but are excluded from "available balance" and safe-to-spend going forward.

**FR-10r Privacy scoping.** Instrument visibility follows space permissions — a shared household space can see shared instruments but not a member's private account. Masked numbers only; full account numbers are never stored or displayed.

**Acceptance:** for any transaction, the user can identify the originating bank/card in ≤1 tap from the timeline, and can produce a per-institution spending total for any date range in ≤3 taps.

### 8.3 Daily experience (P0)

**FR-11 Home ("Today").** One hero number (safe-to-spend or net change this month), a friendly character reacting to it, today's transactions, and at most 2 suggestion cards. No dashboard wall.

**FR-12 Activity timeline.** Reverse-chronological postings grouped by day, with merchant glyphs, category chips, and running daily total. Search and filter by account, category, amount, merchant.

**FR-13 Transaction detail.** Amount, merchant, time, account, category, split, source badge ("from your bank" / "you added this"), and **"Why this category?"** explainer. Edit, split, re-categorise, exclude, mark as transfer.

**FR-14 Quick actions.** Floating action button: Add expense, Add income, Transfer, Scan receipt, Ask a question.

### 8.4 Accounts, balances & net worth (P0)

**FR-15 Accounts hub.** Cards for each asset and liability, grouped, with balances and a sparkline. Tap → account ledger.

**FR-16 Net worth.** A single number with trend, plus a stacked area chart of assets vs liabilities over time. Drill into any point to see what changed.

**FR-17 Balance correction.** "My balance is wrong" flow → enter the real balance → app posts an `Equity: Balance adjustment` entry so the ledger stays balanced. Never silently overwrite.

### 8.5 Budgets & goals (P1)

**FR-18 Envelope-lite budgets.** Per-category monthly limits with a progress ring. Show *committed* (recurring + accruals) vs *spent* vs *remaining*.

**FR-19 Safe-to-spend.** Daily allowance = (budget remaining − upcoming committed) ÷ days left. The single most-loved number in the app; must be conservative and explainable.

**FR-20 Goals.** Target amount + date; auto-computed required monthly contribution; progress character that celebrates milestones. Goal funding is a transfer to a savings account or virtual envelope.

**FR-21 Subscriptions view.** All recurring charges, monthly total, next charge dates, price-increase flags, and cancel guidance.

### 8.6 Shared finances (P1)

**FR-22 Shared spaces.** Create a household/space; invite by link. Roles: Owner, Member, Viewer.

**FR-23 Split & settle.** Mark any posting as shared → choose split rule (equal, %, custom) → app creates a receivable/payable and tracks who owes whom. One-tap "settle up" posts the transfer.

**FR-24 Per-member visibility.** Members can hide personal accounts from a space; shared accounts are visible to all members.

### 8.7 Insight & review (P1)

**FR-25 Monthly review.** A swipeable, story-style recap: what came in, what went out, biggest movers, what changed vs last month, one gentle suggestion. Generated from ledger aggregates, never hardcoded.

**FR-26 Ask Pennywise (natural language).** "How much did I spend on coffee last month?" → answer + the exact postings used. Every answer is auditable. Powered by a query layer over the ledger, not free-form generation.

**FR-27 Anomaly nudges.** Duplicate charge, subscription price hike, unusual category spike, forgotten trial ending, low balance before a bill.

### 8.8 Trust, export & control (P0)

**FR-28 Full export.** CSV and JSON export of postings, entries, accounts, and a human-readable trial balance. No lock-in.

**FR-29 Audit view.** "Show me the math" for any aggregate: the formula, the postings, the date range.

**FR-30 Privacy controls.** Granular permission states, per-connection disconnect, data deletion with 30-day grace, on-device processing clearly labelled.

---

## 9. UI / Visual Design

### 9.1 Design language — "Google Material, warmed up"

The system is built on **Material 3** (dynamic colour, tonal surfaces, large touch targets, elevation via tonal layers rather than heavy shadows) with a **softened, rounded, illustrated** treatment on top.

**Colour — the Google four, used semantically**

| Token           | Hex                   | Role in product                                       |
| --------------- | --------------------- | ----------------------------------------------------- |
| Blue (primary)  | `#4285F4`             | Brand, primary actions, assets                        |
| Red             | `#EA4335`             | Expenses, amounts going out, alerts (never "failure") |
| Yellow          | `#FBBC04`             | Goals, highlights, streaks, attention                 |
| Green           | `#34A853`             | Income, savings, positive net change                  |
| Neutral surface | `#FFFFFF` / `#F8F9FA` | Backgrounds                                           |
| Ink             | `#202124`             | Primary text                                          |
| Ink secondary   | `#5F6368`             | Labels, metadata                                      |

Rules: no more than **2 accent colours per screen**; colour always paired with an icon or label (accessibility); dark mode uses tonal variants, not inverted pastels.

> Note on convention: the app uses **green = money in, red = money out** for income/expense semantics. This is a *cash-flow* semantic, not a stock-price semantic, and is labelled explicitly in onboarding so it is never ambiguous.

**Typography.** Google Sans–like geometric sans for headings; system sans for body. Scale: 32/24/20/16/14/12. Amounts use tabular numerals.

**Shape & space.** 16–24px radii, 8pt spacing grid, generous whitespace, cards over tables. Elevation by tonal fill, not drop shadows.

**Motion.** 200–300ms spring transitions; numbers count up; charts draw in; a small bounce on confirmation. Motion is feedback, never decoration.

### 9.2 The cute layer — "Pip"

**Pip** is a small round character (a coin with eyes and stubby arms) that lives in the app.

| Principle           | Implementation                                                                                                               |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Presence, not noise | Pip appears on Home, empty states, milestone moments, and the monthly review. Never on transaction lists.                    |
| Emotion mapping     | Happy (on track), sleepy (no data yet), curious (needs a look), proud (goal hit), calm (overspent — *never* angry or crying) |
| Illustration style  | Flat, rounded, 2px outline, soft pastel fills, no gradients on the character                                                 |
| Micro-copy          | Warm but adult: "Nice — you're ¥340 under your dining budget." Not "Yayyy bestie!!"                                          |
| Accessibility       | Pip is decorative; all information exists in text. Respect reduced-motion.                                                   |


### 9.3 Key screens

| Screen             | Purpose                      | Key elements                                                           |
| ------------------ | ---------------------------- | ---------------------------------------------------------------------- |
| Onboarding         | Get to first insight in <90s | 4 steps: connect or skip → pick 3 goals → set first budget → Pip intro |
| Home / Today       | Daily glance                 | Hero number, Pip, today's postings, 1–2 cards                          |
| Activity           | Find anything                | Timeline, search, filters, source badges                               |
| Transaction detail | Trust & correct              | Amount, split, **source badge + re-point**, "why this category", audit |
| Accounts           | Balances & net worth         | Account cards, net-worth chart, reconcile prompt                       |
| **Sources**        | **Which bank / card**        | **Instrument cards: institution, ••last4, balance, MTD in/out, sync health** |
| **Categories**     | **Shape your taxonomy**      | **Expense/Income tabs, 2-level tree, drag-reorder, pin, create/merge/archive** |
| Budgets            | Plan vs actual               | Rings, committed vs spent, safe-to-spend                               |
| Goals              | Motivation                   | Progress characters, contribution plan                                 |
| Review             | Reflection                   | Story-style monthly recap                                              |
| Space (shared)     | Household                    | Members, balances owed, settle up                                      |
| Settings           | Control                      | Connections, **categories**, sources, privacy, export, appearance       |

### 9.4 Accessibility

- WCAG 2.2 AA minimum; contrast ≥4.5:1 for text, ≥3:1 for UI.
- Full screen-reader support with meaningful labels on every amount ("45 yuan, dining, paid with Visa").
- Dynamic type to 200%; layouts must not clip amounts.
- Colour-blind safe: every semantic colour has an icon/shape partner.
- Reduced-motion mode disables Pip animation and chart draw-ins.

---

## 10. User Flows

### 10.1 First-run (target: 90 seconds to value)

1. Welcome → Pip waves → "Let's see where your money actually goes."
2. Choose path: **Connect a bank** (fast, recommended) / **Add manually** / **Import a statement**.
3. On connect: accounts detected → user confirms which to include.
4. Backfill 90 days → classification runs → "We found 214 transactions. 187 are sorted."
5. Set 3 categories that matter → set a soft monthly cap on each.
6. Home appears with a real number. Pip: "That's your month so far."

*Escape hatch at every step. No account creation required before step 4.*

### 10.2 The daily loop

Open app → Home shows safe-to-spend → user buys coffee → notification parsed → posting created, auto-categorised → optional swipe to confirm → weekly, a gentle summary card.

### 10.3 Correction loop

User sees "Dining ¥380" → taps → "That was groceries" → app re-categorises, creates a rule for that merchant, and updates all past matches (with an undo banner).

### 10.4 Split & settle (household)

Posting marked shared → split 50/50 → receivable created → partner sees "You owe ¥120" → taps Settle → transfer posted → both ledgers balance.

### 10.5 Month close

On the 1st, the previous month closes → Review story generated → Pip presents highlights → user can post adjustments → month locks.

### 10.6 Create a custom category

Settings → Categories → **+** → choose **Expense** → name "Ceramics" → pick parent `Shopping` (or none) → choose colour + icon → optionally set a monthly limit → Save. The category appears immediately in the entry chip row and in the current month's report under its parent.

*Shortcut: during entry, type a name that doesn't exist → "Create 'Ceramics'" appears inline → one tap creates and assigns it, no settings visit required.*

### 10.7 Check which bank a purchase came from

Activity → any transaction row already shows the source badge (`DBS ••4821`). Tap the row → detail shows **Paid from: DBS Savings ••4821** with a "change" control. To see the whole picture: Activity → filter **Source: DBS ••4821** → month-to-date total, or Sources → tap the instrument card → its complete ledger. To compare: Review → Groceries → **By source** shows the split across every card and cash.

---

## 11. Data Model (high level)

```
User ─┬─ Space ─┬─ Membership(role)
      │         └─ Account ── Posting ── JournalEntry
      │              │            │
      │              │            ├─ Category (Expense/Income account, self-referencing parent)
      │              │            ├─ Merchant
      │              │            └─ Instrument  ← "which bank/card"
      │              └─ Connection(bank) ── Instrument
      ├─ Rule(merchant→category | merchant+last4→instrument)
      ├─ Budget
      ├─ Goal
      └─ Device(notification parser)
```

**Key entities**

| Entity         | Critical fields                                                                                                   |
| -------------- | ----------------------------------------------------------------------------------------------------------------- |
| `Account`      | id, space_id, type(asset/liability/income/expense/equity), name, currency, institution, is_hidden, normal_balance |
| `Instrument`   | id, space_id, account_id, institution_name, masked_number(last 4), kind(bank/card/wallet/cash/manual), connection_id, sync_status, is_archived |
| `Category`     | id, space_id, type(expense/income), name, parent_id, colour, icon, include_in_reports, is_archived, is_system |
| `JournalEntry` | id, booked_at, value_date, source, confidence, status(posted/reversed), reversal_of                               |
| `Posting`      | id, entry_id, account_id, **instrument_id**, amount_minor(int), direction, currency, merchant_id, category_id, memo, period_id |
| `Rule`         | id, matcher(merchant/pattern), target_category, target_instrument, priority, created_by                          |
| `Budget`       | id, category_id, period, limit_minor, rollover(bool)                                                              |
| `Goal`         | id, target_minor, target_date, funded_by_account_id                                                               |
| `Period`       | id, month, status(open/closed), closed_at                                                                         |

**Instrument vs Account — why both.** `Account` is the *ledger* concept (an asset or liability that holds value). `Instrument` is the *physical* concept (the specific bank card you tapped). One bank relationship may expose several instruments sharing an account, and a cash instrument has no bank at all. Postings point at the instrument so attribution survives account restructuring; the ledger balance is always computed from the account.

**Category integrity.** `Category.parent_id` must reference a category of the same `type`; depth is capped at 2; only leaf categories (`no children`) may be referenced by a posting. `is_system = true` marks the un-archivable "Other" fallbacks.

**Non-functional:** amounts stored as integers in minor units; all timestamps UTC; every mutation emits an event for audit; soft-delete only.


---

## 12. Technical Architecture (summary)

| Layer          | Choice                                                                                         | Rationale                                |
| -------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------- |
| Client         | React Native (Expo) + Reanimated; Material 3 token system                                      | One codebase, native notification access |
| Local store    | SQLite + sync queue                                                                            | Offline-first; ledger works on a plane   |
| API            | GraphQL (or REST) over a typed service layer                                                   | Flexible views over one ledger           |
| Ledger service | Postgres, append-only `postings` table, double-entry enforced in a transaction                 | Invariant I1 at the storage boundary     |
| Aggregation    | Aggregator SDK (Plaid/Tink/TrueLayer/Basiq)                                                    | Regional coverage                        |
| Classification | On-device small model for notification parsing; server-side merchant normaliser + rules engine | Privacy + accuracy                       |
| NL query       | Constrained query planner over ledger schema (not free generation)                             | Auditable answers                        |
| Infra          | Managed Postgres + read replica, queue (SQS/PubSub), object storage for receipts               | Standard, cheap to operate               |
| Security       | Encryption at rest & in transit, tokenised bank links, per-space access control, SOC 2 roadmap | Non-negotiable for finance               |

---

## 13. Success Metrics

### 13.1 North star

**Weekly Reconciled Users (WRU)** — users who, in a given week, have ≥1 auto-captured transaction *and* an unreconciled-item count of zero. This captures both automation and trust.

### 13.2 Metric tree

| Layer       | Metric                             | MVP target | v1.0 target |
| ----------- | ---------------------------------- | ---------- | ----------- |
| Acquisition | Install → connected/manual account | 55%        | 65%         |
| Activation  | First insight in session 1         | 60%        | 75%         |
| Engagement  | D7 / D30 retention                 | 25% / 12%  | 35% / 20%   |
| Automation  | Auto-capture coverage              | 80%        | 90%         |
| Accuracy    | Auto-categorisation precision      | 80%        | 88%         |
| Trust       | Manual corrections per 100 txns    | <12        | <7          |
| Attribution | Postings with a resolved instrument| 95%        | 99%         |
| Attribution | Users filtering by source monthly  | 20%        | 40%         |
| Taxonomy    | Users with ≥1 custom category      | 25%        | 45%         |
| Habit       | Sessions per week                  | 2.5        | 4           |
| Value       | Users viewing monthly review       | 40%        | 60%         |
| Social      | Spaces with ≥2 active members      | 10%        | 25%         |

### 13.3 Guardrails

- Zero tolerance: any ledger imbalance incident (target 0).
- Crash-free sessions ≥99.5%.
- p95 app cold start <1.8s.
- Support tickets about "wrong balance" <0.5% of MAU/month.

---

## 14. Release Plan

| Phase                      | Scope                                                                 | Duration | Exit criteria                                       |
| -------------------------- | --------------------------------------------------------------------- | -------- | --------------------------------------------------- |
| **M0 — Ledger core**       | Double-entry engine, accounts, manual entry, activity, detail, export | 4 weeks  | Invariants hold under fuzz tests; 50 internal users |
| **M1 — MVP (closed beta)** | Bank connect, notification parsing, classification, **custom categories**, **instrument attribution**, Home, net worth | 6 weeks  | 90% capture, 80% precision, 95% instrument coverage, 200 beta users |
| **M2 — v1.0 (public)**     | Budgets, safe-to-spend, goals, **Sources screen + source breakdowns**, review, subscriptions, Pip polish | 6 weeks  | D30 ≥18%, store launch                              |
| **M3 — Household**         | Shared spaces, split & settle, roles                                  | 4 weeks  | 15% of users in a space                             |
| **M4 — Insight**           | Ask Pennywise, anomaly nudges, web read-only                          | 6 weeks  | 30% of MAU use NL query monthly                     |

---

## 15. Risks & Mitigations

| Risk                                        | Likelihood | Impact | Mitigation                                                                                                     |
| ------------------------------------------- | ---------- | ------ | -------------------------------------------------------------------------------------------------------------- |
| Aggregator coverage gaps by region          | High       | High   | Multi-aggregator abstraction; notification + OCR as first-class fallback; never make bank link mandatory       |
| Classification accuracy disappoints         | Medium     | High   | Rules engine + fast learning loop; make correction delightful; measure precision weekly                        |
| Perceived as "too accounting-y"             | Medium     | High   | Progressive disclosure; nothing technical in default UI; usability-test the detail screen with non-accountants |
| Cute design reads as unserious for money    | Medium     | Medium | Warm-not-childish copy guidelines; test trust perception in user research; offer a "quiet" theme               |
| Privacy concerns over notification access   | High       | High   | On-device parsing only, visible indicator, plain-language explainer, easy revoke                               |
| Regulatory (data, financial advice)         | Medium     | High   | No advice framing; legal review per market; data residency; explicit consent records                           |
| Scope creep toward full business accounting | High       | Medium | Non-goals enforced in review; business features behind a separate future product                               |
| Trust incident (wrong balance shown)        | Low        | Severe | Invariant checks, nightly verification, always show "as of" timestamps, fast correction path                   |
| Instrument mis-attribution (wrong card)     | Medium     | High   | Confidence-scored matching on last-4 + amount + time; one-tap re-point; rule learns from correction            |
| Category sprawl / duplicate categories      | High       | Medium | Merge tool with 24h undo; archive-not-delete; onboarding suggests merge when near-duplicates are detected      |
| Custom categories break report consistency  | Medium     | Medium | Type locked at creation; merges remap postings atomically; archived categories persist in historical reports    |

---

## 16. Open Questions

1. **Bank-link-first or notification-first onboarding?** Bank link is higher coverage but has drop-off; notifications are instant but need permission trust. → A/B in beta.
2. **How much accounting do we expose?** A "Trial balance" in settings for power users, or never?
3. **Free vs paid split.** Hypothesis: free for capture + budgets; paid for spaces, NL query, multi-currency, export automation. Needs pricing research.
4. **Multi-currency in v1?** Tracking yes, but do we do FX gain/loss postings or display-only conversion?
5. **Cash handling.** Do we support a "cash wallet" with quick-add, and how do we stop it becoming a manual-entry graveyard?
6. **Accruals for beginners.** Do we show rent as accrued (correct) or on payment date (intuitive)? Proposal: intuitive by default, correct under the hood.
7. **Pip's limits.** How much personality before it feels like a toy? Usability test 3 personality levels.
8. **Category depth.** Is 2 levels enough, or do users want 3 (`Food → Eating out → Coffee`)? Ship 2, watch merge/split behaviour.
9. **Auto-created categories.** When the classifier sees a repeated unmatched merchant, should it propose a new category, or always fall back to "Other"? Proposal: propose, never auto-create.
10. **Instrument vs account display.** Do we show the bank account or the specific card by default on transaction rows? Proposal: card on cards, account on bank transfers, switchable in settings.

---

## 17. Appendix — Glossary

| Term                | Meaning in this product                                        |
| ------------------- | -------------------------------------------------------------- |
| **Posting**         | A single debit or credit line against one account              |
| **Journal entry**   | A balanced group of ≥2 postings describing one event           |
| **Double-entry**    | Every event affects ≥2 accounts and balances to zero           |
| **Reconciliation**  | Confirming the ledger matches the real statement               |
| **Committed spend** | Money already promised: recurring bills + accruals             |
| **Safe-to-spend**   | What's genuinely free to spend today without breaking a budget |
| **Space**           | A shared financial container (household, couple, flatmates)    |
| **Runway**          | Months of survival at current burn rate                        |
| **Category**        | A user-facing name for an Expense or Income ledger account; two levels deep |
| **Instrument**      | The specific bank account, card, wallet or cash pocket money moved from |
| **Source badge**    | The UI chip showing an instrument on a transaction (`DBS ••4821`) |
| **Attribution**     | Recording *which instrument* a posting settled against           |
| **Merge**           | Consolidating two categories of the same type into one, remapping postings |
| **Archive**         | Retiring a category/instrument so it leaves pickers but keeps history |
