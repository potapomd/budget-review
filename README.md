# budget-review

The question channel between the ČSOB budget pipeline on the Raspberry Pi and
Claude. The Pi is not reachable from outside the house, so uncertain
transactions are left here to be answered, and the answers are collected here
to be applied.

Nothing in this repo is a source of truth. It is a letterbox.

## What is in here

| File | Written by | Purpose |
|---|---|---|
| `review_queue.json` | the Pi | the open questions — transactions it would not guess at |
| `status.json` | the Pi | one line of run status: when, how many rows, which months |
| `categories.json` | the Pi | the valid category list, so answers can be checked against it |
| `answers.csv` | Claude | the answers, waiting to be applied |
| `applied/<stamp>.csv` | the Pi | answers files after they have been applied — audit trail |

## What deliberately never arrives here

The ledger, the account balances, the Excel workbook and the dashboard all
stay on the Pi. Only the open questions travel, and only these fields of them:

    transaction_id, date, account, amount, merchant,
    guess_category, guess_subcategory, reason

That is a whitelist in `budget/sync_git.py`, not a filter — a new field added
to the queue cannot start leaking by accident. In a normal month this is a
handful of rows.

## How a month goes

1. **06:00 daily** — `inbox-fetcher` checks the mailbox and drops any ČSOB
   statement XML into `/opt/budget/inbox`.
2. **07:20 daily** — the budget run checks its gate. It works on the 2nd
   working day of the month, then retries every morning until the month's rows
   are actually in the ledger, so a late statement cannot be missed.
3. That run **pulls this repo first**. If `answers.csv` is here, it is applied
   and moved to `applied/`, so it is never applied twice.
4. The run then **pushes** the fresh `review_queue.json` and `status.json`.
5. **7th of each month, 08:38** — a scheduled Claude task reads this repo and
   asks about anything in the queue. No phone notification; it waits to be
   opened.
6. The answers are committed back here as `answers.csv`, and the next daily run
   applies them.

An answer also corrects history: rules are re-applied to the whole ledger on
every run, so answering a question today fixes the earlier years too.

## The answer format

```csv
transaction_id,category,scope
finsta-309424477-11-6267,Potraviny,keyword:scuk
finsta-306382945-12-8633,Sport a volný čas,once
```

`category` must be a key of `categories.json`. `scope` is one of:

| scope | teaches |
|---|---|
| `once` | this transaction only |
| `merchant` | every transaction from the same merchant, past and future |
| `keyword:X` | every transaction whose text contains `X` |

**Prefer `keyword:` with a distinctive brand stem.** Two reasons, both learned
the hard way:

- A merchant key embeds the bank's truncation — `gymbeamkoshice - mes` — so it
  misses when the bank truncates differently next month, and the question comes
  back.
- A merchant key is **direction-blind**. Money flowing both ways with the same
  person is one merchant but two categories: an inbound loan repayment and an
  outbound standing order both carry the same name, so a merchant rule relabels
  the wrong one across the entire history. Keying on the payment message
  instead (`keyword:klavir`) catches only the right leg.

Keep stems distinctive. A short generic stem substring-matches everything, so
`fuel` is unsafe where `fuel praha` as a merchant key is fine.

Use `once` when the answer is only true this time — cash taken from an ATM and
spent on one specific thing. Teaching that as a rule would file next month's
withdrawal wrongly and silently.

## Switching it off

Delete the `git_sync` block from `/opt/budget/config.json`. The Pi keeps
everything local again, with no code change and nothing else to undo.
