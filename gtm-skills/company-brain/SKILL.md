---
name: company-brain
description: "The five things a client's GTM brain must hold before any list is run or anything is sent for them: fit and exclusion rules with a signer, a do-not-contact list, a hold rule for stale proof, known accounts checked monthly, and corrections filed as proposals. Use before a client's first paid run or first send, on the first of every month, and whenever someone asks whether a client is ready."
---

# Company Brain

<!--
  WHAT THIS DOES: Checks the five things an agent needs before it runs a list or sends
  anything for a client, writes the result to company/brain.md, and says plainly which
  check fails. A failing check blocks the first paid run and the first send.

  HOW TO USE: "Run the company-brain check for {{client}}." Before a client's first list
  run or first send, and again on the first of every month.
-->

If an agent runs any part of GTM without these five, it is guessing. This skill makes them the entry bar for every client.

## When to Use

- Before a client's first paid run (enrichment, signals, contacts) and before the first send
- On the first of every month, for every active client
- When someone asks "is this client ready?" or "why did we email that account?"
- After a correction: a wrong account, a missed account, a rule that fired too often

## The Five Checks

| # | Check | Passes when | Signal-system clients (the Aybee-type repo) | Other clients |
|---|-------|-------------|----------------------------------------------|---------------|
| 1 | **Fit and exclusion rules, signed** | The rules that decide who is in and who is out are written down, with who approved them and when, and each number carries its reasoning | `config/rules.yaml` and `contacts.yaml` say `status: approved` with `approved_by` and `approved_at`; `decisions` records the rulings; `pnpm aybee doctor` shows `✓ decisions` | `company/overview.md` holds the ICP, `company/rules.md` the exclusions, each with a "decided by, on" line |
| 2 | **Do not contact** | Current customers and open conversations are loaded where the system reads them, not in someone's head | An exclusion list is uploaded (`import-list --kind exclusion`); excluded companies never qualify | The sequencer's suppression list and `company/accounts.md` name them; the CRM is connected |
| 3 | **Hold on stale proof** | Nothing is sent on evidence older than an agreed number of days | 30 days, or `scoring.hold_after_days` in `rules.yaml`; a held account leaves `outreach_ready` until it is read again | A line in `company/rules.md`: "proof older than N days is re-checked before a send" |
| 4 | **Known accounts, checked monthly** | At least five accounts whose right answer the client knows, and a monthly rerun that reports any drift | A list marked `golden` after it ran; the monthly check alerts in Slack when the rules decide differently | The table in `company/brain.md`, rerun by hand on the first of the month and dated |
| 5 | **Corrections become proposals** | A correction is filed with its evidence and decided by the owner; an agent never rewrites its own rules | `pnpm aybee propose` files it in `rule_proposals`; the owner sets `decision_note`, then `status` | The proposals table in `company/brain.md`; the owner writes the decision beside it |

## Steps

1. **Read what is there.** `company/brain.md` if it exists, `company/rules.md`, `company/overview.md`, `company/accounts.md`. For a signal-system client, run `pnpm aybee doctor` in that repo and read its `decisions` line.
2. **Walk the five checks, one at a time.** For each, say what you found and whether it passes. Ask only for what is missing: who signed the rules, which list holds the customers, how many days proof is good for, which five accounts the client would bet on, where the last correction went.
3. **Write `company/brain.md`** from `blueprint/company/brain.md`: pass or fail per check, the evidence (a file, a table, a command's output), today's date and who answered.
4. **Say the verdict in one line.** All five pass: the client is ready. Any fails: name it and say that no list is run and nothing is sent until it passes. Do not soften it.
5. **Monthly:** rerun step 2 for checks 1, 4 and 5 (the signer and the rulings still stand, the known accounts still decide the same way, open proposals are decided), update the date in `company/brain.md`, and report drift.

## Rules

- Never fill a check in for the client. A check with no evidence fails.
- Never edit a client's rules yourself. A change is a proposal, decided by the owner.
- Never send, and never start a paid run, for a client whose brain fails a check.
