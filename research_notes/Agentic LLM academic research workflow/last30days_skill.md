# The last30days skill: actual behavior and fit for academic research

All citations are to files in /home/user/last30days-skill (commit 01812ec), verified 2026-12-25. Only `--help`, `--diagnose` and `--mock` runs were executed (empty config, `FROM_BROWSER=off`, scratch HOME). No live queries. Claims about how external services behave were not tested.

## Which sources are searched, and is any of them scholarly?

### Takeaway
It searches social, developer, video, market and web sources. It has no scholarly connector (no arXiv, Semantic Scholar, OpenAlex, PubMed or Crossref); papers can only surface indirectly as links in posts, web-search hits or a Perplexity answer.

### Cited Findings
- Accepted source names: reddit, x, youtube, tiktok, instagram, hackernews, bluesky, truthsocial, polymarket, grounding (web), xiaohongshu, github, perplexity, xquik - [pipeline.py L54-80](scripts/lib/pipeline.py)
- `--search` aliases: hn, bsky, truth, web, xhs. `threads` and `pinterest` have retrieval code but are missing from the accepted list, so `--search=threads` / `--search=pinterest` are rejected - [last30days.py parse_search_flag](scripts/last30days.py), [pipeline.py L54-80, L118-123](scripts/lib/pipeline.py)
- A case-insensitive grep of scripts/, SKILL.md and README.md for arxiv, semantic scholar, openalex, pubmed, crossref, scholar, doi returned no matches. `--search=arxiv` prints "Unknown search source: arxiv" (offline run) - [last30days.py](scripts/last30days.py)
- GitHub search covers issues and PRs (`/search/issues`, `created:>from_date`, sorted by reactions), not repository discovery by keyword - [github.py L24, L164-175](scripts/lib/github.py)
- Hacker News: Algolia search, stories only, more than 2 points, query reduced to a "core subject" - [hackernews.py L90-101](scripts/lib/hackernews.py)
- Web search needs a paid or free-tier key (Brave, Exa, Serper or Parallel). Without one the engine has no web source - [grounding.py web_search](scripts/lib/grounding.py), [pipeline.py L111-112](scripts/lib/pipeline.py)
- Undated web results are discarded (`require_date = source == "grounding"`) - [normalize.py L61](scripts/lib/normalize.py)
- Perplexity (Sonar Pro, or Deep Research with `--deep-research`) returns one synthesis item dated "today" plus one undated item per citation URL; the synthesis snippet is cut at 2,000 characters - [perplexity.py](scripts/lib/perplexity.py)
- SKILL.md tells the host agent to run its own WebSearch after the script; this is outside the Python engine - [SKILL.md L787-791](SKILL.md)

### Inferences
- An arXiv or journal page will appear only if a web backend returns it with a parseable date inside the window, or if someone posted it. Coverage is incidental and cannot be measured.

### Gaps
- How often arXiv links actually appear for a given research topic was not tested (no live queries).

## How are results ranked, and is the 30-day window configurable?

### Takeaway
Ranking favours lexical or LLM-judged topical relevance, then rank fusion, recency, source type and popularity; nothing assesses scholarly quality. `--lookback-days` changes the filter window, but several sources and the recency score stay tied to about 30 days.

