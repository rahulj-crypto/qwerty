# SmartExpenseTrackerAI (Offline ML + AI Tools Demo)

A single-page website for a **Smart Expense Tracker** featuring:
- **Local ML**: Naive Bayes text classifier trained on your labeled expense descriptions
- **AI Tools (offline demo)**: Train → Predict → Summarize (heuristic summarizer placeholder)
- **Budget insights**: Monthly budget alerts + simple trend label
- **Storage**: Saves expenses + model to `localStorage`

## Run
1. Open `index.html` in your browser.
2. Add a few expenses, set the **correct category**, then click **Train model**.
3. Use **Auto-categorize** to get ML suggestions.
4. Click **Summarize** for an AI-style insight.

## Notes
- This is an offline demo (no server). Replacing the summarizer with a real LLM later is straightforward.
- Data is stored locally in your browser.

