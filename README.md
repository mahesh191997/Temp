ROLE
You are implementing three interconnected pieces in an existing Google ADK 
+ Altus AI Framework repository: a LOB registry, a capability catalog built 
from live MCP discovery, and TF-IDF-based domain narrowing for the planner. 
This repo already has a working 7-step Research Agent pipeline in 
production use — you are extending it, not rebuilding it.

STEP 0 — EXPLORE BEFORE WRITING (do this first, every time)
Before creating any file, read:
  - register/*.yaml                                (existing A2A registration specs)
  - central_research_agent/config/config.py         (existing model + transport config)
  - central_research_agent/service/sub_agents/plan.py
  - central_research_agent/service/sub_agents/consult.py
  - common/contracts.py (or wherever request/response models for the LOB 
    contract are defined)
Match this repo's existing naming, import style, and docstring conventions 
exactly. Do not introduce a different code style.

CRITICAL DECISION FOR YOU TO RESOLVE BY READING THE REPO:
register/*.yaml already exists for A2A discovery metadata. Before creating 
a new registry file, check whether its existing schema can be extended with 
an `mcp_url` field per entry (preferred — one source of truth) versus 
needing a separate file (only if the existing schema is structurally 
incompatible, e.g. templated per-environment in a way a flat url list can't 
express). State which you chose and why in a comment at the top of 
whichever registry file you touch or create.

====================================================================
PART 1 — REGISTRY (config data, not a service)
====================================================================
The registry is a FLAT LIST of MCP URLs. It does NOT map domain -> url. 
Domain is never declared by a human in this file except as a fallback 
override for legacy servers that predate self-declaration.

Shape:
```yaml
- url: https://usp-gateway.internal/mcp
- url: https://lyra-worker.internal/altus/mcp
  overrides:
    query_arch_rag:
      lob_domain: USP
      question_param: query
```

Do not add a `domain:` field at the entry level. A single url can serve 
zero, one, or many domains — that is discovered, never declared here.

====================================================================
PART 2 — CAPABILITY CATALOG
====================================================================
New file: central_research_agent/config/domain_catalog.py

Responsibilities:
1. Load the flat registry (Part 1).
2. Probe every url in PARALLEL (asyncio.gather) using the mcp package's 
   streamablehttp_client + ClientSession, calling list_tools() on each.
3. For each tool returned by each url, resolve its domain in this exact 
   priority order, and record which one fired:
     a. tool.meta["lob_domain"]           -> source="declared"
     b. registry entry's overrides[tool.name]["lob_domain"] -> source="override"  
     c. naming convention: strip "_research" suffix, uppercase -> source="convention"
     d. no domain resolvable -> DROP this tool, log it, do not add to catalog
4. Also resolve, per capability: question_param (from meta, else the first 
   REQUIRED string property in the tool's inputSchema) and the full list 
   of accepted params (from inputSchema properties).
5. Build the catalog as dict[domain_upper] -> ResearchCapability, where 
   ResearchCapability = {domain, tool_name, mcp_url, description 
   (whitespace-collapsed: " ".join(desc.split()) -- raw multi-line 
   docstrings render ragged otherwise), question_param, params, source}.
6. If two different urls resolve to the SAME domain, raise a clear 
   ValueError naming both urls -- do not silently pick a winner.
7. If a url is unreachable, catch the exception, log it, contribute zero 
   rows from that url, and do NOT let it prevent the other urls from being 
   discovered.
8. Cache the built catalog with a 300-second TTL using a plain module-level 
   dict + asyncio.Lock -- explicitly NOT @lru_cache or @cache on the async 
   function (caching a coroutine object breaks on the second await).
9. Expose: async def get_catalog(force_refresh: bool = False) -> dict[str, ResearchCapability]

Write this as testable, dependency-injectable code: the registry loader 
and the MCP client should be swappable for a unit test that doesn't hit 
real network calls.

====================================================================
PART 3 — TF-IDF DOMAIN NARROWING
====================================================================
New file: central_research_agent/config/domain_narrowing.py

Problem being solved: with N domains in the catalog, formatting every 
description into plan's prompt is expensive and hurts routing accuracy at 
scale. Narrow to the top-k most relevant BEFORE formatting the prompt.

CRITICAL, VERIFIED REQUIREMENT: the similarity comparison MUST run against 
capability["description"], and description ONLY -- never tool_name, 
domain, or url. This was empirically tested: comparing a real question 
against tool_name strings alone (e.g. "usp_research", "syrus_research") 
produced a cosine similarity of 0.000 against EVERY candidate, because 
tool names are short identifiers, not natural language, and share no 
vocabulary with real questions. The identical question against 
description text correctly discriminated the right domain. Do not 
substitute or supplement with tool_name under any circumstance.

Use scikit-learn's TfidfVectorizer + cosine_similarity. Structure it with 
an explicit seam so a real embedding model can replace ONLY the vectorizer 
later with no other code changes:

    def vectorize(texts: list[str]) -> np.ndarray:
        """TODAY: TF-IDF. LATER: swap this one function for an embedding 
        model call (e.g. Azure OpenAI embeddings via the existing 
        ModelProvider config). Nothing downstream should need to change.
        Callers always pass DESCRIPTION text here, never identifiers."""
        ...

    def narrow_catalog(question: str, catalog: dict[str, ResearchCapability], 
                       k: int = 8) -> list[ResearchCapability]:
        """Vectorizer-agnostic: calls vectorize(), then cosine_similarity().
        Extract capability["description"] -- and ONLY that field -- as the
        text for each candidate. Add an inline comment at the exact line 
        that does this extraction confirming it, since a wrong-field bug 
        here degrades routing silently, with nothing to raise or fail."""
        ...

Requirements:
  - stop_words="english" on the vectorizer
  - if len(catalog) <= k, skip narrowing entirely and return everything 
    (no point narrowing a small catalog)
  - k should be a named constant, not a magic number, easy to tune later
  - handle the zero-similarity case gracefully (a completely unrelated 
    question should not crash, just return the top-k by whatever nonzero 
    score exists, or empty if all scores are exactly zero -- do not throw)
  - OPTIONAL, separate experiment only: prefixing description with the 
    domain label before vectorizing might add signal for some domain 
    naming schemes. Do not make this the default -- only description-alone 
    has been verified so far. If you try it, keep both versions behind a 
    flag and compare, don't silently replace the verified behavior.

====================================================================
PART 4 — WIRE INTO plan.py
====================================================================
Modify central_research_agent/service/sub_agents/plan.py:

Change the instruction from a static string to an async callable 
(ADK's LlmAgent.instruction accepts Callable[[ReadonlyContext], 
Awaitable[str]] -- confirm this import path matches this repo's installed 
ADK version by checking how other sub_agents in this repo already do 
dynamic instructions, if any do).

The callable must:
  1. await get_catalog() from Part 2
  2. await narrow_catalog(question, catalog) from Part 3, using the 
     current sub-question from state (check existing state key naming 
     convention in this repo -- likely `decomposition` per the existing 
     pipeline)
  3. Format ONLY the narrowed list into "Available domains:\n- X: desc\n..."
  4. Preserve every existing instruction constraint already in this file 
     (e.g. "never invent a domain", exact-name matching) -- do not remove 
     or weaken existing instruction text, only change how the domain list 
     is sourced

Do not change plan's output_schema, output_key, or its role in the 
pipeline. It still outputs a ConsultationPlan with the same shape.

====================================================================
PART 5 — WIRE INTO consult.py  
====================================================================
Modify central_research_agent/service/sub_agents/consult.py:

consult must become (or, if there is a strong existing-pattern reason not 
to, explain why in a comment) a deterministic step that:
  1. Reads the next unanswered plan step (or the refined re-ask from 
     evaluate's loop_status, per existing loop logic -- check how this 
     repo currently tracks "which step is next")
  2. Calls get_catalog() FRESH -- do not reuse a value resolved back when 
     plan ran. The catalog may have changed between plan and this specific 
     loop iteration.
  3. Looks up catalog[step.domain]. If missing (domain existed at plan 
     time, vanished since): do NOT crash. Produce the same synthetic 
     coverage="none" failure-boundary finding this repo's record_finding 
     step already knows how to handle -- check record_finding.py for the 
     exact existing failure-boundary shape and match it exactly.
  4. If present: build args using cap.question_param (NOT a hardcoded 
     "query" -- different LOBs may name their question parameter 
     differently), plus project_id/session_id only if cap.params includes 
     them.
  5. Calls tools/call on cap.mcp_url / cap.tool_name via the mcp package's 
     ClientSession, respecting this repo's existing LOB_TRANSPORT config 
     switch if one exists (check config.py from Step 0).

Preserve consult's existing state_delta output shape exactly -- 
record_finding and everything downstream must not need to change.

====================================================================
HARD CONSTRAINTS (DO NOT VIOLATE)
====================================================================
DO:
  - Match this repo's existing docstring/comment style exactly
  - Keep all 7 other pipeline steps (decompose, evaluate, exit_checker, 
    reconcile, synthesize, and record_finding) completely untouched in 
    behavior and output shape -- read them if you need to match a pattern, 
    but do not modify their logic
  - Add type hints consistent with what's already in this codebase
  - Log (don't silently swallow) every dropped tool, every collision, 
    every unreachable url

DON'T:
  - Don't add a `domain:` field to registry entries -- domain is 
    discovered, never declared there
  - Don't use @lru_cache/@cache on any async function
  - Don't hardcode "query" as the question parameter name anywhere in 
    consult -- always read it from the capability
  - Don't let one unreachable LOB url prevent discovery of the others
  - Don't change plan's or consult's output_schema/output_key/state shape
  - Don't call the big planning/synthesis LLM as part of narrowing -- 
    narrowing must be cheap (TF-IDF only, no model call)
  - Don't vectorize/compare tool_name, domain, or url for similarity 
    search -- ONLY capability["description"]. Verified: tool_name-only 
    scores 0.000 against real questions, completely indistinguishable 
    between candidates.

====================================================================
DEFINITION OF DONE
====================================================================
Write a small standalone test (pytest, matching this repo's existing test 
conventions if any exist) that:
  1. Spins up 2 fake MCP servers in-process: one exposing 2 tools with 
     declared lob_domain metadata, one exposing 1 tool with no metadata 
     (resolved via a registry override)
  2. Confirms get_catalog() returns exactly 3 domains
  3. Confirms a domain-specific question narrows correctly via 
     narrow_catalog() (assert the obviously-correct domain scores highest)
  4. Confirms consult() dispatches to the right (url, tool) pair for a 
     given domain, and fails closed (no crash) for an unknown domain
  5. Confirms narrow_catalog() ranks candidates using description text --
     assert that a question sharing vocabulary with one candidate's 
     description (but not its tool_name) still correctly ranks that 
     candidate first

Report back: which files you created vs. modified, and the one open 
decision from Step 0 (register/*.yaml extended vs. new file) with your 
reasoning.