### Cited Findings
- Per-stream score: 0.65 local relevance (token overlap) + 0.25 freshness + 0.10 engagement; items below 0.15 relevance are pruned unless that would leave nothing - [signals.py L163, L194-221](scripts/lib/signals.py)
- Streams are merged by weighted reciprocal rank fusion (K=60) with a cap of 3 items per author - [fusion.py L10, L40, L125](scripts/lib/fusion.py)
- Final score: 0.60 rerank + 0.20 normalized RRF + 0.10 freshness + 0.05 source quality + 0.05 engagement; rerank below 20 multiplies the total by 0.3 - [rerank.py L196-206](scripts/lib/rerank.py)
- The LLM reranker sees only title (220 chars) and snippet (420 chars), and is told it judges a "last-30-days research pipeline" - [rerank.py L105-150](scripts/lib/rerank.py)
- With no LLM key the "rerank" score is 70% token overlap, 20% freshness, 10% source quality - [rerank.py L180-188](scripts/lib/rerank.py)
- Source quality weights: Hacker News 0.8, YouTube 0.85, X 0.68, Reddit 0.6; web, GitHub and Perplexity are absent from the table and get the 0.6 default (the comment saying web is the 1.0 baseline does not match the code) - [signals.py L9-25](scripts/lib/signals.py)
- A second "fun" score (humor, virality) is computed for every run - [rerank.py L212-260](scripts/lib/rerank.py)
- `--lookback-days N` (default 30) sets from_date/to_date - [last30days.py L168](scripts/last30days.py), [dates.py get_date_range](scripts/lib/dates.py). Offline `--mock --lookback-days=90` showed range 2026-09-26 to 2026-12-25.
- **`--days` does not exist, and SKILL.md tells the agent to use it** (`--days=N`, L825, L1213). `parse_known_args` silently drops it: offline runs with `--days=7` and `--days 7` both reported the default 2026-11-25 to 2026-12-25 - [SKILL.md L825](SKILL.md), [last30days.py L215-217](scripts/last30days.py)
- Any other misspelled or nonexistent flag is likewise silently ignored - [last30days.py L217](scripts/last30days.py)
- Recency score has a fixed 30-day horizon; anything older scores 0 regardless of the lookback - [dates.py L106](scripts/lib/dates.py)
- Public Reddit search hardcodes `t=month`, so a longer lookback does not reach older Reddit posts through this path - [reddit_public.py L204, L209](scripts/lib/reddit_public.py)
- YouTube's date filter is soft: if fewer than 3 videos are in the window, all results are kept and sorted by views - [youtube_yt.py L296-308](scripts/lib/youtube_yt.py). The later normalize step drops dated out-of-window items, except for how-to ("evergreen_ok") queries where nothing else survives - [normalize.py L60-68](scripts/lib/normalize.py)
- Items with no date are kept for every source except web - [normalize.py L11-30, L61](scripts/lib/normalize.py)

### Inferences
- `--lookback-days=90` or 365 is partial: it helps HN, GitHub and dated web search most; Reddit (public) stays at a month.
- Popularity and recency are signals of attention, not of correctness.

### Gaps
- Ranking quality on academic topics was not measured.

## Which options help with research?

### Takeaway
The useful ones are `--search`, `--plan`, `--subreddits`, `--lookback-days`, `--deep`, `--emit=json`, `--save-dir`, `--store` and the store/watchlist/briefing scripts. All flags below appear in `--help`.

