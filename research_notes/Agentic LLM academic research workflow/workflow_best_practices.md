# Best-practice workflows for academic literature research with an agentic LLM

Compiled 2026-12-25. Evidence caveat that applies to every finding: direct page fetches were blocked in this session (developers.openalex.org, info.arxiv.org, unpaywall.org, www.semanticscholar.org, www.ncbi.nlm.nih.gov did not resolve), so all findings come from web search summaries of the linked pages, not from reading the pages. Check any number, endpoint or quotation against the linked source before relying on it.

## Which free scholarly APIs can an agent call?

### Takeaway
OpenAlex, Semantic Scholar, Crossref, arXiv, Unpaywall and PubMed E-utilities all have a free route, but limits differ by two orders of magnitude and two changed in 2025-2026 (OpenAlex usage-based pricing; Crossref new limits). An agent needs keys or a contact email, per-source throttling and backoff on HTTP 429.

### Cited Findings

OpenAlex
- A free account gives an API key with $1 of usage per day, no payment method needed; basic queries work without a key but with only $0.10/day shared across the network. Extra usage is prepaid credit. - [OpenAlex pricing help](https://help.openalex.org/access/pricing/); [pricing page](https://openalex.org/pricing)
- Older announcements (100,000 credits/day, key required from February) are described by current help pages as retired systems. - [OpenAlex authentication](https://help.openalex.org/api/authentication/)
- Citation graph: `api.openalex.org/works?filter=cites:W...` returns works citing a given work; `referenced_works` holds outgoing references; batch lookup with pipe-separated IDs up to 100 per call. - [OpenAlex filtering](https://help.openalex.org/api/filtering/); [API recipes](https://help.openalex.org/how-to/api-recipes/)
- `cited_by_count` changes from 8 December 2026: citing datasets and works dated after the current year are no longer counted. - [OpenAlex works attributes](https://help.openalex.org/data/works/attributes/)

Semantic Scholar
- With an API key the introductory limit is 1 request/second across all endpoints; higher on review. - [S2 API page](https://www.semanticscholar.org/product/api)
- Without a key, requests share a pool. Sources conflict: the product page says 1000 requests/s shared by all anonymous users ([S2 API page](https://www.semanticscholar.org/product/api)); the release notes say 5,000 requests per 5 minutes and require exponential backoff ([release notes](https://github.com/allenai/s2-folks/blob/main/API_RELEASE_NOTES.md)).
- Endpoints `/paper/{paper_id}/citations` and `/paper/{paper_id}/references` (Graph API, offset/limit pagination), with citation context and `isInfluential`. - [S2 API docs](https://api.semanticscholar.org/api-docs)

Crossref
- 21 July 2026 limits: single records 5 req/s (public pool), 10 req/s (polite); list requests (queries, filters) 1 req/s public, 3 req/s polite; list concurrency 1 public, 3 polite. Metadata Plus (paid) 150 req/s. - [Crossref community post](https://community.crossref.org/t/refining-rest-api-limits-for-improved-stability-and-reliability/16137); [access and authentication docs](https://www.crossref.org/documentation/retrieve-metadata/rest-api/access-and-authentication/)
- The polite pool is selected by giving a contact email in `mailto`. - [access docs](https://www.crossref.org/documentation/retrieve-metadata/rest-api/access-and-authentication/)
- A recent forum report (confirmed by Crossref in testing) says two requests from one IP within milliseconds can trigger rate limiting of the second. - [forum thread](https://community.crossref.org/t/rest-api-polite-pool-rate-limits/17015)
- Metadata Plus limits change from 1 February 2027. - [forum announcement](https://community.crossref.org/t/changes-to-the-metadata-plus-rate-limits-and-monthly-snapshot-format/16712)
- Retraction Watch data is in the REST API; `update-type:retraction` returns retraction notices, not the retracted papers, and a `source` field distinguishes `publisher` from `retraction-watch`. The full CSV is updated daily on GitLab. - [Crossref blog](https://www.crossref.org/blog/retraction-watch-retractions-now-in-the-crossref-api/); [Retraction Watch docs](https://www.crossref.org/documentation/retrieve-metadata/retraction-watch/); [filters](https://www.crossref.org/documentation/retrieve-metadata/rest-api/rest-api-filters/)

arXiv
- Legacy APIs (arXiv API, OAI-PMH, RSS): at most one request every 3 seconds, one connection, counted across all your machines; limits may change. - [arXiv API terms](https://info.arxiv.org/help/api/tou.html)
- 2026 forum users report HTTP 429 while under the limit (anecdotal, no official explanation found). - [arXiv API group](https://groups.google.com/a/arxiv.org/g/api)
- Bulk full text has separate guidance. - [arXiv bulk data](https://info.arxiv.org/help/bulk_data.html)

Unpaywall
- 100,000 calls/day; version 2 is the only supported version; heavier use should take the database snapshot. An email is required. - [Unpaywall REST API](https://unpaywall.org/products/api)
- A secondary article says the keyword search `GET /v2/search` was retired on 18 September 2026 (410 Gone); DOI lookup is not reported as changed. Not confirmed on the official page. - [DEV Community article](https://dev.to/landisaac1/unpaywall-in-practice-finding-legal-open-access-full-text-with-the-browser-extension-and-doi-api-33ok)

PubMed (NCBI E-utilities)
- 3 requests/s per IP without a key; 10 requests/s with `api_key` (per key, across machines); higher by negotiation; over-limit gets 429. - [E-utilities introduction](https://www.ncbi.nlm.nih.gov/books/NBK25497/); [NCBI Insights](https://ncbiinsights.ncbi.nlm.nih.gov/2017/11/02/new-api-keys-for-the-e-utilities/)

### Inferences
- A sensible default set: OpenAlex for discovery and the citation graph, Semantic Scholar as a second index and for citation context, Crossref for DOI metadata and retraction checks, Unpaywall for legal open-access copies, arXiv for preprints, PubMed only when the topic is biomedical.
- With a $1/day budget, an agent should log OpenAlex spend and cache responses.
- Each API should have its own serial queue; parallel subagents sharing one key or IP will exceed the arXiv and Semantic Scholar limits quickly.

### Gaps
- Per-call OpenAlex prices not retrieved ([example costs](https://help.openalex.org/access/example-costs/) exists).
- Semantic Scholar licence text, and the maximum `limit` per page (100 vs 1000 conflict), not verified.
- Data reuse licences for OpenAlex, Crossref and Unpaywall were not checked.
- CORE, DBLP, Europe PMC, NASA ADS were not researched.

## What MCP servers or agent skills give access to them?

### Takeaway
Hosted options from vendors exist (Anthropic PubMed, Consensus, Scite, Ai2 Asta); community multi-source MCP servers exist but are young and unaudited. "Verified" here means only that a search returned the repo or vendor page; none was installed or tested.

### Cited Findings
- Consensus has an official MCP server (`https://mcp.consensus.app/mcp`) and a Claude connector listing; its repo claims 400M+ papers (other sources say 200M or 220M). - [Consensus MCP repo](https://github.com/Consensus-NLP/consensus-mcp); [Claude connector page](https://claude.com/marketplace/connectors/consensus)
- Anthropic's PubMed connector (`https://pubmed.mcp.claude.com/mcp`, search plus PMC full text), Scite's MCP server (announced March 2026) and Ai2's Asta Scientific Corpus Tool (`https://asta-tools.allen.ai/mcp/v1`, over the Semantic Scholar graph, API key by request form) were reported by the same search. Exact source page for each was not pinned down; check vendor docs. - [University of Calgary MCP guide](https://libguides.ucalgary.ca/c.php?g=732144&p=5424862); [SMU library article](https://library.smu.edu.sg/topics-insights/what-if-claude-or-chatgpt-could-search-academic-databases-you-and-then-do-something)
- Community MCP servers: [openags/paper-search-mcp](https://github.com/openags/paper-search-mcp) (many sources, includes CLI and skills); [Academix](https://github.com/xingyulu23/Academix) (OpenAlex, DBLP, S2, arXiv, Crossref); [find-research-papers-mcp](https://github.com/surendranb/find-research-papers-mcp) (arXiv, OpenAlex, Crossref, S2, PubMed); [Sci-paper-mcp](https://github.com/eikrad/Sci-paper-mcp) (arXiv, S2, OpenAlex, retraction flags, OA PDF); [smaniches/semantic-scholar-mcp](https://github.com/smaniches/semantic-scholar-mcp); [BlaineHeffron/paper-search-mcp](https://github.com/BlaineHeffron/paper-search-mcp) (adds NASA ADS, Europe PMC and others); [ibid-mcp](https://github.com/Eryc123Y/ibid-mcp) (self-described pre-alpha).
- A registry search of the claude.ai connector directory from this session for scholarly keywords returned no results; the tool notes it covers only part of the directory (session tool result, no URL).
- The local last30days engine: a grep of `SKILL.md`, `scripts/last30days.py` and `scripts/lib/*.py` in `/home/user/last30days-skill` found no mention of arXiv, OpenAlex, Semantic Scholar, PubMed or Crossref (local repository check, no URL).

### Inferences
- last30days is a community-signal and recency tool (Reddit, X, YouTube, web). It can surface new preprints, tools and debates but should not be the literature search of record.
- A generic deep-research skill (web search plus fetch plus subagents) is useful for scoping and synthesis, but it is not a reproducible database search. Pair it with direct API calls that log query, date and hit count.
- For an auditable pipeline, a short own script against the official APIs is easier to document than a third-party MCP server.

### Gaps
- No licence, maintenance or security review of any community server.
- Scite pricing and plan requirements unconfirmed.
- No check of which academic-research agent skills (as opposed to MCP servers) are maintained.

## What do systematic review methods say that applies here?

### Takeaway
The consistent position is that AI may assist if it is validated for the task, overseen by a human and reported; responsibility stays with the authors. PRISMA-S covers search reporting, TARCiS covers snowballing, and PRISMA-trAIce is a proposal that the PRISMA Executive does not endorse.

### Cited Findings
- PRISMA-S is a 16-item extension: information sources (items 1-7), search strategies (8-13, including full strategies for each source as run), peer review of the search (14, e.g. PRESS), managing records (15-16). - [PRISMA-S paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC7839230/); [checklist](https://equator-network.org/reporting-guidelines/prisma-s/PRISMA-S-checklist.pdf)
- TARCiS (Delphi consensus) gives terminology and reporting items for citation searching: iterations, citation index tools used, and how results were screened, and how to show it in the PRISMA 2020 flow diagram. - [TARCiS, BMJ accepted manuscript](https://eprints.whiterose.ac.uk/id/eprint/214348/8/Hirt_etal_BMJ_Guidances_On_Terminology_AAM.pdf)
- Joint 2025 position statement (Cochrane, Campbell, JBI, CEE): endorses RAISE; synthesists remain accountable, including for the decision to use AI; AI use must not undermine rigour, needs human oversight and must be reported. - [position statement](https://pmc.ncbi.nlm.nih.gov/articles/PMC12594113/)
- RAISE is three papers: recommendations for practice (1), building and evaluating tools (2), selecting and using tools (3). - [Cochrane news](https://www.cochrane.org/about-us/news/how-cochrane-advancing-responsible-ai-evidence-synthesis)
- RAISE 3 (seen as consultation draft v3.x, 13 March 2026): do not use AI that is not validated for the proposed use; report purpose, which stages it affected and justification including evidence of soundness; watch for tools that train on your input or take rights over your work. - [RAISE 3 draft](https://osf.io/download/fzatq/)
- PRISMA-trAIce (Holst et al., JMIR AI 2025) proposes a modular PRISMA 2020 extension covering AI tool identification, human-AI interaction and performance evaluation; the authors call it a starting point. - [paper](https://ai.jmir.org/2025/1/e80247); [PMC](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12694947/)
- A 2026 JMIR AI letter from the PRISMA Executive says it does not endorse PRISMA-trAIce as a PRISMA checklist because its development did not follow their process. - [letter](https://ai.jmir.org/2026/1/e104210/PDF)
- LLM data extraction accuracy in a 2026 systematic review ranged from 47% to 99.9%; recommended only as an assistant within dual extraction with human verification; categorical data extracts more reliably than numerical outcomes; few-shot and structured output tend to help. - [J Biomed Inform](https://www.sciencedirect.com/science/article/abs/pii/S1532046426001103)
- A 2026 prospective study of three commercial LLMs found no-error rates of about 82-92% for background data and about 28-81% for outcome data. - [Frontiers in Digital Health](https://www.frontiersin.org/journals/digital-health/articles/10.3389/fdgth.2026.1799623/full)
- Preprint: 3-13% of citation URLs from LLMs and deep research agents were hallucinated and 5-18% non-resolving; the deep research agent with most URLs per query (gemini-2.5-pro-deepresearch) had the highest hallucination rate (13.3%). - [arXiv 2604.03173](https://arxiv.org/html/2604.03173v1)

### Inferences

Proposed staged pipeline (a design recommendation, not a published standard):

| Stage | What the agent does | Tools | Check before moving on |
|---|---|---|---|
| 1. Framing | Drafts question, sub-questions, inclusion/exclusion criteria, key terms and synonyms (for engineering: system, operating regime, quantity measured, method) | LLM | Human approves and freezes a written protocol |
| 2. Scoping | Quick pass for reviews, seminal papers, vocabulary, known datasets | deep-research skill, OpenAlex, S2 | Human picks 5-15 seed papers known to be relevant |
| 3. Search | Writes boolean queries per database, runs them, logs source, exact string, filters, date, hit count; dedupes by DOI then title/year | APIs; human-run Scopus / ARC exports | All seeds retrieved (recall test); PRISMA-S log; second person reviews the strategy (PRESS) |
| 4. Snowballing | Backward and forward citation chasing from included papers, iterating until no new inclusions | OpenAlex `cites:`/`referenced_works`, S2 citations/references | Record iterations and tools per TARCiS |
| 5. Screening | Title/abstract decisions with a quoted reason and criterion ID; unsure goes to human | LLM, spreadsheet or review tool | Pilot on a human-labelled sample and measure sensitivity first; humans check excludes by sample or in full; never let the agent's exclusion be unreviewed in a formal review |
| 6. Full text | Fetches legal OA copies; lists what must be obtained through the library | Unpaywall, arXiv, PMC | Mark each record full-text / abstract-only; parse check on tables, equations, figures |
| 7. Extraction | Fills a fixed schema, each value with page/table reference and quote; unit and operating condition recorded; missing stays blank | LLM | Human verifies all numerical values used in conclusions; dual extraction for formal reviews |
| 8. Synthesis | Compares by regime and method, reports disagreements, separates source findings from its own inference | LLM | Every claim maps to an extraction row; no new sources introduced here |
| 9. Citation verification | Resolves each DOI/URL, compares title, authors, year; checks retraction status; confirms the source supports the sentence, ideally with a fresh agent | Crossref, OpenAlex | Zero unresolved references; unsupported claims removed |
| 10. Staying current | Re-runs saved queries with date filters, forward-citation checks on key papers | Scheduled agent task, database alerts, arXiv listings; last30days for community signal | Log run date; new items go through stage 5 |

- For a non-systematic engineering review, keep the protocol, search log and citation verification even if dual screening is dropped, and do not call the result "systematic".
- Report AI use with tool, model, version, date, stage, prompt and validation result; trAIce items can serve as a memory aid while stating PRISMA 2020 / PRISMA-S as the standards followed.

### Gaps
- The PRISMA 2020 checklist wording on automation tools (selection, data collection, risk of bias items) was not retrieved; check the [PRISMA site](https://www.prisma-statement.org/) before citing item numbers.
- Final (non-draft) RAISE versions and dates not confirmed.
- An official PRISMA AI extension under development by the PRISMA Executive: status not established.
- No reliable screening sensitivity/specificity figures were retrieved for 2026.
- No study of agentic pipelines for engineering literature reviews was found (not searched exhaustively; evidence above is mostly health sciences).

