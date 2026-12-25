# Deep research agent skills for academic research (as of 2026-12-25)

## What is the installed skill's workflow, what are its citation and verification rules, and where is it weak for academic work?

### Takeaway
The installed skill is a general-purpose narrative-report pipeline (coordinator, parallel web researchers, one report writer). It requires inline URL citations and forbids fabrication, but has no systematic-review protocol and no step where anyone re-checks a citation against its source.

### Cited Findings
Source files (local, read in full 2026-12-25): [SKILL.md](file:///root/.claude/skills/synced/340782fb-8fb0-409f-808b-5cdf528a00e4_fba65ad7-3205-4127-a507-c213acb7453e/deep-research/SKILL.md), [researcher.md](file:///root/.claude/skills/synced/340782fb-8fb0-409f-808b-5cdf528a00e4_fba65ad7-3205-4127-a507-c213acb7453e/deep-research/references/researcher.md), [report-writer.md](file:///root/.claude/skills/synced/340782fb-8fb0-409f-808b-5cdf528a00e4_fba65ad7-3205-4127-a507-c213acb7453e/deep-research/references/report-writer.md)

Coordinator
- Steps: optional follow-up questions, title and folders, decompose, spawn researchers in parallel, at most one extra round, spawn one report writer, deliver with a 3-5 sentence summary. The coordinator never researches or writes files and does not read the other two reference files. - SKILL.md
- Follow-ups are asked only when they would meaningfully change the research (ambiguous terms, jurisdiction, entities). - SKILL.md
- Researcher count: 1 for a single fact, 3 by default, 4-6+ for facets or enumerable sets. Each gets objective, key questions, suggested sources, constraints. - SKILL.md
- The report writer's prompt carries only the question, the notes folder, earlier research and the output path. It has no separate "constraints" field. - SKILL.md step 6

Researchers
- Loop: identify gaps, search (queries generally under 5 words), fetch full pages, repeat. Roughly 10 tool calls is typical and more than 15 is to be avoided. - researcher.md
- Stop when questions are answered, nothing new appears, or about 15 calls. - researcher.md
- Source rules: separate speculation from fact, prefer primary over aggregator, watch for weak-source signals, record conflicts, state gaps. - researcher.md
- Citation rule: "every fact or claim listed in your report must have an inline [Source](URL)"; unsourced items go to Gaps; never fabricate. - researcher.md
- Notes have exactly three parts per question (Takeaway, Cited Findings, Inferences, Gaps) and no other top-level sections. - researcher.md

Report writer
- Reads the notes and does not do more research ("The writer won't do any additional research"). - researcher.md
- Output: ~6-word title, one BLUF paragraph, 3-5 narrative sections, short conclusion; no bullets or numbered lists; tables allowed when they help. Length is tailored to the request and can be long for scientific questions. - report-writer.md
- Cites key claims inline as ([Source](URL)), "not every sentence - cite strategically"; major findings or numbers without a URL in the notes are dropped. - report-writer.md
- "Avoid hedging ('may', 'possibly')", while also "Explicitly state what is uncertain or unknown" and take positions. - report-writer.md

### Inferences
(Weaknesses for academic work. These are absences observed after reading all three files.)
- No protocol: no registered question (PICO or similar), no date/language limits by default, no inclusion/exclusion criteria.
- No reproducible search: search strings, databases, dates and hit counts are not logged; the default tool is general web search, not Scopus, Web of Science, PubMed or OpenAlex.
- No screening log, deduplication, PRISMA flow counts, data-extraction table or risk-of-bias appraisal.
- The 15-call cap per researcher means a few dozen pages at most, far from screening hundreds or thousands of records. Splitting by subtopic is not the same as systematic coverage.
- Paywalls: nothing in the files handles institutional access, and nothing requires recording whether a claim came from full text, abstract or a search summary.
- No independent citation check: the researcher who read a source is the only one who checks it; the writer works from notes. No DOI resolution, retraction check or quote matching.
- URL citations only: no DOI, authors, year, venue, page locator, or peer-review status; no BibTeX/RIS export.
- Intermediate distortion: in the Claude Code environment of this session, search results arrive as a model-written summary and page fetches are answered by a "small fast model" (per the tool descriptions). A claim can therefore be two summaries away from the paper.
- The anti-hedging and BLUF style can flatten academic uncertainty.
- Strengths worth keeping: mandatory gap reporting, conflict noting, notes saved to disk (a partial audit trail).

### Gaps
- No published evaluation of this particular skill was found (no targeted benchmark search for it was run).
- The files do not say which model or search backend is used; that depends on the host environment.

## How should a user write the prompt or constraints to make it behave more academically?

### Takeaway
Put the protocol into the request itself and name it as a constraint for both researchers and writer, and ask for a separate verification pass. Prompting improves traceability but cannot create database access or turn the output into a systematic review.

### Cited Findings
- The coordinator is told to propagate the original question's constraints to each researcher. - [SKILL.md](file:///root/.claude/skills/synced/340782fb-8fb0-409f-808b-5cdf528a00e4_fba65ad7-3205-4127-a507-c213acb7453e/deep-research/SKILL.md)
- Researchers accept "Suggested sources" and "Constraints" lines, so source types can be specified. - [SKILL.md](file:///root/.claude/skills/synced/340782fb-8fb0-409f-808b-5cdf528a00e4_fba65ad7-3205-4127-a507-c213acb7453e/deep-research/SKILL.md)
- A study of deep research citation attribution reports link validity above 94% and relevance above 80% for the strongest frontier models, but only 39-77% factual accuracy of citations, so a working link does not show support (preprint, May 2026; figures seen only in a search summary). - [Cited but Not Verified, arXiv:2605.06635](https://arxiv.org/abs/2605.06635)

### Inferences
Suggested prompt block (my recommendation, untested):

```
Question: <one precise question; population/system, intervention/method, comparator, outcome>
Scope: publications <from>-<to>; languages; include ...; exclude ...
Sources: peer-reviewed articles and preprints (label which). Use scholarly databases/connectors
(OpenAlex, PubMed, Semantic Scholar, <others>) before general web. No blogs or vendor pages as evidence.
Log: for every search record database, exact query, date, hits. Keep a screening table
(record, DOI, include/exclude, reason) in a separate file.
Citations: authors, year, title, venue, DOI/URL, and whether read as FULL TEXT, ABSTRACT or SNIPPET.
Quote the supporting sentence with section/page for every number.
Verification: after drafting, a separate agent re-opens every cited source, checks it exists
(resolve DOI), is not retracted, and supports the claim; mark supported/partial/unsupported.
Output: report plus limitations section, evidence table, list of paywalled items I must fetch.
These constraints apply to researchers AND the report writer. Do not call this a systematic review.
```

- State the constraints as part of the question, because the writer's prompt template only passes the question.
- The verification agent and screening file are not part of the skill; the user has to ask for them. Screening logs need their own file, since the notes format forbids extra top-level sections.
- Supply PDFs (from institutional access) as a local folder and tell researchers to treat them as primary sources.
- Ask for narrow questions and more researchers, or several runs, to get around the per-researcher call budget.
- Human steps remain: run the database searches of record, screen, appraise, and open each key citation.
- Confidentiality: do not put customer or unpublished project details into prompts that drive external search or third-party connectors unless cleared.

### Gaps
- No controlled study was found showing how much prompt constraints of this kind reduce citation errors in this skill or similar ones.

## Which other products, open-source skills and academic tools cover what it lacks, and what does each search?

### Takeaway
General deep research products (Claude, ChatGPT, Gemini) mainly search the web plus whatever you connect; Elicit, Consensus, scite, Asta and Scholar Gateway search defined scholarly corpora. None of these removes the paywall problem entirely or the need to verify citations.

Note on evidence quality: direct fetches of arxiv.org, consensus.app, elicit.com and scite.ai were blocked by this session's network settings, so items from those hosts rest on search-result summaries and should be re-checked before external use.

### Cited Findings
General products
- Claude Research: searches the web and Google Workspace (Gmail, Calendar, Docs) with citations; early beta for Max, Team, Enterprise at launch, 2025-04-15 (old; current plan availability not checked). - [Claude blog](https://claude.com/blog/research)
- A CASRAI guide (2026, secondary) says Claude Research does not disclose queried sources in reproducible form and is unsuitable for a citable systematic review. - [CASRAI](https://casrai.org/guides/claude-for-research-capabilities-and-compliance-limits)
- ChatGPT deep research: 2026-02-10/11 update lets users restrict or prioritise sites and connect apps/MCP, with a full-screen report viewer. - [MacRumors, 2026-02-11](https://www.macrumors.com/2026/02/11/chatgpt-deep-research-mode-document-viewer/); corpus is the web plus connected sources - [OpenAI Academy](https://academy.openai.com/public/resources/deep-research)
- Consensus announced on 2026-05-13 that it works inside ChatGPT deep research (search summary; original announcement not located and the summary did not clearly attribute it). - [possible source: Wikipedia, ChatGPT Deep Research](https://en.wikipedia.org/wiki/ChatGPT_Deep_Research)
- Gemini Deep Research / Deep Research Max (announced 2026-04-21, Gemini 3.1 Pro, public preview in the Gemini API): web plus custom data via MCP. - [Google blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/next-generation-gemini-deep-research/)
- University of Alberta library guide (undated in results): deep research modes in Gemini, ChatGPT, Perplexity and Claude search open web content, not paywalled scholarly content. - [U. Alberta guide](https://guides.library.ualberta.ca/generative-ai/which-tool). This is a statement about default behaviour; connectors (below) can add licensed content.

Academic tools and their corpora
- Elicit: connector listing (June 2026) says "over 125 million academic papers", plus clinical trial search and structured comparison reports; life-sciences R&D focus. - [Claude connector page](https://claude.com/connectors/elicit). A search summary of Elicit's API page gave 138M+ (conflict; [Elicit](https://elicit.com/)).
- Elicit's own May 2026 evaluation on 994 Cochrane reviews: 95.0% search recall, title-only queries, unblinded validators, not preregistered (vendor claim). - [Elicit blog](https://elicit.com/blog). A third-party review reports an independent study in Cochrane Evidence Synthesis and Methods finding 37.9% sensitivity against multi-database searching; original not located, date unknown (unverified). - [search result: fast.io review](https://fast.io/resources/elicit-ai-review-2026/)
- Elicit added PRISMA 2020 support to its Systematic Review product (April 2026, vendor). - [Elicit blog](https://elicit.com/blog)
- Consensus: summer 2026 update says the corpus grew from 250M to 400M+ scholarly sources, including publisher-licensed paywalled full text (vendor). - [Consensus blog](https://consensus.app/home/blog/what-has-changed-in-consensus-summer-26/), [corpus page](https://consensus.app/home/features/corpus/). Older pages say 200-220M. A third-party review names Wiley, Taylor & Francis, Sage, ACS, APA, AAAS and De Gruyter Brill as full-text partners. - [whataidoineed](https://whataidoineed.com/tool/consensus-app)
- scite: database of citation statements classified as supporting, contrasting or mentioning; 2026 secondary figures are about 1.6 billion statements (article counts vary 187M-323M). - [CASRAI](https://casrai.org/guides/scite-ai); an older ETH Zurich page says 1.3 billion statements from 34.3M full-text articles. - [ETH Library](https://library.ethz.ch/en/find-media/media-types/databases-standards-patents/scite.html)
- scite MCP (2026): connects ChatGPT, Claude and others; full text only for openly licensed or entitled content, and publisher content beyond permissive licences only with an explicit MCP amendment. - [scite MCP FAQ](https://scite.ai/mcp/faq)
- Ai2 Asta: about 12M full-text papers and 108M+ abstracts (Feb 2026 guide). - [Asta getting started guide](https://allenai.org/papers/asta-guide)
- A 2026 preprint on Asta's report citations found high citation intensity but considerable instability across repeated queries. - [arXiv:2606.08301](https://arxiv.org/pdf/2606.08301)
- ScholarQA (now Asta's report feature): Semantic Scholar index of 100M+ abstracts and 11.7M full-text papers (2025 paper). - [arXiv:2504.10861](https://arxiv.org/abs/2504.10861)
- OpenScholar (research system, Nature 2026): retrieval over 45M open-access papers. - [Ai2 blog](https://allenai.org/blog/openscholar-nature)
- Scholar Gateway (Wiley, listed Nov 2025): connector that searches Wiley journal literature only; sign-in required. - [Claude connector page](https://claude.com/connectors/scholar-gateway)
- OpenAlex connector for Claude: 250M+ works, citations and authors (metadata index; date of listing not checked). - [Claude connector page](https://claude.com/connectors/openalex)
- Lacuna Research connector: 2.3M ML/AI papers with full text. - [Claude connector page](https://claude.com/connectors/lacuna-research)
- A library-methods presentation notes Elicit, Undermind and Consensus are built on Semantic Scholar, so using several is not independent database coverage (Consensus also uses OpenAlex). - [A. Booth, EPPI-Centre](https://eppi.ioe.ac.uk/CMS/Portals/0/Andrew%20Booth%20Agentic%20AI%20tools.pdf)

Open-source skills
- Imbad0202/academic-research-skills: Claude Code pipeline, latest release v3.24.7 (2026-12-22); deep-research skill (v2.12.1) with 8 modes including literature review, systematic review and fact-check; looks up citations in public scholarly databases; optional OpenAlex/Crossref retraction check. Its own README says rules are mostly prompts with many effects unmeasured, the fuller claim audit is off by default with an uncalibrated AI judge, and it does not establish that research was performed or data are authentic. Licence CC BY-NC 4.0 (non-commercial, which matters for company use). - [GitHub](https://github.com/Imbad0202/academic-research-skills)
- mronkko/claude-academic-research, systematic-review skill: PRISMA-style search, screening, coding, export; needs API keys/MCP servers and a user-confirmed scope file (from a directory listing; repo not opened). - [listing](https://claude-plugins.dev/skills/@mronkko/claude-academic-research/systematic-review)
- poemswe/co-researcher systematic-review skill: targets PRISMA, Cochrane, JBI with risk-of-bias assessment (listing only). - [listing](https://claudeskills.info/skills/poemswe/co-researcher/systematic-review/)

Evaluations
- Rao, Wong, Callison-Burch (April 2026 preprint): deep research agents cite more URLs than search-augmented LLMs and hallucinate them at higher rates; a secondary summary gives 3-13% hallucinated and 5-18% non-resolving across tested systems; a URL-checking tool (urlhealth) in a self-correction loop cut non-resolving URLs to under 1%. - [arXiv:2604.03173](https://arxiv.org/abs/2604.03173)
- Onweller et al. (May 2026 preprint): 39-77% citation factual accuracy for frontier models despite >94% link validity. - [arXiv:2605.06635](https://arxiv.org/abs/2605.06635)
- Zhan et al. (arXiv, Jan 2026, revised later in 2026): end-to-end benchmarks hide hallucinations that accumulate across plan, search and summarise steps; reliability gaps in six agents. - [arXiv:2601.22984](https://arxiv.org/abs/2601.22984)

### Inferences
- Practical stack: Elicit or Consensus (or database searches) for discovery and screening; scite to check how a paper has been cited; Asta as a second, free-standing literature finder; the installed skill for synthesis over a vetted set of PDFs; then a separate citation check (DOI resolution plus claim support).
- URL checking fixes dead or invented links but not misattributed claims; both checks are needed.
- For a PRISMA-grade review, the databases of record, screening decisions and appraisal still need to be run and documented by people; tool output is an aid.

### Gaps
- No peer-reviewed head-to-head comparison of these products on academic literature tasks was found.
- Benchmarks above test model and agent versions that may be older than what the products run in December 2026.
- Current pricing, plan tiers and quotas were not verified.
- Gemini app and Claude Research handling of subscribed paywalled content through connectors was not confirmed from vendor documentation.
- Perplexity, Undermind, SciSpace, OpenEvidence and FutureHouse tools were not researched.
- Preprint and vendor figures need checking against the originals once arxiv.org, elicit.com, consensus.app and scite.ai are reachable.
