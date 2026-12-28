# Shared Expenses AI Discovery Engine

A human-in-the-loop research workflow for understanding why shared expenses in Indian friend, flatmate, college and travel groups are not settled promptly.

## What is included

- `streamlit_app.py`: runnable AI-assisted source coding and opportunity-analysis interface.
- `data/source_register.csv`: 10 consumer-authored public evidence items (8 Reddit threads + 2 Google Play reviews) and 3 clearly separated product/market context pages. The model codes de-identified, analyst-written evidence fragments and summaries, not full verbatim posts or review dumps.
- `data/golden_set.csv`: 20 proposed reference labels for reviewer confirmation. This is not yet a human-approved gold set, and it is not 20 independent sources.
- `data/survey_summary.json`: survey facts from the user's 23-response form export, kept separate from public sources.
- `CODEBOOK.md`: theme definitions, inclusion rules and evidence-strength guidance.
- `WORKFLOW.md`: source intake, AI coding, human QA, synthesis, bias controls and opportunity ranking.
- `AI_EVIDENCE_LOG.md`: audit trail, actual source volume, validation status, limitations and rejected interpretations.
- `PROMPT_PACK.md`: model prompt and structured output contract.

## Run locally

1. Install Python 3.10 or newer.
2. In a terminal, run:

   ```bash
   pip install -r requirements.txt
   streamlit run streamlit_app.py
   ```

3. Add an OpenAI API key in the app's sidebar. The key is used only for the model call in that session; do not commit it or share it.
4. Keep the model name on the default unless your API account does not expose it. You can change it in the sidebar.
5. Run **Code public sources** to classify the source register. In **Golden-set QA**, review and approve all 20 proposed reference labels, then run **Evaluate golden set** to compare AI labels with those human-approved labels.
6. Export coded items and the audit summary from the app.

Without an API key, the source register, proposed reference labels, codebook and research findings remain viewable. AI agreement is intentionally not reported until a human reviewer approves all reference labels and the independent model evaluation is run.

## Deploy

This app is ready for deployment to Streamlit Community Cloud or another Streamlit host after the project folder is pushed to a repository. Add `OPENAI_API_KEY` as a hosting secret, not in source code. The current package is a runnable prototype, not a deployed public URL. No hosting account or API key was supplied in this task, so production deployment has not been performed.

## Research safeguards

- Public posts are treated as qualitative evidence, not a representative sample.
- Product-marketing pages are tagged as market context, never as customer voice.
- The app does not scrape logged-in pages, private groups, or Urban Company (not relevant to this project).
- No names, handles or personal contact details are needed in future uploads.
- AI output is a draft label. Human review is required before counts or product decisions are published.
