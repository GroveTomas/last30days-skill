# Scout with agents, then verify every citation

The best approach is a division of labor: **use last30days to scout recent chatter, use deep-research to scope and synthesize, run the literature search of record in scholarly databases, and check every citation in a separate pass**. Neither skill is a literature review tool. last30days has no scholarly connector, and deep-research has no search protocol, screening log or independent citation check. Agents save real time on framing, query drafting, triage and drafting, but in the two comparisons found, deep research tools used alone missed about half or more of the relevant studies. The workflow below is a design recommendation that has not been tested end to end. **Evidence caveat: most external figures and policy statements here come from search-result summaries because the pages could not be opened, so check each against its source before you reuse it.** Statements about the two skills come from reading their files; last30days was run only offline.

## last30days finds leads, not literature

The engine searches social, developer, video, market and web sources, with **no connector for arXiv, OpenAlex, Semantic Scholar, PubMed or Crossref** ([source list](../scripts/lib/pipeline.py)). Papers surface only when someone posts them or a web backend returns them, and web search needs an API key. Ranking combines topical relevance, recency, source type and popularity ([reranker](../scripts/lib/rerank.py)). None of that measures whether a claim is right, and an absence of posts says nothing about an absence of published work.

It is good for a weekly horizon scan: names of new preprints, datasets and tools, complaints in code issues, and reaction to a specific paper. Save the raw output, because the skill's synthesis instructions tell the agent to leave URLs out of its answer ([SKILL.md](../SKILL.md)).

```bash
# See what is configured
FROM_BROWSER=off python3 scripts/last30days.py --diagnose

# Scan technical communities and keep the URLs
FROM_BROWSER=off python3 scripts/last30days.py "topic keywords" \
  --search=reddit,hn,github --subreddits=MachineLearning \
  --lookback-days=30 --emit=md --save-dir=./scan

# Keep a running store for repeat checks
FROM_BROWSER=off python3 scripts/last30days.py "topic keywords" --search=hn,reddit --store
python3 scripts/store.py search "benchmark"
```

Three traps matter. First, **SKILL.md tells the agent to use `--days=N`, which does not exist**; the script silently ignores it and any other unknown flag, so use `--lookback-days` ([argument parsing](../scripts/last30days.py)). Second, a longer lookback is only partial: the recency score still stops at 30 days ([dates.py](../scripts/lib/dates.py)) and public Reddit search stays at one month ([reddit_public.py](../scripts/lib/reddit_public.py)). Third, **your topic leaves the machine** for every enabled source and any configured LLM or search vendor. By default the engine also tries to read some browser cookies ([env.py](../scripts/lib/env.py)) and uses an existing `gh` token for GitHub ([github.py](../scripts/lib/github.py)). Set `FROM_BROWSER=off`, narrow `--search`, and never use unpublished or confidential wording as a topic.

