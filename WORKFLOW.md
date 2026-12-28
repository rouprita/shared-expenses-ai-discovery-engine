# Discovery workflow

## 1. Source intake

Search public web sources for Indian shared-expense behaviour across Reddit communities, public app reviews and product pages. Add each item manually to the source register with source URL, date, platform, source type and a short content extract. Do not scrape private or logged-in spaces. Preserve the original URL for audit.

Current seed corpus: 8 Reddit threads, 2 user-authored Google Play reviews, and 3 product/market context pages. The 3 context pages are excluded from customer-voice theme counts. The model input is a de-identified, analyst-written evidence fragment or paraphrased summary for each item, not a full verbatim post/comment dump. Original public URLs are retained for a reviewer to verify the paraphrase and context.

## 2. Normalize and deduplicate

- Remove usernames and personal identifiers from stored text.
- Normalize currency notation, obvious spelling variants and whitespace without changing meaning.
- Keep a unique source ID for every thread/review.
- Keep multiple comment excerpts under the same source ID so replies do not inflate volume.
- Separate firsthand experience from advice, opinion, marketing and product copy.

## 3. AI coding

The model assigns one primary theme and zero or more secondary themes, plus journey stage, evidence strength, direction, a concise behaviour summary, a workaround, counter-signal and confidence. It must not infer a reason absent from the text. Product pages must be coded as context, not customer voice.

## 4. Human validation

Use `data/golden_set.csv` as a 20-item candidate reference set. Its initial labels are proposed analyst labels and are not yet a human gold set. A reviewer must check each evidence fragment and label, edit where needed, and mark all 20 rows `approved`. Then run the exact same AI classifier on the excerpts without exposing those labels, compare primary-theme accuracy and per-theme precision/recall, and inspect every disagreement. The app blocks scoring until all 20 labels are approved. No score is pre-filled.

Review all low-confidence labels and any source where a model output introduces a motive not directly stated. A human reviewer must confirm or override each label and record the reason for material corrections before evaluation.

## 5. Synthesis

- Roll up at unique source level, not statement count.
- Compare public evidence with the survey as a separate stream.
- Surface both positive and negative cases.
- Distinguish problems in creating a ledger from problems in moving money.
- Rank opportunities using qualitative reach, severity, controllability and evidence confidence. Scores are prioritization judgements, not market-size estimates.

## 6. Bias controls

| Bias | Why it matters | Control |
|---|---|---|
| Complaint/self-selection bias | People with painful money conflicts are more likely to post. | Do not use public post counts as prevalence; triangulate with the survey and interviews. |
| Silent non-return bias | People who quietly stop using a splitting tool leave no public record. | Ask non-posters and people who stopped using the tool in interviews; include survey respondents with no recent shared expense in future studies. |
| Platform/community bias | Reddit skews toward people who post online and specific age/community cohorts. | Report communities and dates; expand to non-Reddit sources and varied cities/household types. |
| Recall bias | Respondents may misremember how long settlement took or why. | Use anchored recent examples and ask for sequence, not just opinions. |
| Tool/expense mismatch | Main app used generally may not be the app used for the recalled expense. | Preserve the survey's wording limitation; don't claim that the expense itself was recorded in that tool. |
| Marketing bias | Competitor sites frame problems to sell their product. | Use company pages only as market context, never as independent user evidence. |
| AI confirmation bias | A model can over-code reminders/awkwardness based on the prompt. | Keep `other_or_unclear`, use a gold set, require evidence text and log rejected outputs. |

## 7. Next research step

Interview 5–6 people who mainly use a shared ledger and have experienced delayed settlement, including both payers and people who owed money. Reconstruct one specific episode: expense → agreement → recording → first reminder → actual transfer. Ask what they did instead of paying/asking and whether they would have behaved differently in another relationship or amount. Include at least one fast-settling counterexample. Do not ask for account screenshots, phone numbers or transaction IDs.
