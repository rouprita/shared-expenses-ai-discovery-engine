# AI Evidence Log — Shared Expenses Discovery

**Run date:** 28 December 2026 (IST)  
**Scope:** Publicly visible Indian shared-expense discussions and a separate 23-response survey export.  
**Purpose:** Discover behavioural barriers to settling shared expenses; not to estimate population prevalence.

## 1. Sources and volume

| Stream | Analysed volume | Use in synthesis |
|---|---:|---|
| Reddit public discussions | 8 threads from r/TwentiesIndia, r/indiasocial, r/IndianTeenagers, r/AskIndia, r/india and r/Frugal_Ind | Customer-voice qualitative evidence |
| Google Play public reviews | 2 visible Splitwise reviews (from one app listing page) | Product-friction context from reviewers; not direct evidence of settlement behaviour |
| Product/market pages | 3 pages: Splitwise listing overview, The Hisaab, Mull | Feature/positioning context only; excluded from user-need counts |
| User survey | 23 form responses; 17 passed the last-3-month screener; 16 supplied a settlement-time bucket | Separate primary quantitative signal |
| Proposed reference set | 20 evidence fragments drafted for reviewer confirmation, drawn from 10 user-authored public items | Candidate reference set; not yet a human-approved gold set |

The public source register contains 13 records: 10 consumer-authored evidence items and 3 product/market context records. The 20 candidate reference fragments are not 20 independent sources.

## 2. Search and collection method

Public web search was used for combinations of: Indian shared expenses, Splitwise repayment, roommates/flatmates, asking friends to pay back, bill-splitting awkwardness, UPI availability, reminders and trip expense settlement. Reddit threads and the publicly visible Google Play listing/reviews were opened and read manually. The model input is a de-identified, analyst-written evidence fragment or paraphrased summary for each item, not a full verbatim post/comment dump; the original URL is retained for human verification. No logged-in pages, private groups, app data or automated scraping were used. Search coverage was purposive, not exhaustive.

## 3. What the evidence suggests

### Finding A — Social friction can block the ask even when the amount is known

