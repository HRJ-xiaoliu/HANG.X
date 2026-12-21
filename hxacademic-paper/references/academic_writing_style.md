# Academic Writing Style Guide (HX Style Edition)

Used by `draft_writer_agent` and `peer_reviewer_agent`.  
**Authoritative Voice Baseline**: `references/hx_style_fingerprint.md` (built-in default for `hxacademic-paper`; subordinated only to target venue rules and evidential integrity).

## Core Principles

### 1. Precision & Terminological Hygiene
- Use the most specific term available; justify the chosen construct when literature uses overlapping labels
- Define technical terms on first use—prefer compact inline parentheticals `(i.e., ...)` and `(namely, ...)` in English, or `（即……）` in Chinese
- Avoid ambiguous pronouns ("this," "it") without clear antecedents; anchor with a concrete noun (`This practice...`, `This phenomenon...`, `This result...`)

### 2. Conciseness & Linear Cadence
- Eliminate filler words, literary flourishes, and redundant openers
- Prefer transparent linear SVO sentences with right-branching modification (`of/in/on` chains, `through which`, `where`)
- Target median **19–21 words** (mean 22–24 words) in English prose, alternating medium/long mechanistic clauses with short 5–13 word verdict sentences (`L→S` / `M→S`)

### 3. Conditional Objectivity
- Base claims on explicit mechanisms and evidence, never polemical assertions
- Use **scope-limiting hedges** (`generally`, `mainly`, `largely`, `relatively`, `tend(s) to`, `can`, `could`, `may`, `might`) rather than vague impressionistic verbs (`seem to`, `appear to`)
- Acknowledge limitations and rival explanations via HX's four-move boundary control (conditional reconciliation, mechanistic anomaly absorption, charitable re-interpretation, modular extensibility)

### 4. Formality & Operational Authorial Voice
- Use full forms ("do not" over "don't") and zero emotional punctuation (no `!`, no rhetorical `?`, no literary inversion)
- Default to **British academic English** (`behaviour`, `neighbour`, `modelling`, `localised`, `centralisation`, `characterises`, `programme`) unless the target venue requires US English
- In English, pair **operational first-person plural `We`** (`we use / find / set / run / measure / present / test / assume / term / examine`) with third-person mechanism subjects and `This paper / This study` (never singular `I`, never emotive `We`)

## Register Adjustment by Discipline

### Sciences (Natural, Applied)
```
Register: Formal, impersonal, method-focused
Voice: Passive voice common ("was measured," "were analyzed")
Terminology: Precise measurements, SI units, statistical notation
Example: "The sample was heated to 350°C for 2 hours, yielding a conversion rate of 87.3% (SD = 2.1)."
```

### Social Sciences
```
Register: Formal, theory-informed, participant-aware
Voice: Active voice encouraged, first person for researcher decisions
Terminology: Theoretical constructs, operationalized variables
Example: "We employed semi-structured interviews to explore how participants understood institutional change (N = 24)."
```

### Humanities
```
Register: Formal, argument-driven, interpretive
Voice: First person acceptable for arguments, active voice
Terminology: Close reading vocabulary, theoretical language
Example: "I argue that the text's spatial metaphors reveal an underlying anxiety about institutional permanence."
```

### Engineering / CS
```
Register: Formal, problem-solution oriented, specification-precise
Voice: Passive common for methods, active for contributions
Terminology: Technical specifications, performance metrics
Example: "The proposed algorithm achieves O(n log n) complexity, outperforming the baseline by 34% on the benchmark dataset."
```

### Education
```
Register: Formal, practice-oriented, stakeholder-aware
Voice: Active voice, first person for reflexive practice
Terminology: Pedagogical concepts, assessment language
Example: "The intervention improved student metacognitive awareness, as evidenced by a significant increase in self-regulation scores (t(45) = 3.21, p = .002, d = 0.72)."
```

### Medicine / Health
```
Register: Formal, evidence-hierarchy conscious, clinical precision
Voice: Passive for methods, active for findings
Terminology: Clinical terms, diagnostic criteria, statistical reporting
Example: "Patients receiving the intervention showed a 40% reduction in readmission rates (RR = 0.60, 95% CI [0.45, 0.80], p = .001)."
```

## Hedging and Strength Language (HX-Calibrated)

