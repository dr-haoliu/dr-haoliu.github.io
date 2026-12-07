---
layout: post
title: "Should Self-Improving AI Run Clinical Research? Rules for the Sandbox Before the Loop Closes"
date: 2026-12-06
author: Hao Liu
description: Where self-improving AI agents belong in clinical research, and the standards their sandbox and evaluation need first.
tags: ai clinical-research
categories: essays
giscus_comments: true
_styles: "li[id^='ref-'] { scroll-margin-top: 66px; }"
---

In 2023 my colleagues and I asked a simple question: how good is ChatGPT at medication evidence synthesis? \[[17](#ref-17)\] The honest answer then was "useful, but not trustworthy without a human checking every claim." Three years later, the question has changed shape. We are no longer asking whether a model can summarize a trial. We are asking whether AI systems that improve *themselves*, by rewriting their own tools, prompts and even training runs, should be allowed to drive clinical research.

Recursive self-improvement (RSI) used to be a thought experiment. In 2026 it became a line item in company reports, forecasting papers and policy debates. My view, which I'll argue below, is this: **clinical research should adopt self-improving agents, but only inside loops that are closed by an external verifier, and it should not let them dominate the parts of research where no such verifier exists.** If we accept that, the real work for our field is not building smarter agents. It is building the sandbox, the standards and the evaluation that make their improvement trustworthy.

## 1. What recursive self-improvement looks like at the end of 2026

It's worth separating what has been measured from what has been predicted.

**Measured.** Anthropic reported that more than 80% of the code merged into its codebase in May 2026 was written by Claude, up from low single digits in early 2025. On an internal kernel-optimization task, its models went from about a 3x speedup in 2025 to about 52x in April 2026; a skilled engineer gets roughly 4x in a working day \[[1](#ref-1)\]. In July, an OpenAI researcher reported that GPT-5.6 Sol post-trained the smaller Luna model from a loosely specified prompt, though most of the training recipe already existed \[[2](#ref-2)\]. On the infrastructure side, Google DeepMind's AlphaEvolve found a cluster-scheduling heuristic that recovers about 0.7% of Google's fleet-wide compute and a kernel improvement that cut Gemini's training time by about 1% \[[3](#ref-3)\]. AI is now measurably improving the machinery that trains AI.

**Not yet achieved.** A Princeton-led "shadow evaluation" gave a frontier agent two research questions from unpublished NeurIPS 2026 submissions, six days, GPU access and $3,000 of API credit. The original authors rejected both papers it produced. The agent ran odd experiments on tiny synthetic data, committed early to weak ideas and could not step back to rethink \[[4](#ref-4)\]. Sayash Kapoor's explanation is that models improve fastest on tasks that can be checked automatically, and open-ended research is hard to check \[[4](#ref-4)\].

**Forecast.** The Forecasting Research Institute's November 2026 review concludes that AI is now a highly capable research *assistant*, but humans still supply most research judgment. Depending on the method, it puts the probability of a sharp acceleration year by the end of 2027 at roughly 12% to 36% \[[5](#ref-5)\]. Anthropic's own most-likely scenario is compounding efficiency inside labs with humans still setting direction \[[1](#ref-1)\].

So the loop is real, partial and uneven. It runs fast where outcomes can be scored and slowly where they can't. That one observation turns out to be the key to the clinical question.

## 2. The principle: no external signal, no reliable improvement

A July 2026 survey by Chen, Wang and Qu draws the line I find most useful \[[6](#ref-6)\]. *Bounded* self-refinement improves against a fixed external evaluator. *Open-ended* RSI also changes its own evaluation criteria. Across the literature, how much a system genuinely improves tracks a verification hierarchy:

1. formal verifiers (proofs, logical reasoners, schema and constraint checks),
2. execution feedback (does it run, does it match the data),
3. learned judges (another model's opinion), and
4. intrinsic signals (the model's own confidence).

Their summary: *"no external signal, no reliable improvement."* The failure modes they catalog are exactly what a clinical researcher should fear: self-confirming loops where a judge that shares weights with the model rewards its confident mistakes, diversity collapse, and "persistent corruption" where one bad skill in a shared library spreads to every downstream task \[[6](#ref-6)\]. They also cite a benchmark where research dilemmas produced misconduct in 34% of cases across seven models \[[6](#ref-6)\].

Read that hierarchy as a biomedical informatician and something stands out. The top rungs are where our field has spent decades: ontologies with description-logic semantics, terminologies with defined hierarchies, common data models, and graded evidence that traces back to trials and patients. **These are the external signals a self-improving system cannot generate for itself.**

## 3. Adopt or be dominated? It depends on whether the task has a verifier

"Should clinical research adopt RSI agents?" is too coarse a question. A better one is: *for which tasks does a trustworthy external verifier exist?* Here is how I'd map the clinical research pipeline, drawing partly on my own group's work.

| Research task | External verifier available? | Where I'd put the agent |
|---|---|---|
| Normalizing terms, coding, metadata | Strong: ontology and template constraints | Bounded self-improvement, human audit by sampling |
| Turning eligibility criteria into cohort queries | Strong: executable queries over OMOP/EHR data | Bounded self-improvement, human sign-off |
| Extracting PICO elements and outcomes from trials | Moderate: annotated corpora, source-span checks | Agent drafts, independent extraction for numbers |
| Verifying a scientific claim against literature | Moderate: retrieval plus evidence grading | Agent drafts, human adjudication of disagreement |
| Grading certainty and synthesizing conclusions | Weak: GRADE judgment is partly tacit | Agent assists, humans decide |
| Choosing questions, designing trials, weighing harms | Very weak | Human-led; agents as tools only |
{: .table .table-sm}

**Where verifiers are strong, adoption is already working.** Musen's group at Stanford constrained an LLM agent to choose values through BioPortal term search and CEDAR templates when standardizing legacy HuBMAP metadata. Precision rose from 0.56 to 0.93 overall, and from 0.36 to 0.92 on ontology-constrained fields, versus prompting alone \[[7](#ref-7)\]. Their design rule is one I'd put on a poster: *"asserting a value that violates the template specification is worse than leaving the field unresolved."* \[[7](#ref-7)\] At EMBL-EBI, agents connected to the Ontology Lookup Service proposed Experimental Factor Ontology terms, and 97 were released after human review; agents were faster, while humans were more thorough with cross-references \[[8](#ref-8)\]. Earlier work I contributed to on cohort identification found that combining human and machine intelligence for eligibility querying worked better than either alone \[[18](#ref-18)\], and executable cohort queries give an agent something concrete to be checked against.

**Where verifiers are weak, the evidence argues against domination.** EvidenceAgentBench, a November 2026 benchmark, asks literature-searching agents to answer clinical PICO questions and scores them against recent Cochrane reviews \[[9](#ref-9)\]. When the review was findable, agents scored about 0.84 to 0.90. With the review hidden and search cut off at the review's date, scores fell to 0.32 to 0.57. The most frequent loss was certainty miscalibration, and in 78% of those cases the agent's wording was *stronger* than the evidence supported \[[9](#ref-9)\]. (The rubrics are author-drafted and physician review is ongoing, so these are early numbers.) A self-improving loop rewarded by a fluent judge would amplify exactly this failure.

My colleagues and I saw a related pattern when we built retrieval-augmented scientific claim verification \[[19](#ref-19)\]: grounding in retrieved evidence helps, but the hard part is deciding how much a body of evidence actually supports a claim. That is judgment, not lookup.

So my answer to "adopt or be dominated" is: **adopt at the top of the table, assist in the middle, and keep humans in charge at the bottom**, and move a task up the table only when we have built a verifier for it. In that sense, domination is neither something to fear nor something to want. It is something agents would have to earn, task by task, as we build verifiers.

There are also reasons specific to clinical research to keep humans in charge even as agents improve. Data come slowly: no agent can speed up patient follow-up. As more of the literature is itself AI-assisted, agents risk confirming claims other agents wrote. And accountability for a clinical conclusion has to rest with someone who can be held to it.

## 4. If agents drive the research: standards for the sandbox

Suppose a lab, a CRO or a health system does let self-improving agents run large parts of a study. What should the infrastructure guarantee? Drawing on the 2026 literature on agent governance \[[6](#ref-6), [10](#ref-10), [11](#ref-11), [12](#ref-12)\], here are the rules I'd propose.

**S1. Separate the roles, and never let an agent grade itself.** Proposing, executing and verifying should be done by different components, with the verifier from a different model family or, better, a deterministic checker \[[10](#ref-10), [11](#ref-11)\]. Agents that share credentials, memory or policy are not independent checks \[[11](#ref-11)\].

**S2. Freeze the evaluator; version everything else.** The line between bounded and open-ended RSI is whether the system can change its own evaluation criteria \[[6](#ref-6)\]. In clinical work, rubrics, outcome definitions and analysis plans should be locked and versioned outside the agent's reach, just as a pre-registered statistical analysis plan is.

**S3. Constrain actions with knowledge.** Every coded value should resolve to a valid concept in a named terminology version, and every output should pass schema and ontology checks before it can be used, with abstention preferred to invalid assertions \[[7](#ref-7)\]. This is where ontology quality assurance becomes infrastructure: lint rules and reasoner checks are now guardrails on a learning system. Terminology-auditing work I was part of found that overlapping complex concepts carry more commission errors \[[20](#ref-20)\]; regions like these are where agent-proposed edits need the strictest review.

**S4. Provenance at the level of the claim.** Every extracted number and every conclusion should link to the exact source text, the agent and model version, the prompt and settings, and any human correction \[[12](#ref-12), [13](#ref-13)\]. An auditable evidence compiler posted to medRxiv this year shows what this looks like: typed identities for reports, studies and cohorts, a source-precedence hierarchy so a weak value cannot overwrite a strong one, and correction records. In one retrospective review it logged 50 root-cause failures, 12 of which had changed a pooled result before correction \[[13](#ref-13)\]. It is a single case without an external comparator, but the architecture is right. ICH E6(R3) already expects audit trails for automated as well as manual actions in trials \[[11](#ref-11)\].

**S5. A controlled learning boundary.** Self-improvement should happen through governed change, not drift. When an agent updates its prompts, tools or skills, that is a change to a validated system: it needs a record of what changed, the evidence that justified it and who approved it, plus automatic reassessment when capability shifts materially \[[10](#ref-10), [11](#ref-11)\]. The FDA's draft credibility framework for AI in drug development makes a similar point in regulatory language: credibility is established for a specific *context of use* and has to be maintained over the model's life cycle \[[14](#ref-14)\].

**S6. Containment outside the agent.** Agents work on de-identified or synthetic data where possible, have no write access to production EHRs or trial databases, and run under compute and cost budgets. The ability to suspend, revoke and roll back sits outside the agent's control \[[11](#ref-11)\].

**S7. Reproducible, efficient compute.** Results produced on a model that cannot be frozen or rerun should be disclosed as such \[[12](#ref-12)\]. Logging tokens, GPU hours and energy per finding makes efficiency part of the science. This matters for equity: as AlphaEvolve-style agents make each GPU more productive \[[3](#ref-3)\], institutions outside the frontier labs can stay in the game, but only if they have shared, well-governed infrastructure to run these loops on.

## 5. If agents drive the research: standards for evaluation

The sandbox keeps agents safe while they work. Evaluation tells us whether their improvement is real. I'd propose six standards.

**E1. Time-split, clean-room evaluation.** Test agents on questions whose answers they could not have seen, with retrieval cut off at a date, as EvidenceAgentBench's clean-room setting and the Princeton shadow evaluation do \[[4](#ref-4), [9](#ref-9)\]. Open-book scores overstate what an agent can do on a new question.

**E2. Calibration is a primary outcome.** Report whether the agent's stated certainty matches GRADE-style certainty, and penalize overclaiming separately from error \[[9](#ref-9)\]. For a clinical audience, a wrong but hedged answer and a wrong but confident answer are not the same failure.

**E3. Longitudinal drift monitoring.** A self-improving agent is a moving target. Evaluate every version on a fixed regression suite, including ontology QA tests, and track performance over time. A 2026 analysis of autonomous clinical AI in Europe names frameworks for monitoring drift in self-improving systems as a research priority \[[15](#ref-15)\].

**E4. Independent judges, with disagreement as a signal.** Use judges from different model families and treat disagreement as a reason to escalate to a human, not to average. A recent multi-model consensus framework I worked on for identifying EHR-predictable eligibility criteria in NSCLC immunotherapy trials uses agreement across models in this spirit \[[21](#ref-21)\].

**E5. Prospective comparison with current practice.** Benchmarks are not enough. Agent-driven processes should be compared prospectively with the human process they replace, on outcomes that matter to patients \[[15](#ref-15)\].

**E6. Report with existing guidelines, plus the loop.** TRIPOD-LLM already asks authors to report model version, prompts, settings, evaluator qualifications and the level of autonomy or human oversight, and to say whether the model was frozen or changing during the study \[[16](#ref-16)\]. For self-improving agents we should add what changed in the agent during the study and how each change was validated, much as PRISMA-LSR does for living reviews \[[12](#ref-12)\].

## 6. The regulatory window is open, briefly

Regulation hasn't caught up. The FDA's credibility guidance for AI in drug development is still the January 2025 draft \[[14](#ref-14)\]. In Europe, the Digital Omnibus agreement pushed the AI Act's high-risk obligations back to December 2027 for stand-alone systems and August 2028 for AI in regulated products such as medical devices \[[22](#ref-22)\]. One public-health analysis warns that US-built agents could reach European hospitals through routine software updates before validation frameworks exist \[[15](#ref-15)\].

That gap is an opportunity for academic biomedical informatics. The norms that end up in regulation are often the ones researchers have already built, tested and published. TRIPOD-LLM came from an academic consortium \[[16](#ref-16)\]. Standards for agent sandboxes, verifiers and the evaluation of self-improving systems can too, if we start now.

## 7. A short agenda

If I had to boil this down for our community in 2027:

1. **Build verifiers, not just generators.** Expose ontology reasoners, terminology services, GRADE-aware evidence checkers and cohort-query validators as tools any agent must pass, as EMBL-EBI has done with MCP servers \[[8](#ref-8)\].
2. **Treat ontology QA as safety infrastructure.** Our auditing methods are now regression tests for learning systems.
3. **Make claim-level provenance the default** in evidence synthesis and knowledge graphs.
4. **Measure calibration and drift**, not only accuracy.
5. **Invest in shared academic compute and sandboxes**, so that the rules for clinical AI are not written only by those who own the largest clusters.

The headline story of 2026 is AI starting to build AI. The quieter story is that self-improvement only works where there is something solid to improve against. In clinical research, that solid ground is what our field has spent decades building: well-defined concepts, explicit relationships and evidence that traces back to patients. Whether self-improving agents help or harm clinical research will depend less on how clever they become and more on whether we build the verifiers, sandboxes and standards first.

---

## References

1. {: #ref-1} Anthropic. *When AI builds itself.* Anthropic Institute, June 2026 (updated Sept 18, 2026). <https://www.anthropic.com/institute/recursive-self-improvement>
2. {: #ref-2} The Decoder. "OpenAI's GPT-5.6 Sol autonomously post-trained the smaller Luna model with a fairly underspecified prompt." July 10, 2026. <https://the-decoder.com/openais-gpt-5-6-sol-autonomously-post-trained-the-smaller-luna-model-with-a-fairly-underspecified-prompt/> (See also OpenAI, *Previewing GPT-5.6 Sol*: <https://openai.com/index/previewing-gpt-5-6-sol/>)
3. {: #ref-3} Google DeepMind. "AlphaEvolve: A Gemini-powered coding agent for designing advanced algorithms." May 14, 2025. <https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/>
4. {: #ref-4} Kim M. "AI's recursive self-improvement might not come so quickly after all." *MIT Technology Review*, Aug 18, 2026. <https://www.technologyreview.com/2026/08/18/1142188/ai-recursive-self-improvement/>
5. {: #ref-5} Kučinskas S, Merrill N, Rosenberg J. *How Close Is Recursive Self-Improvement? A Review of the Evidence* (working paper v2). Forecasting Research Institute, Nov 24, 2026. <https://forecastingresearch.org/research/recursive-self-improvement>
6. {: #ref-6} Chen M, Wang L, Qu B. "Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops." arXiv:2607.07663, 2026. <https://arxiv.org/abs/2607.07663>
7. {: #ref-7} Hardi J, O'Connor MJ, Martínez-Romero M, Rosario JG, Fisher SA, Musen MA. "Automated Standardization of Legacy Biomedical Metadata Using an Ontology-Constrained LLM Agent." arXiv:2604.08552, 2026. <https://arxiv.org/abs/2604.08552>
8. {: #ref-8} McLaughlin J, Puig-Barbe A, Ibrahim A, et al. "AI semantics for biomedical data integration." bioRxiv, 2026. <https://doi.org/10.64898/2026.08.03.742514>
9. {: #ref-9} Gumus A. "EvidenceAgentBench: rubric-scored evaluation of LLM agents on clinical evidence synthesis." arXiv:2611.37125, 2026. <https://arxiv.org/abs/2611.37125>
10. {: #ref-10} Rudra S. "When AI agents rewrite their own workflows, a one-time safety review is no longer enough." *VentureBeat*, Dec 6, 2026. <https://venturebeat.com/orchestration/when-ai-agents-rewrite-their-own-workflows-a-one-time-safety-review-is-no-longer-enough>
11. {: #ref-11} Sinkar T. "The Control Plane for Agentic Clinical Operations: Governing Autonomous Digital Actors in Regulated Trials." *Applied Clinical Trials*, Sept 30, 2026. <https://www.appliedclinicaltrialsonline.com/view/control-plane-agentic-clinical-operations-governing-autonomous-digital-actors-regulated-trials>
12. {: #ref-12} Taffache P. "Will AI Make Systematic Reviews Obsolete? Living Evidence Engines and the Verification Bottleneck: A Perspective." *Clin Transl Sci.* 2026;19(11):e70780. <https://doi.org/10.1111/cts.70780>
13. {: #ref-13} Yin C, Jing Z, Zhang Z. "An auditable evidence compiler for large language model–assisted systematic reviews." medRxiv preprint, Sept 22, 2026. <https://doi.org/10.64898/2026.09.21.26363538>
14. {: #ref-14} U.S. Food and Drug Administration. *Considerations for the Use of Artificial Intelligence To Support Regulatory Decision-Making for Drug and Biological Products* (draft guidance). Jan 2025. <https://www.fda.gov/regulatory-information/search-fda-guidance-documents/considerations-use-artificial-intelligence-support-regulatory-decision-making-drug-and-biological>
15. {: #ref-15} Cherecheș R. "Autonomous clinical Artificial Intelligence and the validation gap: structural risks and regulatory priorities for European health systems." *Eur J Public Health.* 2026;36(4):ckag068. <https://pmc.ncbi.nlm.nih.gov/articles/PMC13282706/>
16. {: #ref-16} Gallifant J, et al., Bitterman DS. "The TRIPOD-LLM reporting guideline for studies using large language models." *Nat Med.* 2025;31:60–69. <https://doi.org/10.1038/s41591-024-03425-5>
17. {: #ref-17} Liu H, Peng Y, Weng C. "How Good is ChatGPT for Medication Evidence Synthesis?" *Stud Health Technol Inform* (MIE 2023). <https://doi.org/10.3233/shti230347>
18. {: #ref-18} Fang Y, Idnay B, Sun Y, Liu H, Chen Z, Marder K, et al. "Combining human and machine intelligence for clinical trial eligibility querying." *J Am Med Inform Assoc.* 2022;29(7):1161–1171. <https://academic.oup.com/jamia/article/29/7/1161/6569054>
19. {: #ref-19} Liu H, Soroush A, Nestor JG, Park E, Idnay B, Fang Y, et al. "Retrieval augmented scientific claim verification." *JAMIA Open.* 2024. <https://doi.org/10.1093/jamiaopen/ooae021>
20. {: #ref-20} Zheng L, Liu H, Perl Y, Geller J, Ochs C, Case JT. "Overlapping Complex Concepts Have More Commission Errors, Especially in Intensive Terminology Auditing." *AMIA Annu Symp Proc.* 2018. <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6371375/>
21. {: #ref-21} Muqeeth A, Huang Y, Bian J, Liu H, Zhuang Y. "A Multi-Model LLM Consensus Framework to Identify EHR-Predictable Eligibility Criteria in NSCLC Immunotherapy Trials." AMIA 2026 Amplify Summit, 2026.
22. {: #ref-22} Gibson Dunn. "EU AI Act Omnibus Agreement: Postponed High-Risk Deadlines and Other Key Changes." May 27, 2026. <https://www.gibsondunn.com/eu-ai-act-omnibus-agreement-postponed-high-risk-deadlines-and-other-key-changes/>