### Cited Findings
- Full flag list: `--emit {compact,json,context,md}`, `--search`, `--quick`, `--deep`, `--debug`, `--mock`, `--diagnose`, `--save-dir`, `--save-suffix`, `--store`, `--x-handle`, `--x-related`, `--web-backend {auto,brave,exa,serper,parallel,none}`, `--deep-research`, `--plan`, `--subreddits`, `--tiktok-hashtags`, `--tiktok-creators`, `--ig-creators`, `--lookback-days`, `--auto-resolve`, `--github-user`, `--github-repo` - [last30days.py build_parser](scripts/last30days.py)
- Depth (items per stream / fusion pool / rerank shortlist): quick 6/15/12, default 12/40/40, deep 20/60/60. `--quick` also disables the X handle follow-up and thin-source retry - [pipeline.py L48-52, L539, L688](scripts/lib/pipeline.py)
- `--plan` takes JSON (string or file): intent, freshness_mode (strict_recent | balanced_recent | evergreen_ok), cluster_mode, source_weights, subqueries[{label, search_query, ranking_query, sources, weight}] - [planner.py L119-169](scripts/lib/planner.py)
- Plan limits: at most 2 subqueries for factual/concept intent, 4 for comparison, 3 otherwise; at non-quick depth each subquery's `sources` list is overwritten with the intent's default set - [planner.py L274-297, L516-521](scripts/lib/planner.py)
- A plan's `search_query` is ignored for Reddit, YouTube, TikTok and Instagram, which use the raw topic - [pipeline.py L803, L858, L880, L894](scripts/lib/pipeline.py)
- Invalid `--plan` JSON only prints a warning and the run continues with the internal planner - [last30days.py L278-281](scripts/last30days.py)
- The query-cleaning step strips words such as "best", "latest", "methods", "review", "tools"; e.g. "best methods for solid state battery research" reduces to "solid state battery research" (and a 3-word retry to "solid state battery") - [query.py](scripts/lib/query.py)
- `--subreddits` searches each named subreddit and also runs a global Reddit search - [reddit_public.py L301-347](scripts/lib/reddit_public.py)
- `--save-dir` writes `<topic-slug>-raw[-suffix].md` with the full dump (`.json` with `--emit=json`); a second save on the same name gets a date suffix, and a third on the same day overwrites that one - [last30days.py L89-109](scripts/last30days.py)
- `--store` writes ranked findings (URL, title, author, content, summary, scores) to SQLite at `~/.local/share/last30days/research.db`, deduplicated by URL with sighting counts and full-text search. It has no DOI, venue, or paper-author fields - [store.py L26, L69-92, L648-690](scripts/store.py)
- `store.py` subcommands: `query <topic> [--since 7d]`, `search <text> [--limit]`, `trending [--days]`, `stats` - [store.py L729-755](scripts/store.py)
- `watchlist.py` subcommands: `add <topic> [--weekly] [--schedule] [--queries a,b]`, `remove`, `list`, `run-one`, `run-all`, `config {delivery,budget}`. Runs use `--quick --lookback-days 90`, only the first of `--queries`, at most 25 findings, and no `--search`/`--subreddits` - [watchlist.py L170-200](scripts/watchlist.py)
- The watchlist stores a cron string, but no code in watchlist.py schedules anything; `run-all` must be triggered externally. `_run_topic` never records `token_cost`, so the daily budget check has no cost data from these runs - [watchlist.py L89-200](scripts/watchlist.py)
- `briefing.py generate [--weekly] [--since]` and `show [--date]` build JSON digests from the store under `~/.local/share/last30days/briefs` - [briefing.py L25-264](scripts/briefing.py)
- There are two SKILL.md files: the root one (the user-facing workflow that `scripts/sync.sh` deploys) and `skills/last30days/SKILL.md`, which calls itself an internal spec, although README calls it the source of truth - [sync.sh L69](scripts/sync.sh), [skills/last30days/SKILL.md](skills/last30days/SKILL.md), [README.md L15](README.md)

### Inferences
Suggested invocations (flags verified to exist; not run live; queries are placeholders):

```bash
# 1. See what is configured; sends no query (may probe for X/Bird status)
python3 scripts/last30days.py --diagnose

# 2. Technical-community scan, limited third parties
FROM_BROWSER=off python3 scripts/last30days.py "topic keywords" \
  --search=reddit,hn,github --subreddits=MachineLearning,LocalLLaMA \
  --lookback-days=30 --emit=md --save-dir=./scan

# 3. Preprint/tool mentions, web included (needs a web key)
python3 scripts/last30days.py "topic keywords arxiv" \
  --search=web,hn,reddit --web-backend=exa --lookback-days=90 --deep --emit=json --save-dir=./scan

# 4. Repeated monitoring
python3 scripts/last30days.py "topic keywords" --search=hn,reddit --store
python3 scripts/store.py search "benchmark"
python3 scripts/watchlist.py add "topic keywords" --weekly
python3 scripts/watchlist.py run-all      # trigger from your own cron
python3 scripts/briefing.py generate --weekly
```
- Adding "arxiv" to the topic is a heuristic for biasing web/social hits; it is not a connector and was not tested.
- A sound agentic pattern is: last30days for leads, then verify every paper in a scholarly index (arXiv, OpenAlex, Semantic Scholar, PubMed) with a separate deep-research or search tool before citing.

### Gaps
- The `--emit=context` and `json` schemas were not inspected in detail.

## What credentials does each source need, and what works with none?

### Takeaway
With no keys: Reddit (public JSON), Hacker News, Polymarket; GitHub if a token or logged-in `gh` exists; YouTube if `yt-dlp` is installed. Web search, X and the LLM planner/reranker all need keys or cookies.

