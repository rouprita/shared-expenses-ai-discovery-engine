# Seed discovery synthesis: shared expenses

## Research question

Why do people in Indian friend, flatmate, student and travel groups fail to settle shared expenses promptly, even when they broadly know who owes what?

## Executive synthesis

The strongest qualitative signal in the selected public discussions is not arithmetic complexity. It is the social cost of asking someone to pay: posters worry about looking petty, being mocked, creating tension or spoiling the group mood. A few describe paying first and then staying quiet; one says the experience is making them avoid outings. This is a discovery signal from self-selected public posts, not a market prevalence estimate.

The survey gives a different but complementary signal. Among 8 interpretable reasons, forgetting/laziness appears 3 times, trust/unwillingness 2 times, salary timing 1 time, and clarity/on-time norms 2 times. The survey did not directly ask whether respondents felt awkward requesting money, so the public social-friction theme needs to be tested in interviews rather than retrofitted into survey counts.

A second pattern is that a ledger and a reminder do not guarantee a transfer. One poster reports reminders did not clear old balances, while another reports a split-payment flow and two reminders worked in a specific case. This suggests that any product should help a payer take a socially safe, clear next step and make the settlement state explicit, while allowing timing to reflect the other person's circumstances. It should not assume that everyone who is late has forgotten.

## Opportunity hypotheses

| Rank | Hypothesis | What it addresses | Evidence | What must be validated |
|---:|---|---|---|---|
| 1 | Socially safe repayment request | Fear of seeming petty, judgement, conflict or spoiling the mood | Repeated in selected Reddit posts; not directly measured in survey | Whether the barrier is the request wording, channel, relationship, group norm or amount |
| 2 | Context-aware settle timing | Cash availability and salary timing | One survey reason; one public reply mentions avoiding month-end | Whether a suggested date changes actual repayment without encouraging delay |
| 3 | Confirmed settlement loop | Reminder sent vs payment actually received | Mixed public evidence: one positive reminder case, one case of failed nudges | Which reminder moment/channel works, what counts as confirmation and how to avoid spam |
| 4 | Clear group-level expense ownership | Who paid, who participated, what each person owes | Public examples of UPI failure and group-chat coordination | Whether ambiguity is a common cause in the target segment or only an edge case |
| 5 | Expense-entry reliability | Delays/limits in recording expense data | Two visible app reviews | Whether this affects the intended target segment and actual settlement outcomes |

## Product implications for the current settle-up helper

The current concept has a useful foundation: compute balances deterministically, show the smallest set of transfers, suggest a user-chosen date, and draft neutral reminders. The public evidence suggests three changes to the product hypothesis:

1. Make the reminder socially safe and optional. Offer a few tone choices (neutral, casual, direct), keep the user in control, and do not send messages automatically.
2. Separate “reminder sent”, “payer says paid” and “recipient confirms received”. A message is not a settlement.
3. Treat the suggested date as a coordination preference, not an AI judgement of someone's ability to pay. The recipient should be able to propose a date or say they need more time.

Do not make the MVP auto-nudge people, shame late payers, infer their salary or financial status, or claim that a reminder will resolve unwillingness.

## Interview hypotheses

- H1: The person who pays up front delays follow-up because asking feels socially costly, not because the amount is unknown.
- H2: A clear, pre-agreed settlement norm at the time of expense reduces later friction more than a reminder after the fact.
- H3: Payment timing depends on different people's cash-flow cycles; a single due date can be unrealistic.
- H4: Some balances remain unsettled because the debtor does not agree with the amount or does not intend to repay, so reminders alone fail.
- H5: The payer and debtor experience different pains: the payer bears collection effort; the debtor may face lack of context, cash timing or embarrassment.

## Segment hypothesis to validate

Friends or flatmates in groups of roughly 3–8 who regularly front shared costs and maintain a running tab. The user's survey suggests a pattern among respondents who mainly use Splitwise, but it does not establish that the recalled expense itself was tracked in Splitwise. Interviews should recruit both payers and debtors, not only people who are owed money.
