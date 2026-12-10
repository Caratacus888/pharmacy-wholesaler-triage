# Pharmacy wholesaler enquiry triage

**Live demo:** https://caratacus888.github.io/pharmacy-wholesaler-triage/

A concept showing how AI could help a medicine wholesaler's customer-service team. Claude reads every message from pharmacies and turns it into structured data. Fixed rules then match it to the right pharmacy account, route it to the right team and draft a reply that asks only for what's missing.

> **Concept only.** The wholesaler, pharmacies, accounts and messages are all fictional. It is not affiliated with any real company.

![The triage demo: an urgent patient request routed straight to the Urgent desk](docs/screenshot.png)

## The problem

A wholesaler's shared inbox mixes very different requests: a patient who needs medicine today, missing or damaged stock, invoice queries, new pharmacies wanting an account, and supplier marketing. Messages often leave out key details like the account number or order reference. Sorting it all by hand is slow, and the urgent ones can sit in the queue with everything else.

## How it works

```
Message ─▶ Claude reads it ─▶ Account check ─▶ Fixed rules route it ─▶ Draft reply + team alert
           (structured JSON)   (data quality)    (and flag anything      (asks only for what's
                                                   uncertain)              missing; a person approves)
```

1. **AI reads, it doesn't decide.** Claude extracts the category, pharmacy, account number, contact, order reference, products, whether a patient is waiting, and its confidence.
2. **Account check (data quality).** Matches on account number, then the pharmacy's email domain (personal email providers are skipped). A name-only match is a *possible* match and is flagged for a person to confirm, so nothing is linked to the wrong account.
3. **Fixed rules route it:**

| Message | Goes to |
|---|---|
| A patient needs medicine soon | **Urgent desk**, alerted to phone the pharmacy straight away |
| Missing, wrong or late items; product questions | Customer Service |
| Damaged, wrong or short-dated stock | Returns & Credits |
| Invoices and payments | Accounts |
| A pharmacy wanting to open an account | New Accounts |
| Supplier marketing | Filed; nobody disturbed |

Anything with an unconfirmed account or low AI confidence is flagged for a person to check. A second message about the same order from the same pharmacy is **linked to the existing request** rather than opening a duplicate.

4. **Stock check.** Products mentioned are looked up in a mock product list (in stock, low or out), shown to the team for information. Stock is never promised automatically.
5. **Act.** The team gets a short alert with the key facts, and an acknowledgement is drafted asking only for missing details (account number, order reference, products and quantities).

## Data & quality view

The **Data & quality** tab turns every triaged message into a clean row in an `enquiries` table and shows:

- **Data-quality KPIs:** how many messages matched an account, how many were missing key details, how many were flagged, and duplicates caught.
- **Charts:** requests by team, and why messages get flagged.
- **Example SQL** run against the table, such as requests per team (`GROUP BY`), pharmacies missing details, unconfirmed accounts, and duplicate orders (`HAVING COUNT(*) > 1`).
- **Export to CSV**, ready for Power BI or a spreadsheet.

## Safeguards

- **A person approves every reply** before it's sent.
- **No promises.** Replies are built from templates and never promise stock, delivery times, credits or prices; a final check blocks any that do.
- **Urgent patient needs always go to a person**, never just a queue.
- **No guessing on accounts.** Partial matches always go to a person.

## Tested

Each of the 11 sample messages has an agreed expected outcome (team, account match, whether it's flagged, and whether it's a duplicate). The **Run tests** button checks them all: 11/11 pass.

## Trying it

Open the [live demo](https://caratacus888.github.io/pharmacy-wholesaler-triage/), press **Run triage**, then click any message. The team tabs show what each team receives, and **Show AI output** shows Claude's raw JSON. The sample AI readings were generated in advance by Claude using the prompt in the page; the account check, routing, replies and tests all run live.

## Built with

One self-contained HTML/JavaScript page, no build step. The AI step uses Claude. The same pattern runs in [n8n](https://github.com/Caratacus888/ai-enquiry-triage) or Microsoft Power Automate.

---

Built by [Liam Repiso](https://github.com/Caratacus888) with Claude Code. Adapted from my [AI enquiry triage](https://github.com/Caratacus888/ai-enquiry-triage) prototype.