Across the Reddit sample, posters describe hesitation about looking petty, being judged, spoiling the mood or damaging a friendship. Several say they paid first and then avoided following up; one describes avoiding social outings because collecting money became unpleasant. This is a repeated qualitative signal in the selected posts, not a prevalence estimate. Sources: [TwentiesIndia, 24 Mar 2026](https://www.reddit.com/r/TwentiesIndia/comments/1s2kz42/), [IndiaSocial, 29 Sep 2026](https://www.reddit.com/r/indiasocial/comments/1wthc1n/), [IndianTeenagers, 20 Aug 2026](https://www.reddit.com/r/IndianTeenagers/comments/1vtjryc/), [TwentiesIndia, 20 Apr 2025](https://www.reddit.com/r/TwentiesIndia/comments/1k3v0mg/), [AskIndia, 21 Oct 2024](https://www.reddit.com/r/AskIndia/comments/1g8msmf/), [Frugal_Ind, 18 Dec 2026](https://www.reddit.com/r/Frugal_Ind/comments/1ynzna4/), [IndiaSocial, 23 Nov 2026](https://www.reddit.com/r/indiasocial/comments/1y3ln8w/).

### Finding B — Recording a debt does not guarantee a transfer

One Splitwise user reports that app/email nudges did not clear old balances. Another describes a roommate avoiding the topic despite a recorded balance. This challenges a simplistic “send more reminders” hypothesis: reminders may be ignored when willingness, relationship dynamics or liquidity is the constraint. Sources: [AskIndia, 21 Oct 2024](https://www.reddit.com/r/AskIndia/comments/1g8msmf/) and [r/india, 3 Oct 2023](https://www.reddit.com/r/india/comments/16yyqwn/).

### Finding C — Payment access and expense coordination can break the flow earlier

One thread describes paying because others' UPI was not working, then feeling awkward about collecting. Another describes a friend who does not use UPI, leading the poster to front the payment again. These are channel/coordination frictions, not simply forgetfulness. Sources: [TwentiesIndia, 20 Apr 2025](https://www.reddit.com/r/TwentiesIndia/comments/1k3v0mg/) and [IndiaSocial, 29 Sep 2026](https://www.reddit.com/r/indiasocial/comments/1wthc1n/).

### Finding D — Reminders sometimes work, but that is not universal

One poster reports receiving all shares after two reminders through a split-payment flow. Another reports Splitwise and email nudges that did not resolve older balances. Both cases should be retained; the product opportunity is not “more reminders” without understanding relationship and timing context. Sources: [IndianTeenagers, 20 Aug 2026](https://www.reddit.com/r/IndianTeenagers/comments/1vtjryc/) and [AskIndia, 21 Oct 2024](https://www.reddit.com/r/AskIndia/comments/1g8msmf/).

### Finding E — App friction is a separate issue from late repayment

Two visible Google Play reviewers complain about limits/waits when adding expenses and one says they planned to switch. This may affect whether users keep a ledger, but it does not show why a debtor pays late. Source: [Splitwise on Google Play](https://play.google.com/store/apps/details?gl=IN&id=com.Splitwise.SplitwiseMobile) (visible reviews dated 11 Apr 2024 and 17 Dec 2023).

## 4. Survey triangulation (kept separate)

- 23 total responses; 17 answered “Yes” to having shared an expense in the last three months; 16 of those provided a settlement-time bucket.
- 12/16 responses were in the same-day, 1–3 day or 4–7 day buckets. The 7-day boundary overlaps the following 7–30 day option, so the safe label is “by the 4–7 day bucket”, not “within 7 days”.
- 4/6 respondents who mainly use Splitwise were in the 7–30 or 30+ day buckets; 0/10 respondents who mainly use other methods were in those buckets. This is an association in a very small sample. The survey asked for the method people mainly use, not which method tracked the recalled expense.
- Eight interpretable open-text reasons were coded: forgetting/laziness 3; trust/unwillingness 2; cash timing 1; clarity/on-time payment 2. Two additional responses (“Nothing” and an incomplete “Quickly it was”) were not forced into a reason category. Other respondents left the reason blank.

The public-post theme “social friction” was not directly measured as a survey question. It must be validated in interviews rather than added retroactively to the survey counts.

## 5. Golden set and model quality

A 20-item proposed reference set is included in `data/golden_set.csv`. These labels were drafted as an analyst starting point and still require independent human review and approval before they count as a gold set. It covers social friction, memory, cash timing, trust/willingness, clarity/fairness, payment-rail friction, ledger coordination, tool-access friction and positive fast-settlement norms.

**AI agreement is not yet measured.** This environment did not have an OpenAI API key or an independent model execution, and the proposed reference labels have not been confirmed by a human reviewer. Approve all 20 labels in the app first, then run **Evaluate golden set** with an API key to produce exact-match accuracy and per-theme precision/recall. Inspect each disagreement. A score against unreviewed labels drafted by the same assistant would not be a valid quality check.

## 6. Examples of rejected or constrained interpretations

1. **Rejected:** “Splitwise causes late settlement.”  
   **Why:** The survey measured each respondent's main tracking method generally, not the method used for the recalled expense; group type and amount are tangled with tool choice. The matrix is associative, not causal.
2. **Rejected:** “Everyone who did not pay simply forgot.”  
   **Why:** Sources include explicit social hesitation, payment access issues, cash-timing advice and cases where reminders did not work. The survey itself has trust/unwillingness and salary timing responses.
3. **Rejected:** “More reminders will solve the problem.”  
   **Why:** One public user reports a successful two-reminder flow, while another says app and email nudges did not clear old debts. The trigger may be willingness, relationship risk or liquidity, not a lack of notification.

## 7. Biases and limitations

- **Complaint bias:** Public posts over-represent unresolved/frustrating events. The number of posts with a theme is not its prevalence among Indian shared-expense users.
- **Silent non-use bias:** People who quietly pay immediately, settle off-app, stop using the app or avoid posting are underrepresented. The current survey helps but is small and from one network.
- **Reddit/community bias:** The corpus is purposive and Reddit-heavy. It does not cover all cities, languages, ages, income groups or household types.
- **Review bias:** Two visible Play reviews are too few to characterise the app's user base.
- **Competitor marketing bias:** The Hisaab and Mull pages state company positioning. They are context only, not independent user research.
- **Causality:** This corpus cannot prove that any tool or feature caused faster or slower settlement.
- **Missing primary research:** 5–6 interviews and 3 return-user MVP tests are still outstanding.

## 8. Next steps

1. Independently review all 20 candidate labels; then run the model on the source register and approved gold set, and add exact-match score and failure cases here.
2. Expand source coverage beyond Reddit and collect more neutral/positive examples.
3. Conduct 5–6 episode-based interviews with both people who paid and people who owed; include quick and delayed settlement, trips and flatmates, and varying amounts.
4. Revisit the solution only after interviews establish whether the strongest unmet need is social safety, memory, liquidity, clarity or payment execution.