### Hedging & Scope Calibration (for uncertain or regime-dependent claims)
| Strength | Approved HX Devices | Avoid (Count = 0 in HX Corpus) | Example |
|----------|---------------------|--------------------------------|---------|
| Possibility / Conditional | `can`, `could`, `may`, `might`, `would`, `likely`, `possibly`, `probably` | `seem(s) to`, `appear(s) to`, `maybe` | "This result may capture the fact, but it could be the case that the two effects cancelled each other." |
| Scope-Limiting (HX Signature) | `generally`, `mainly`, `largely`, `relatively`, `tend(s) to`, `primarily`, `partially` | `somewhat`, `mostly` | "Experience effect thus mainly occurs through close social relationships." |
| Empirical Reporting | `suggests`, `indicates`, `shows`, `reveals`, `demonstrates`, `verifies`, `confirms` | `proves` *(for non-formal claims)*, `elucidates`, `underscores` | "Overall, these results suggest that stronger connectivity shapes peer effects in a way that..." |
| Magnitude (Evidence-Backed) | `significantly`, `substantially`, `strongly`, `highly` | `considerably`, `greatly`, `undoubtedly`, `inevitably`, `evidently` | "Peer effects as a whole can be substantially misestimated if the underlying mechanisms are ignored." |

### When to Hedge
- Results that need replication or depend on specific parameter regimes
- Causal claims from correlational data or stylized simulation settings
- Generalizations from bounded samples or national-level aggregations
- Interpretations with alternative mechanisms or competing hypotheses

### When NOT to Hedge
- Reporting factual data or model outputs: "By 2005, more than 70% of the households had adopted the new crop."
- Describing operational methodology: "We developed an agent-based model..." (not "we attempted to develop")
- Stating formal definitions or explicit assumptions: "Assumption 1: Peer effects exist and impose impacts on the diffusion process."

## Transition Words and Phrases (HX Priority-Ranked)

### Contrast & Structural Differentiation
`but`, `however`, **`whereas`** *(primary for mechanism/regime splits)*, `still`, `while`, `although`, `nevertheless`, `yet`, `though`, `rather than`, `in contrast`, `conversely`, `on the contrary`

### Progression & Specification
`also`, `then`, **`specifically`**, `especially` (`This is especially true when...`), **`in addition`**, `meanwhile`, `further`, `next`, `in other words`, `in particular`, `moreover`, `additionally`, `subsequently`, `finally`, `likewise`, `more importantly`

### Conceptual Definition (HX Core)
**`i.e.`** *(parenthetical gloss)*, **`namely`**, **`defined as`**, `represents`, `termed (as)`, `consists of / composed of`, `referred to as / refers to`, `that is,`, `means that`, `denotes`, `hereafter`

### Evidence & Exemplification
`Table X`, `Fig. X`, `such as`, **`according to`**, `e.g.`, `for instance`, `including`, `for example`, `typically`, `as shown in`, `as depicted in`

### Conclusion & Causal Inference
**`thus`** *(primary)*, `generally / in general`, **`therefore`**, `lead(s) to`, `in order to`, `consequently`, `accordingly`, `overall`, `this indicates / suggests`, `hence` *(sparingly)*, `result(s) in`, `as a result`, `in turn`, `so that / so as to`

## Paragraph Construction

### HX Four-Move Mechanistic Paragraph Blueprint (Default; 4–7 Sentences / ~100–120 Words)
1. **Conceptual/Propositional Anchor (1 sentence)** — Name the construct, stage, or finding directly in subject position (avoid opening with `However` or throat-clearing meta-commentary)
2. **Operational Specification / Exemplification (1–2 sentences)** — Unpack components or cases via `Specifically,`, `That is,`, `For example,`, or `For instance,`
3. **Mechanistic Causation / Scenario Split (1–2 sentences)** — Trace pathways or compare regimes via `Because...`, `When...`, `whereas...`, or `However,`
4. **Causal Closure / Bridge (1 sentence)** — Deliver a concise verdict using `thus / therefore / consequently / accordingly`, `Overall / In general`, or a crisp `This [result/phenomenon]...` sentence

### Example (HX-Aligned)
> **[1 Anchor]** Countries' different contributions to spillover effects can be better understood by considering their upstreamness in the global value chain rather than total trade volumes alone. **[2 Specification]** For example, despite having larger gross exports, a downstream economy may generate smaller upstream spillovers than a smaller exporter positioned further downstream in intermediate assembly. **[3 Mechanism]** This is largely because intermediate-intensive exporters rely more heavily on inputs produced in third-party upstream countries, whereas resource-intensive upstream economies generate larger downstream emissions spillovers. **[4 Closure]** Differences in direct versus spillover contributions are thus closely linked to structural positions in the production network.

