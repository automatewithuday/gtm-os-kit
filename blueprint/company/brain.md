# Company Brain

<!-- The five things every agent must find here before it runs a list or sends anything
     for this client. Filled by the company-brain skill. A check that fails blocks the
     first paid run and the first send. Rerun on the first of every month. -->

**Last checked:** {{date}} by {{who}}
**Verdict:** {{ready | not ready: check N fails}}

## 1. Fit and exclusion rules, signed

- Where the rules live: {{config/rules.yaml | company/overview.md + company/rules.md}}
- Signed by {{owner}} on {{date}}
- Rulings recorded: {{yes, under decisions | the "decided by" lines below each rule}}
- Result: {{pass | fail: what is missing}}

## 2. Do not contact

- Customers and open conversations are in: {{exclusion list name | sequencer suppression list + CRM}}
- Last loaded: {{date}}
- Result: {{pass | fail}}

## 3. Hold on stale proof

- Proof is good for {{N}} days ({{hold_after_days | company/rules.md}})
- Result: {{pass | fail}}

## 4. Known accounts

| Account | The right answer | Why the client knows | Last check | Result |
|---------|------------------|----------------------|------------|--------|
| {{account}} | {{in / out / hold}} | {{customer, lost deal, obvious fit}} | {{date}} | {{same / differs: how}} |
| {{account}} | | | | |
| {{account}} | | | | |
| {{account}} | | | | |
| {{account}} | | | | |

- Where they are checked: {{a list marked golden, monthly alert | this table, by hand}}
- Result: {{pass | fail}}

## 5. Proposals

| Filed | Rule | From → To | Evidence | Decision | By, on |
|-------|------|-----------|----------|----------|--------|
| {{date}} | {{rule}} | {{a → b}} | {{what moves, replay runs}} | {{open / accepted / rejected}} | {{owner, date}} |

- Where they are filed: {{rule_proposals | this table}}
- Result: {{pass | fail: an open proposal older than a month, or a correction nobody filed}}