### Cited Findings
- Availability rules: reddit, hackernews, polymarket always; github with `GITHUB_TOKEN` or `gh`; youtube with `yt-dlp` or ScrapeCreators key; tiktok/instagram with `SCRAPECREATORS_API_KEY`; x with `XAI_API_KEY` or `AUTH_TOKEN`+`CT0`; bluesky with `BSKY_HANDLE`+`BSKY_APP_PASSWORD`; truthsocial with `TRUTHSOCIAL_TOKEN`; web with `BRAVE_API_KEY`/`EXA_API_KEY`/`SERPER_API_KEY`/`PARALLEL_API_KEY`; perplexity with `OPENROUTER_API_KEY` and `INCLUDE_SOURCES=perplexity`; xquik with `XQUIK_API_KEY`; threads/pinterest with ScrapeCreators plus opt-in; xiaohongshu with a local logged-in service - [pipeline.py L94-126](scripts/lib/pipeline.py), [env.py](scripts/lib/env.py)
- Offline `--diagnose` with empty config on this machine: available reddit, hackernews, polymarket, github (via installed `gh`); `local_mode: true` - [pipeline.py diagnose](scripts/lib/pipeline.py)
- Without any LLM key the planner and reranker are deterministic/local - [providers.py L283-289](scripts/lib/providers.py)
- LLM provider auto-order: Google/Gemini, OpenAI, xAI, OpenRouter - [providers.py L263-282](scripts/lib/providers.py)
- Keys load from environment variables, then `.claude/last30days.env` found by walking up from the current directory, then `~/.config/last30days/.env` - [env.py L193-230](scripts/lib/env.py)
- Python 3.12+ is required - [last30days.py L17-35](scripts/last30days.py)
- `--deep-research` requires `OPENROUTER_API_KEY`; the help text states about $0.90 per query. If `--search` is used it must include `perplexity`, or the source is filtered out - [last30days.py L160](scripts/last30days.py), [pipeline.py L188-192](scripts/lib/pipeline.py)

### Inferences
- The `skills/last30days/SKILL.md` statements that a reasoning provider is "required" and that ScrapeCreators "enables Reddit" are out of date relative to the code (local mode works; public Reddit needs no key).

### Gaps
- Current pricing, quotas and terms of the third-party APIs were not verified.
- Whether unauthenticated Reddit JSON search currently works from a given network was not tested; code handles 403/429 by returning nothing.

## What data leaves the machine, and to whom? (confidentiality)

### Takeaway
The topic text (and derived queries) goes to every enabled source, and with keys also to LLM and search vendors; there is no confidentiality or offline research mode. It can also read browser session cookies and an existing GitHub CLI token without an explicit opt-in at run time, so confidential customer or project terms must not be used as topics.

