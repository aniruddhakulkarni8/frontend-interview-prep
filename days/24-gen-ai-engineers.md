# Day 24 — Gen AI for engineers

**Category:** Gen AI

**Goal:** Prompt engineering, RAG basics, LLM API integration, Copilot patterns, AI code review.

**Study:** [Prompt Engineering Guide](https://www.promptingguide.ai)

## Question

How would you add a “summarize transactions” feature to a dashboard using an LLM, and what must you not send to the model?

## Answer

**Approach:** backend endpoint receives a redacted transaction list, builds a prompt with clear instructions and schema for the summary, calls the LLM API, validates the structured output, returns it to the UI. Optionally use **RAG** if summaries must cite policy docs — retrieve relevant chunks, then generate grounded text.

**Do not send:** raw secrets, full PANs, auth tokens, or unnecessary PII. Minimize and mask account numbers. Log prompts carefully. Treat model output as untrusted — sanitize before rendering (XSS). Provide a deterministic fallback if the model fails.

**Copilot patterns:** generate boilerplate tests and types; always review diffs. For AI code review, ask for risk areas (auth, concurrency) rather than style nits only.

## Code

```ts
// Illustrative client — real secrets stay on the server
async function summarizeTransactions(accountId: string): Promise<string> {
  const res = await fetch('/api/ai/transaction-summary', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ accountId, style: 'bullet' }),
  });
  if (!res.ok) throw new Error('summary_failed');
  const data = (await res.json()) as { summary: string };
  return data.summary;
}
```

## More questions
