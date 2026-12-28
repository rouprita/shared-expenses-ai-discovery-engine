# Codebook: Shared-expense settlement behaviour

## Unit of analysis

A single customer-authored statement or a coherent evidence fragment from a public thread or review. A thread can contain more than one evidence unit, but the source-level roll-up counts the thread only once. The 20-item golden set contains fragments from 10 consumer-authored items; it is not a sample of 20 people.

## Primary themes

| Code | Definition | Include when | Do not infer |
|---|---|---|---|
| `social_friction` | Asking for money feels awkward, petty, embarrassing, conflict-prone or socially risky. | User delays asking, uses a face-saving excuse, fears judgement, avoids an outing or relationship tension. | Do not infer that all late payers are embarrassed. |
| `memory_attention` | A person forgets, postpones or loses track of an agreed payment. | Explicit forgetting, procrastination, missed follow-up or attention decay. | Do not relabel unwillingness as forgetfulness. |
| `cash_flow_timing` | A person cannot or prefers not to pay until money is available. | Salary timing, month-end liquidity, budget constraint, payment timing. | Do not infer low income from a late payment alone. |
| `willingness_trust` | A person resists, avoids or disputes repayment; trust or reciprocity is in question. | Explicit refusal, avoidance, deletion of a record, repeated non-payment despite follow-up. | Do not assume fraud or bad intent from one delay. |
| `clarity_fairness` | Amounts, participation, item-level fairness or who owes what are unclear or perceived as unfair. | Unequal consumption, unclear amounts, incomplete expense entry, disputes about fair shares. | Do not treat every delay as a calculation problem. |
| `payment_rail_friction` | The payment route itself blocks or delays transfer. | UPI unavailable, wrong account/rail, payment not working, lack of digital payment access. | Do not infer payment-rail failure from silence. |
| `ledger_coordination` | Recording, reconciling, coordinating or closing the group tab is burdensome. | People do not add expenses, multiple chats/sheets, no shared status, manual chasing across tools. | A ledger balance is not proof that money moved. |
| `tool_access_friction` | An app's limits, speed, reliability or usability hinder expense logging or participation. | Expense limits, forced waits, access constraints, uninstalling or switching because of product friction. | This is not automatically a payment-settlement problem. |
| `immediate_norm` | Clear group norms, immediate collection or shared expectations produce fast settlement. | Everyone pays at the time, a clear expectation is set, or a user reports a successful immediate collection. | Do not infer a universal norm from one group. |
| `other_or_unclear` | Evidence is too vague, mixed or unrelated to code reliably. | Incomplete statement, unclear reason, or no settlement-related signal. | Do not force a theme. |

## Journey stages

- `before_expense`: group expectations or willingness to participate are formed.
- `expense_moment`: one person pays or the group agrees how to split.
- `recording`: expense and shares are entered or clarified.
- `settlement`: payer asks, debtor transfers, reminders happen, or payment is confirmed.
- `future_participation`: user changes behaviour such as avoiding outings or refusing to front money.
- `product_usage`: app limitations or workflow friction change tool use.

## Evidence strength

- `direct`: the person describes their own experience or behaviour.
- `indirect`: a reply suggests a likely pattern or workaround but is not a first-person account of the same event.
- `contextual`: company/product material or a public product review about app functionality; useful for context, not causal user evidence.

## Direction

- `pain`: an obstacle or undesirable outcome.
- `workaround`: user-created behaviour used to cope.
- `positive`: a norm or product flow that appears to help.
- `context`: market/product information, not customer pain evidence.

## Counting rules

1. Use unique `source_id` counts for source prevalence, never raw comments/evidence fragments.
2. A source may carry multiple secondary themes, but each source counts at most once per theme.
3. Keep Reddit, app reviews, product pages and the survey as separate evidence streams.
4. Keep `other_or_unclear` in the denominator when reporting coding coverage; do not silently discard it.
5. Do not report a percentage as population prevalence. Use phrasing such as “in this purposive public sample”.
6. If the AI cannot cite a text span that supports the code, it must use `other_or_unclear` and reduce confidence.
