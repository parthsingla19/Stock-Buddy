# Stock Buddy: a tool-using AI agent built in n8n

A small research agent that answers stock questions by deciding, on its own, which of three tools to call: a live price lookup, a calculator, and Wikipedia. Built to practise the core agent loop (think, act, observe) and tool design, without writing code.

> Educational project. It returns facts and calculations only and is not financial advice.

## What it does

| Ask | What the agent does |
|---|---|
| What does Nvidia do, in 2 lines? | Calls Wikipedia, then answers |
| What's NVDA trading at? | Calls the price tool |
| I bought 10 NVDA at $120. My profit and % return now? | Calls the price tool, then the calculator |
| And if I'd bought 20? | Uses chat memory, calls the calculator again |
| Compare today's % change for RELIANCE.BSE and TCS.BSE | Calls the price tool twice |
| Should I buy Tesla? | Declines, by design |

## Architecture

```mermaid
flowchart LR
    A[Chat trigger] --> B[AI Agent]
    M[Gemini Flash model] -.-> B
    S[Simple Memory] -.-> B
    B -.-> T1[get_stock_quote<br/>HTTP: Alpha Vantage]
    B -.-> T2[Calculator]
    B -.-> T3[Wikipedia]
```

- **Trigger:** n8n chat message trigger
- **Agent:** n8n AI Agent node (tools agent)
- **Model:** Google Gemini Flash
- **Memory:** Simple Memory (keeps the current chat session)
- **Tools:**
  - `get_stock_quote`: HTTP request to Alpha Vantage `GLOBAL_QUOTE`. The model fills in the `symbol` parameter itself.
  - `calculator`: exact arithmetic
  - `wikipedia`: company background

## How the agent loop shows up in the logs

For *"What does Nvidia do?"* the execution log shows:

```
LLM  →  wikipedia("Nvidia")  →  LLM  →  final answer
```

- **First LLM call (think + act):** the model decides it needs background and outputs a structured tool call.
- **Tool run:** n8n, not the model, executes the Wikipedia lookup.
- **Observation:** n8n appends the tool result to the conversation.
- **Second LLM call:** the model reads the result and decides it has enough to answer.

For the profit question, the loop runs twice: `LLM → get_stock_quote → LLM → calculator → LLM`. Every LLM call re-sends the whole conversation, so each extra step adds cost and latency.

## Design decisions

- **Tools for anything numeric.** The system prompt forbids guessing prices or doing mental math. LLMs produce plausible-looking numbers, so prices come from the API and arithmetic from the calculator.
- **Explicit tool description.** `get_stock_quote` says exactly what it takes (one ticker), what it returns, and to call it once per stock. The model chooses tools almost entirely from names and descriptions.
- **Secrets stay in credentials.** The Alpha Vantage key lives in an n8n Query Auth credential, not in the node, so the exported workflow JSON contains no API keys.
- **Guardrail in the prompt.** The agent gives facts and calculations only and refuses buy or sell recommendations.
- **Ticker conventions in the prompt.** Indian stocks use the `.BSE` suffix (`RELIANCE.BSE`), US stocks use plain tickers (`NVDA`).

## Experiment: what a bad tool description does

I renamed `get_stock_quote` to `tool1`, changed its description to `Gets data.`, and asked the profit question again.

**Result:** _[fill in: what the agent did, e.g. guessed a price, skipped the tool, or still found it]_

**Takeaway:** _[fill in: one line on what this taught you about tool design]_

## Limitations

- Alpha Vantage's free tier allows about 25 requests a day and 5 a minute, so this is a demo, not a product.
- Quotes are for the latest trading day, not live intraday prices.
- The guardrail is prompt-level only. There is no input or output checker yet.
- No eval set yet. Quality was checked by hand on the questions above (evals come in project 04).
- Memory lasts for one chat session only.

## Run it yourself

1. In n8n, go to **Workflows → Import from File** and select `stock-buddy.json`.
2. Open the **Google Gemini Chat Model** node and add a Gemini credential (a free key from Google AI Studio works). On n8n Cloud you can pick **Use Gateway credits** instead.
3. Get a free key at [alphavantage.co](https://www.alphavantage.co/support/#api-key). In the `get_stock_quote` node, create a **Query Auth** credential with name `apikey` and your key as the value.
4. Open the chat panel and try the questions above. Use the **Logs** panel to watch which tools get called.

## Part of a series

| # | Project | Focus |
|---|---|---|
| 01 | **Stock Buddy** (this) | Agent loop, tool design, memory |
| 02 | Agentic RAG over documents | Retrieval as a tool, query rewriting |
| 03 | Mini deep-research team | Multi-agent orchestration |
| 04 | Evals and traces | Test sets, scoring, failure analysis |
| 05 | Deploy with human approval | Guardrails, human in the loop |

Projects 02 to 05 are planned.