A live test on 2026-12-25 with a generic topic returned nothing. The network blocked Reddit and Hacker News, and GitHub rejected the query with HTTP 422 because [the search](../scripts/lib/github.py) omits the required `is:issue` or `is:pull-request` qualifier (confirmed with one direct API call using this session's token). Check that sources actually returned items before you read an empty result as silence.

## deep-research needs your protocol written into the question

The skill splits a question among parallel web researchers and hands their notes to one report writer. It requires inline URL citations, forbids fabrication and records gaps (read from its SKILL.md, researcher.md and report-writer.md). It does not log searches, screen records or have anyone re-open a cited source, and each researcher stops at about 15 tool calls. The writer also drops hedging and works only from the notes, which can flatten real uncertainty.

You can tighten it by putting the rules in the question itself, since the writer's prompt carries the question but has no separate constraints field. This block is untested:

```text
Question: <one narrow question: system, method, comparison, outcome>
Scope: publications <from>-<to>; include <...>; exclude <...>
Sources: peer-reviewed papers and preprints, labelled as such. Scholarly databases first.
  Treat the PDFs in <folder> as primary sources.
Log: database, exact query, date and hit count for every search, in a separate file.
Citations: authors, year, title, venue, DOI or URL, and FULL TEXT / ABSTRACT / SNIPPET.
  Quote the supporting sentence, with page, for every number.
Verification: after drafting, a separate agent re-opens each source, confirms it exists
  and is not retracted, and marks each claim supported / partial / unsupported.
Output: report, limitations, evidence table, paywalled items I must fetch.
These rules apply to the researchers and the report writer. This is not a systematic review.
```

Prompting improves traceability but cannot create database access. For that, add a connector or call the APIs. OpenAlex and Semantic Scholar cover discovery and citation chasing, Crossref covers DOI metadata and [retraction data](https://www.crossref.org/documentation/retrieve-metadata/retraction-watch/), and [Unpaywall](https://unpaywall.org/products/api) finds legal open copies. All have free routes with [rate or usage limits](https://help.openalex.org/access/pricing/), so parallel agents need throttling. Dedicated tools such as [Elicit](https://claude.com/connectors/elicit), [Consensus](https://consensus.app/home/features/corpus/) and [Asta](https://allenai.org/papers/asta-guide) search scholarly corpora, but several share the same underlying index, so [using two is not independent coverage](https://eppi.ioe.ac.uk/CMS/Portals/0/Andrew%20Booth%20Agentic%20AI%20tools.pdf).

## A working link does not prove the claim

Two 2026 preprints show why verification is its own step. One found **3-13% of citation URLs from models and research agents were invented** ([URL study](https://arxiv.org/abs/2604.03173)). The other found link validity above 94% but **citation factual accuracy of only 39-77%**, getting worse as agents made more tool calls ([attribution study](https://arxiv.org/abs/2605.06635)). A URL checker in a correction loop cut dead links to under 1% in the first study, but it does not test whether the source supports the sentence.

Search recall is the second weak point. In one orthopaedic question set, two agent modes found **47.5% and 40.9% of the target articles against 85.2% for a human team** ([comparison](https://www.arthroplastytoday.org/article/S2352-3441(26)00084-1/fulltext)). A study of 50 ophthalmology review topics put two deep research tools near 38% recall ([study](https://onlinelibrary.wiley.com/doi/10.1111/aos.70277)). Screening looks better, with pooled sensitivity of 0.81 and a wide interval in a [meta-analysis of mostly older models](https://www.researchgate.net/publication/391694422_Evaluating_large_language_models_for_titleabstract_screening_a_systematic_review_and_meta-analysis_development_of_new_tool). For extraction, a [review of 27 studies](https://www.sciencedirect.com/science/article/abs/pii/S1532046426001103) recommends the model as an assistant with human verification, not on its own. This evidence is mainly medical and may not transfer to your field.

## Run it in seven steps with human gates

| Step | Agent does | Tool | You check before moving on |
|---|---|---|---|
| 1. Frame | Draft question, criteria, synonyms | LLM | Approve and freeze it |
| 2. Scout | Find vocabulary, reviews, recent leads | deep-research, last30days | Pick 5-15 seed papers you know are relevant |
| 3. Search | Run logged queries, deduplicate, follow citations both ways | Scholarly APIs, library databases | Every seed paper is retrieved |
| 4. Screen | Include or exclude with a quoted reason | LLM | Test on your own labels first; review exclusions |
| 5. Extract | Fill a fixed table with page and quote | LLM on full text | Verify every number you rely on |
| 6. Synthesize | Compare findings, mark own inferences | deep-research on the vetted set | Every claim traces to a table row |
| 7. Verify | Resolve DOIs, match metadata, check retractions and support | Fresh agent, Crossref | Open every load-bearing source yourself |

Afterwards, rerun the saved database queries for new papers and use last30days for community signal. For a formal systematic review, follow [PRISMA-S](https://pmc.ncbi.nlm.nih.gov/articles/PMC7839230/) for search reporting and the joint [position statement on AI in evidence synthesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC12594113/), which keeps authors accountable and requires oversight and disclosure. Journal rules differ, so log tool, model, date and purpose, and check the target venue; for example, one [publisher policy](https://open.ieee.org/author-guidelines-for-artificial-intelligence-ai-generated-text/) asks authors to disclose generated content in the acknowledgments. Check database and publisher licences before feeding their full text to any model.

## Conclusion

The useful unit of agentic research is the audit trail, not the report. A polished narrative with live links can still misstate its sources, while a plain table of queries, decisions, quotes and verification results lets you or a reviewer find the errors. Ask the agent for that table first and the prose last.

Two questions remain open. No evaluation of either skill on academic tasks was found in the material reviewed, and no study showed how much stricter prompting reduces citation errors. A cheap test is to run the workflow on a topic you already know well, then count the papers it missed and the claims that fail when you open the source.
