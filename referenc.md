Good instinct — citing external validation makes this land very differently with a manager than "the AI suggested it." Let me search for the real, current references rather than rely on memory, since I want to hand you links that actually exist and are accurate.Found the real academic paper this technique traces back to — let me verify it directly rather than cite a blog's summary of it.Two real arxiv papers, and one is almost exactly our approach. Let me verify the second one properly before citing it:Found exactly what you need — two real, verifiable arXiv papers directly on this problem, not just blog chatter. One of them even explicitly extends to your exact architecture (routing between agents, not just tools).

## The paper to cite first: RAG-MCP

**"RAG-MCP: Mitigating Prompt Bloat in LLM Tool Selection via Retrieval-Augmented Generation"** — Gan & Sun, arXiv:2505.03275
**Link:** https://arxiv.org/abs/2505.03275

This is the paper that coined the exact framing of what we built: semantic retrieval identifies the most relevant tools for a query from an external index before engaging the LLM, so only the selected tool descriptions are passed to the model, cutting prompt size and simplifying tool selection. Their headline numbers: over 50% reduction in prompt tokens, and tool-selection accuracy more than tripling (43.13% vs. 13.62% baseline). That's the number to put in front of a manager — this isn't a token-savings trick, it measurably makes the *right tool get picked* more often too.

## The paper that matches your exact design

**"Semantic Tool Discovery for Large Language Models: A Vector-Based Approach to MCP Tool Selection"** (arXiv:2603.20313)
**Link:** https://arxiv.org/abs/2603.20313

I read this one in full, not just the abstract, because it's unusually close to what we implemented. Three things worth knowing before you cite it:

**It independently confirms our exact finding about descriptions vs. names.** Their tool-indexing pipeline explicitly builds a rich text document — name, purpose/description, expanded capabilities, and parameters — specifically because bare identifiers don't carry enough signal to match against. That's the same failure mode we proved live: tool name alone scored 0.000.

**It gives you a concrete number to tune toward.** Across 121 tools and 140 real queries, they found **K=3** is the empirically optimal shortlist size — best F1 score, 97.1% hit rate, and the correct tool almost always in the top 3 (MRR 0.91) — while still cutting **99.6%** of tool-definition tokens. Our own synthetic test got 94.9% reduction with k=5; this gives you a published reference point if a manager asks "why 5, why not 3 or 10."

**Section 6.5 directly validates the architecture we designed together, not just the narrowing technique.** They describe extending single-tool retrieval to *multi-agent routing* — embedding agent capability descriptions and applying the same similarity search to pick which agent to route to, which then does its own tool selection internally. That's a two-level retrieval hierarchy for scaling to many agents. That is precisely your Research Agent → USP Agent → USP's own internal tools structure from a few messages back. Worth quoting that section specifically if your manager questions why domain-level routing and tool-level routing use the same underlying idea.

## Supporting evidence, if you want more than two papers

**A real company doing this in production:** WRITER's engineering blog documents building an enterprise MCP gateway specifically to solve this, citing RAG-MCP as tripling tool-selection accuracy and cutting prompt tokens over 50%, with a working prototype using sentence-transformers for the retrieval layer. Link: https://writer.com/engineering/rag-mcp/

**A concrete "even the big tools hit this wall" anecdote:** Cursor enforces a hard limit of 40 total MCP tools exposed to the LLM regardless of how many servers are connected — anything past that limit is silently dropped and becomes inaccessible. That's a good line for a manager: this isn't hypothetical at your scale, it's a wall a major commercial AI coding tool already had to build a hard cap around.

## Vocabulary worth adopting

The terms the industry actually uses for this — good to drop into the conversation so it lands as "this is a known problem," not "Claude's idea": **prompt bloat**, **tool bloat**, **tool fanout** (many MCP servers each contributing their own tools), and **context rot** (the finding that model reasoning quality degrades as irrelevant context grows, separate from just running out of token budget).

## The one-paragraph version, if you just need to say something in a meeting

*"This is a known, published problem called tool bloat or prompt bloat — connecting an LLM to many MCP tools burns context tokens on definitions before any real work happens, and measurably increases wrong-tool selection. The published fix, called RAG-MCP, is to rank tool descriptions by similarity to the question and only send the top few candidates to the model — one paper showed this cuts tokens over 50% and more than triples selection accuracy. We're implementing the same pattern: TF-IDF similarity now, swappable for real embeddings later with no architecture change."*
