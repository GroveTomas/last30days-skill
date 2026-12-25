# Reliability of agentic LLMs for academic research

**Verification status (applies to every number and policy statement below).** Compiled 2026-12-25 from web search results only. Direct page fetches failed (arxiv.org, www.nature.com, retractionwatch.com do not resolve in this session's network), so **no source was opened**. Every figure comes from the search tool's summaries of pages and must be checked against the primary source before citing. These summaries can misattribute or garble numbers. Items marked (secondary) come from a page other than the original study.

## 1. Rates of fabricated or wrong citations and unsupported claims

### Takeaway
Real-looking URLs and existing sources do not mean a claim is supported: reported fabricated-URL rates for agents are in single to low double digits, while claim-level support failures are much higher (about 30% of statements in a 2025 medical study; 39-77% factual accuracy in a 2026 agent study). Rates depend heavily on metric, model and field.

### Cited Findings
- Rao, Wong, Callison-Burch (preprint, submitted 3 Apr 2026): 3-13% of citation URLs hallucinated (no Wayback Machine record), 5-18% non-resolving; 10 models and agents on DRBench (53,090 URLs), 3 models on ExpertQA (168,021 URLs, 32 fields). Counts from a secondary note. Covers URL validity only, not DOIs or author metadata. - [arXiv 2604.03173](https://arxiv.org/pdf/2604.03173); [secondary note](https://bhanneke.github.io/RISE/papers/notes/rao2026detecting/)
- Same study: pooled URL hallucination 10.7% for deep research agents vs 4.8% for search-augmented LLMs; 13.3% Gemini 2.5 Pro Deep Research, 3.5% OpenAI Deep Research (older model versions) (secondary). - [ResearchGate copy](https://www.researchgate.net/publication/403530214_Detecting_and_Correcting_Reference_Hallucinations_in_Commercial_LLMs_and_Deep_Research_Agents)
- "Cited but Not Verified" (preprint, May 2026): frontier models keep link validity above 94% but reach only 39-77% factual accuracy; accuracy falls about 42% on average as tool calls scale from 2 to 150. Models, sample size not retrieved. - [arXiv 2605.06635](https://arxiv.org/html/2605.06635v1)
- Wu et al., Nature Communications 2025 16:3615 (older models): for GPT-4o with Web Search about 30% of statements unsupported and nearly half of responses not fully supported. Secondary pages give 7 LLMs, 800 medical questions, 58,000 statement-source pairs, 50-90% range (unconfirmed). - [Nature Communications](https://www.nature.com/articles/s41467-025-58551-6)
- Linardon et al., JMIR Mental Health 2025 (older model, GPT-4o, June 2025 runs, not a deep-research agent): 176 citations in six literature reviews; 35 (19.9%) fabricated; of 141 real ones only 77 (54.6%) fully accurate. - [JMIR Ment Health](https://mental.jmir.org/2025/1/e80371/)
- Walters & Wilder 2023 (much older): 55% of GPT-3.5 and 18% of GPT-4 citations fabricated; GhostCite 2026 reports 14-95% across 13 LLMs. Both as quoted second-hand in search results. - [arXiv 2604.03173](https://arxiv.org/pdf/2604.03173)
- Published literature: audit of about 2.5 million biomedical papers (Topaz et al., Lancet letter, May 2026) reportedly found about 1 in 277 papers with a fabricated reference in the first seven weeks of 2026, about 1 in 458 by 2025, and over 98% of affected articles with no publisher action (secondary). - [Retraction Watch](https://retractionwatch.com/2026/05/07/one-in-277-pubmed-indexed-papers-in-2026-shows-fabricated-references-says-analysis/)
- ACL/NAACL/EMNLP papers with hallucinated citations reportedly rose from 0.28% (2024) to 2.59% (2025); GhostCite found invalid citations in 1.07% of AI/ML and security papers (secondary). - [three-audit comparison](https://blog.pebblous.ai/report/hallucinated-citation-accumulation-2026-11/en/)
- Hallucinated references survive peer review into camera-ready top-venue proceedings (preprint). - [arXiv 2607.00738](https://arxiv.org/html/2607.00738v2)

### Inferences
- Three separate checks are needed: does the reference exist, is its metadata right, does it support the sentence. A link checker covers only the first.
- More agent steps should not be assumed to improve citation accuracy.

### Gaps
- No per-model tables, sample sizes per model, or metric definitions for the two 2026 preprints.
- No GPT-5-or-later bibliographic fabrication study found; Tow Center AI-search citation test not retrieved.

## 2. Literature search recall, screening, data extraction

### Takeaway
Screening sensitivity can be high and extraction useful, but results vary widely by task and study; deep research tools used alone to search miss about half or more of relevant studies in the two comparisons found.

### Cited Findings
- Search: ChatGPT-5 Deep Research found 47.5% and Agent Mode 40.9% of gold-standard articles vs 85.2% recall for a research-fellow team (one arthroplasty question set; sample size not retrieved; about 12-14 min per AI run). - [Arthroplasty Today](https://www.arthroplastytoday.org/article/S2352-3441(26)00084-1/fulltext)
- Search: two deep research tools on 50 ophthalmology review topics each had recall about 38% against human reviews. The search summary names "GPT-6 Astra" and "Claude Fable 5.1"; verify. - [Acta Ophthalmologica](https://onlinelibrary.wiley.com/doi/10.1111/aos.70277)
- Search: preprint argues human reference lists are an unreliable ground truth and that deep-research expansion raises recall well above keyword API search (250-paper benchmark). - [arXiv 2605.29234](https://arxiv.org/html/2605.29234)
- Screening: meta-analysis of 15 LLM screening models, pooled sensitivity 0.81 (95% CI 0.62-0.92), AUROC 0.92 (mostly older models). - [ResearchGate](https://www.researchgate.net/publication/391694422_Evaluating_large_language_models_for_titleabstract_screening_a_systematic_review_and_meta-analysis_development_of_new_tool)
- Agentic pipeline otto-SR (preprint, 2025): screening sensitivity 96.7%, specificity 97.9% vs dual human 81.7% / 98.1%; weighted extraction accuracy 93.1% vs dual human 79.7% and Elicit 74.8% (seven reviews). Extraction used o3-mini-high; scoring used an LLM judge plus blinded adjudication; panel sided with otto-SR in 69.3% of disagreements with original Cochrane authors. Figures differ between preprint versions. - [medRxiv 10.1101/2025.06.13.25329541](https://www.medrxiv.org/content/10.1101/2025.06.13.25329541v3.full)
- Error ranges across a 2025 review of generative AI in evidence synthesis: incorrect exclusions 1.0%-83.0% (the search summary did not tie this to a specific URL; candidate source). - [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1877056826002148)
- Extraction: a 2026 review of 27 studies concludes LLMs should assist within dual-extraction workflows with human verification, not extract autonomously. - [J Biomed Inform](https://www.sciencedirect.com/science/article/abs/pii/S1532046426001103)

### Inferences
- LLMs look most usable as a second screener or second extractor; search needs database queries and citation chasing alongside any deep-research tool.
- Benchmark results in medicine may not transfer to other fields' literature.

### Gaps
- No completed randomized trial of human-AI vs human double extraction found; a pilot is registered ([NCT07997041](https://clinicaltrials.gov/study/NCT07997041)) and a protocol exists ([protocol](https://www.researchgate.net/publication/397332963_Comparing_the_accuracy_of_AI-assisted_data_extraction_versus_human_double_extraction_in_evidence_synthesis_a_randomised_controlled_trial_protocol)).
- Snippet figures on review-specific variables (sensitivity 77-80%, 4/90 confabulations), non-English drop (75% to 36%) and risk-of-bias kappa 0.51 could not be tied to a specific source; do not cite them.
- No engineering-domain evaluation found.

## 3. Mitigations with evidence

### Takeaway
The best-supported safeguard found is checking citations against external records with a tool, not asking a model to judge from memory; evidence for multi-agent review is thin, and human checking remains the recommendation.

### Cited Findings
- Self-correction with a URL-checking tool (urlhealth) reduced non-resolving citation URLs 6-79x, to under 1% (preprint, 2026). Effect depends on tool-use competence; some models called the tool and ignored the result. Does not test claim support. - [arXiv 2604.03173](https://arxiv.org/pdf/2604.03173)
- CiteCheck (preprint) retrieves scholarly records and uses an LLM only to compare; removing that comparison lowers macro-F1 by 7.0 points (detection, not end-to-end reduction). - [arXiv 2605.27700](https://arxiv.org/html/2605.27700v1)
- Retrieval grounding alone is insufficient: web-search GPT-4o still had about 30% unsupported statements. - [Nature Communications](https://www.nature.com/articles/s41467-025-58551-6)
- Multiple checks plus deep-search re-verification reduce but do not eliminate false judgments in citation auditing (preprint). - [arXiv 2607.00738](https://arxiv.org/html/2607.00738v2)

### Inferences
- A practical pipeline: resolve every DOI/URL, match title/authors/year against Crossref or a database, then check each claim against the opened source text, then human spot-check of all load-bearing claims.

### Gaps
- No controlled comparison of multi-agent reviewer pipelines vs single-agent found; no measured effect size for human screening as a safeguard against citation errors.

## 4. Publisher and research-integrity rules

### Takeaway
AI cannot be an author and humans remain accountable; disclosure rules differ by publisher and venue; uploading manuscripts to public AI tools in peer review is restricted. None of the policy pages was opened.

### Cited Findings
- ICMJE: January 2026 revision reportedly adds a dedicated AI section (Section V) covering manuscript preparation, peer review and editorial decisions; authors disclose use in cover letter and manuscript and take full responsibility; reviewer confidentiality must be protected (secondary). - [Enago summary](https://lifesciences.enago.com/blogs/key-changes-and-implications-for-medical-communication-and-publishing)
- COPE: AI cannot be an author. A preprint quotes COPE as saying reviewers/editors must not use generative AI to produce review reports or decisions (second-hand, verify). - [arXiv 2608.14625](https://arxiv.org/pdf/2608.14625)
- Elsevier: separate AI declaration before the references; restrictions on AI images; basic grammar checks exempt; policy updated (reports say Sept 2025 and June 2026) (secondary). - [Enago guide](https://www.enago.com/responsible-ai-movement/resources/publisher-ai-policies-disclosure-rules-authors/)
- IEEE: disclose generative AI content in acknowledgments, naming the system and affected sections; grammar editing generally outside the rule but disclosure recommended; venue rules vary. - [IEEE Open](https://open.ieee.org/author-guidelines-for-artificial-intelligence-ai-generated-text/)
- Springer Nature: press release reported as 10 Sept 2026 says AI use is judged by use, impact and risk; delegating peer review or generating conclusions with AI is prohibited; reviewers must not upload manuscripts to public/unsecured tools and should disclose use. - [press release](https://group.springernature.com/de/group/media/press-releases/sn-policy-responsible-ai-use/53209516). Secondary sources conflict on whether AI copy editing now needs declaration.
- EU ERA Living Guidelines: fourth version, 16 October 2026 (third was May 2026); adds guidance on agentic AI and more on AI in peer review and proposal evaluation; principles include accountability, transparency, responsibility. - [Commission news](https://research-and-innovation.ec.europa.eu/news/all-research-and-innovation-news/era-living-guidelines-responsible-use-generative-ai-research-updated-2026-10-16_en); [PDF](https://research-and-innovation.ec.europa.eu/document/download/2b6cf7e5-36ac-41cb-aab5-0d32050143dc_en?filename=ec_rtd_ai-guidelines.pdf)

### Inferences
- Keeping a log of tools, versions, dates and what each was used for will satisfy most disclosure formats.
- For unpublished or confidential material, use only approved tools.

### Gaps
- ICMJE and COPE primary pages not opened or returned.