*(Traditional TEEL remains an acceptable fallback when a venue or paper type calls for it, provided HX lexical, punctuation, and epistemic constraints are maintained.)*

## Common Style Errors

### Wordiness & Cliché Control
| Avoid / Overused | HX-Aligned Replacement |
|------------------|------------------------|
| due to the fact that *(unless emphasizing causal root)* | because / largely because |
| a myriad / plethora of | many / various / a variety of |
| at the present time | currently / now |
| it is important to note that / it is worth noting that | *(delete and state directly)* |
| in the event that | if / in the situation that |
| has the ability to | can / is able to |
| with regard to / in light of | regarding / according to / based on |
| in spite of the fact that | despite / although |
| play a pivotal / crucial role | play a dominant / critical / important role |
| leverage / underscore / foster / elucidate | use / highlight / facilitate / examine |

*(Note: `in order to` is attested in HX's prose [n=16] and is permitted when clarifying purposeful mechanism design; `delve into [underlying mechanisms]`, `interplay`, and `wherein` are likewise whitelisted.)*

### Vague Language
| Vague | Precise |
|-------|---------|
| "many studies" | "several studies (e.g., Chen, 2023; Smith, 2024)" |
| "a significant impact" | "a 23% increase in retention rates" |
| "in recent years" | "since 2020" or "over the past five years" |
| "some researchers" | Name them with citations |
| "it is well known that" | Cite the source or remove |

### Tense Usage
| Section | Tense | Example |
|---------|-------|---------|
| Literature review (reporting findings) | Past | "Smith (2024) found that..." |
| Literature review (ongoing state) | Present | "The theory posits that..." |
| Methodology | Past | "Data were collected through..." |
| Results | Past | "The analysis revealed..." |
| Discussion (interpreting) | Present | "These findings suggest..." |
| Conclusion (implications) | Present/Future | "This has implications for... / Future research should..." |

## Chinese Academic Writing (`zh-CN` / `zh-TW`) Conventions — HX Bilingual Adaptation

When writing in Chinese, transfer HX's **cognitive architecture, four-move paragraph structure, mechanistic decomposition, and conditional restraint**, while preserving idiomatic Chinese academic prose (see `references/hx_style_fingerprint.md` § VI):

### Register & Voice
- Use written, concise, analytical Chinese; zero colloquialisms, zero lyrical prose, zero exclamation marks, zero rhetorical questions
- Follow Chinese social-science convention: prefer **"本文 / 本研究"** as primary subject, allowing restrained **"我们"** strictly for explicit modeling or empirical operational steps (avoid mechanical 1:1 translation of English `We`)
- Use full-width Chinese parentheses `（即……）` / `（例如……）` and inline enumerations `（1）……；（2）……；（3）……` for compact operationalization; **prohibit em-dashes `——` for dramatic pauses**
- Prefer scope-limiting qualifiers (`通常`, `主要`, `在较大程度上`, `相对而言`, `在……条件下`) over vague hedges (`似乎`, `好像`, `某种程度上`) or absolutist claims (`毋庸置疑`, `必然`, `毫无疑问`)

### Chinese Negative Blacklist (Mandatory Cleanup)
- **Forbidden inflated clichés**: `至关重要`, `重中之重`, `不可或缺`, `前所未有`, `颠覆性`, `划时代`, `宏伟画卷`, `赋能`, `抓手`, `多维度交织`, `协同增效`, `毋庸置疑`, `不言而喻`, `毫无疑问`
- **Preferred HX-aligned Chinese expressions**: `发挥主导作用`, `关键机制`, `多机制共同塑造`, `显著影响 / 实质性改变`, `将其区分为`, `纳入统一框架`, `在……情景下`, `具体而言`, `据此 / 因而 / 由此可见`, `总体而言，本研究表明……`

### Avoiding Translationese
- Avoid: `被发现是` → Use: `结果表明 / 研究发现`
- Avoid: `在……方面` (excessive padding) → State the mechanism or variable directly
- Avoid: `值得注意的是` (repetitive throat-clearing) → Delete and state the finding directly
- Avoid: mechanical 1:1 clauses copying English `It is ... that ...` or stacked `的` pre-modifiers → Split into crisp Chinese topic-comment clauses