### Cited Findings
- Query recipients by source: reddit.com; hn.algolia.com; gamma-api.polymarket.com; api.github.com; YouTube (via yt-dlp); api.scrapecreators.com (Reddit fallback, TikTok, Instagram, Threads, Pinterest, YouTube fallback); api.x.ai or X through the vendored Bird client with the user's cookies; bsky.social; truthsocial.com; xquik.com; api.search.brave.com, api.exa.ai, google.serper.dev, api.parallel.ai; openrouter.ai (Perplexity) - [scripts/lib/](scripts/lib/) (URL constants in reddit_public.py, hackernews.py, polymarket.py, github.py, reddit.py, bluesky.py, truthsocial.py, grounding.py, perplexity.py)
- With an LLM key, topic plus scraped titles/snippets/comments go to generativelanguage.googleapis.com, api.openai.com, api.x.ai or openrouter.ai for planning, reranking and fun scoring - [providers.py L17-22](scripts/lib/providers.py), [rerank.py](scripts/lib/rerank.py)
- Reddit is always available, so a run without `--search` always sends the topic to at least reddit.com, HN Algolia and Polymarket - [pipeline.py L96-104](scripts/lib/pipeline.py)
- `--mock` returns fixtures instead of retrieving; it is for testing, not research - [pipeline.py L780-781](scripts/lib/pipeline.py)
- **Browser cookies:** with `FROM_BROWSER` unset, every config load tries to read x.com and truthsocial.com cookies from Firefox and Safari silently; `auto` adds Chrome; `off` disables. This happens even for `--diagnose` - [env.py L285-355](scripts/lib/env.py)
- **GitHub token:** if `GITHUB_TOKEN` is unset the engine runs `gh auth token` and uses that token for GitHub API calls - [github.py L45-63](scripts/lib/github.py)
- **Setup `--github`:** `setup --github` POSTs the user's `gh` token to api.scrapecreators.com to create a ScrapeCreators account - [setup_wizard.py L245-260, L491-514](scripts/lib/setup_wizard.py). `setup` can also run `brew install yt-dlp` - [setup_wizard.py L61-85](scripts/lib/setup_wizard.py)
- Watchlist delivery can POST topic name and counts to a Slack webhook or any https URL, only if configured - [watchlist.py L30-86](scripts/watchlist.py)
- README states "No tracking. No analytics. Your research stays on your machine." A grep for telemetry/analytics libraries in scripts/ found none, but queries do leave the machine as listed above - [README.md L196](README.md)
- The internal spec says it "does not access your personal accounts"; Bird-backed X search uses the user's own session cookies, and GitHub uses the user's token - [skills/last30days/SKILL.md](skills/last30days/SKILL.md), [env.py](scripts/lib/env.py)
- Saved reports, the SQLite DB and briefings are stored unencrypted locally; the root SKILL.md workflow saves to `~/Documents/Last30Days` - [SKILL.md L751](SKILL.md), [store.py L26](scripts/store.py)

### Inferences
- For confidential work: use only generic, public-domain topic wording; no customer names, project details or unpublished performance data. Set `FROM_BROWSER=off`, restrict with `--search`, and do not run `setup --github` without approval.
- Configuring Gemini, OpenAI, xAI (Grok) or Perplexity keys sends data to additional AI services; check your own data-handling rules first, including for ScrapeCreators and search vendors.
- Running inside Claude without any of these keys keeps LLM use to Claude (planning via `--plan`, synthesis by the host agent), although the search queries still go to the sources.

### Gaps
- Data retention and logging policies of the third parties were not reviewed.
- The vendored Bird client and cookie extraction code were not audited line by line.

## Which academic uses does it suit, and which not?

### Takeaway
Suits scouting: recent community discussion, tools, code issues and preprints people are talking about, and weak hints of open problems. It does not suit literature review, systematic search, citation or evidence appraisal.

### Cited Findings
- Stated purpose is recent cross-source evidence on what people are saying, ranked by engagement - [README.md L31-33, L183](README.md), [skills/last30days/SKILL.md](skills/last30days/SKILL.md)
- The synthesis instructions prioritise social signal and tell the agent not to list URLs or add a sources section in the answer - [SKILL.md L1165-1166](SKILL.md)
- The planner forbids temporal and "latest developments" phrasing in search queries and offers only general intents (factual, product, concept, opinion, how_to, comparison, breaking_news, prediction); none is academic - [planner.py L10-19, L150-168](scripts/lib/planner.py)
- The output itself flags evidence as untrusted internet content - [render.py via offline mock output](scripts/lib/render.py)

### Inferences
Suits:
- Weekly horizon scan of a field (watchlist, store, briefing).
- Finding names of new preprints, libraries, datasets or benchmarks that practitioners mention, to then look up at the primary source.
- Collecting practitioner pain points (GitHub issues, HN, niche subreddits) as candidate research-gap signals.
- Gauging reception of a specific public paper or tool by name.

Does not suit:
- Literature review or anything needing completeness or reproducibility: no scholarly index, about 30-day bias, engagement ranking, results change between runs.
- Citation: no bibliographic metadata; the skill's synthesis format suppresses URLs. Take URLs from the saved raw file and cite only the primary paper after reading it.
- Judging validity: scores reflect topical match and popularity.
- Proving a gap: absence of posts is not absence of published work.

### Gaps
- No evaluation of the skill on academic queries was found in the files inspected (scripts/evaluate_search_quality.py was not reviewed).
