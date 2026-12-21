# Author Academic Fingerprint Profile: HX

> **Corpus Scope & Methodological Note**  
> This profile is reverse-engineered strictly from **all six English-language papers in the workspace where HX is first and corresponding author** (136 pages / 55,915 total PDF words; after stripping references, tables, figures, equations, and headers, the clean body-prose corpus comprises **42,394 words / 1,810 sentences / 243 standard prose paragraphs**). Cross-checking across four peer-reviewed journal articles (2016–2018) and two SSRN working papers (2015), spanning distinct co-author teams and venues, separates journal house-style adjustments (e.g., US vs. UK spelling) from **HX's authorial invariants**.
>
> - **P1** (*Data in Brief*, 2016): *Diffusion on social networks: Survey data from rural villages in central China* (HX\*, Puqing Wang, Yueji Zhu; 1,523 body words / 56 sentences)
> - **P2** (*Journal of Innovation and Entrepreneurship*, 2018): *Multiple peer effects in the diffusion of innovations on social networks: a simulation study* (HX\*, Puqing Wang, Georgiy Bobashev; 6,910 body words / 300 sentences)
> - **P3** (*Journal of Behavioral and Experimental Economics*, 2016): *Peer effects in the diffusion of innovations: Theory and simulation* (HX\*, Diane Payne, Stephen Kinsella; 10,105 body words / 447 sentences)
> - **P4** (*Ecology and Society*, 2018): *Trade in the telecoupling framework: evidence from the metals industry* (HX, James D. A. Millington, Wei Xu; 5,320 body words / 184 sentences)
> - **P5** (*SSRN Working Paper 2621606*, 2015): *Self-enforcing Agreement in Cooperative Teams: An Agent-Based Modeling Approach* (HX\*, Stephen Kinsella, Diane Payne; 5,800 body words / 235 sentences)
> - **P6** (*SSRN Working Paper 2621621*, 2015): *Characteristics of Chinese Rural Network: Evidence from Villages in Central China* (HX\*, Diane Payne; 12,736 body words / 588 sentences)

---

## I. Cognitive & Argumentative Topology

### 1. Opening Tension & Entry Architecture: The Four-Beat "Black-Box Dissection" Path
HX almost never opens with sweeping policy slogans, anecdotal hooks, or rhetorical drama. Across his introductions, he executes a highly stable four-beat sequence: **Universal Premise Anchoring → Conditional Narrowing → Diagnosis of Composite/Single-Dimensional/Qualitative Blind Spots → Mechanistic Decomposition & Formal Modeling**.

1. **Beat 1 — Crisp Universal Premise + Immediate Conditional Narrowing**: Opens with 1–2 medium-length declarative statements of a baseline regularity, then immediately zooms into the decision context using signature narrowers (`This is especially true when...`, `In particular,`, `Given certain conditions,`).
   - *P2*: `"Social interactions can significantly shape individuals' economic behaviours. This is especially true when an individual behaves upon situations with uncertainties. In particular, an individual's decision on whether to adopt an innovation..."`
   - *P3*: `"An individual's behaviour could be significantly influenced by other individuals in the same group. This is especially true when uncertainties are involved in the behaviour..."`
   - *P5*: `"Resource allocation in cooperative organizations can achieve long run efficiency... Given certain conditions, the work incentives of team production can be higher than private production... However, although some successful cases can be found..., the policy of agricultural collectivization ended up as a failure in most countries."`
2. **Beat 2 — Compressed Literature Coverage**: Establishes breadth via compact categorical lists paired with parenthetical citation clusters (e.g., P2: `"Existing studies have examined peer effects on the diffusion of innovations in varied settings, including products and services (...), technologies (...), financial services (...), and social programmes (...)."`).
3. **Beat 3 — The "Black-Box / Omission" Tension Pivot**: Research tension is consistently constructed around **analytical aggregation, neglected negative/indirect channels, or missing formalization/quantification** that cause estimation bias (`misestimation`) or unresolved theoretical debates:
   - *P2/P3*: `"Peer effects were previously studied either as a composite of different mechanisms or in a specific form... Typically only one mechanism was considered."` / `"We are not aware of any attempt to examine the underlying causal mechanisms and to structure them into a unified framework."`
   - *P4*: `"none of the mainstream trade theories ... considers the environmental consequences of trade."` + `"cannot be captured by considering bilateral trade between two countries alone"`
   - *P5*: `"The two competing arguments have never been formally tested and thus the debate has never been concluded."`
   - *P6*: `"Several characteristics are widely viewed as the unique features of Chinese rural societies. However, the quantitative measure of these characteristics are not found."`
4. **Beat 4 — Engineering-Style Roadmap**: Directly announces the analytical remedy—typically anchoring a formal simulation or quantitative decomposition in real-world empirical data—often enumerated explicitly (e.g., P3: `"This paper presents a theoretical framework in three steps. First, ... Second, ... Third, ..."`).

### 2. Pre-Empirical Theoretical Dialogue & Conceptual Operationalization
Before entering empirical analysis, data tables, or simulation code, HX systematically executes a **three-part conceptual pre-processing protocol**:
- **Terminological Hygiene & Operational Definition**: He refuses to proceed with unexamined labels. In P3 (Introduction, para. 1–2), he inventories ten competing social-science terms (`'peer influence'`, `'social learning'`, `'herd behaviour'`, etc.), justifies selecting `peer effects` on grounds of `semantic precision` and `prevalence`, critiques prior literature (`"rarely defined explicitly"`), and supplies a working operational definition. In P6, he translates Fei Xiaotong's qualitative sociological constructs (`acquaintance society`, `differential mode of association`) into measurable graph-theoretic properties (clustering coefficient, average path length, weighted tie hierarchy) before presenting village data.
- **Dedicated Conceptual Mapping / Taxonomic Bridge**: He routinely inserts a standalone conceptual bridge between literature and methods:
  - *P3*: Real-world cases (Sec. 2.1) + mechanism-grouped literature scan (Sec. 2.2) → abstract 3-mechanism theoretical framework (Sec. 3) → ABM formalization (Sec. 4).
  - *P4*: Dedicated section *Trade Viewed Through the Telecoupling Framework* mapping `sending`, `receiving`, and `spillover systems` alongside `upstream` vs. `downstream spillover effects` before *Data and Methods*.
- **Explicit Pre-Modeling Commitments (Formal Assumptions / Hypotheses)**: Prior to model execution, he locks down analytical boundaries in numbered blocks—e.g., `Assumption 1` and `Assumption 2` with explicit defense paragraphs in P2, and formal side-by-side `Hypothesis 1 (Lin, 1993)` vs. `Hypothesis 2 (Dong and Dow, 1993)` (with sub-claims `i` and `ii`) in P5.

### 3. Core Argumentative Architecture: "Macro-Taxonomy + Layered Decomposition" Assisted by "Conditional Contrast"
HX does **not** organize core arguments around polemical binary opposition. His cognitive spine is **deductive-structural decomposition** typical of complex-systems modeling:
- **Macro Top-Down Taxonomic Anchoring (总分式框架锚定)**: Establishes an exhaustive partition upfront (3 mechanisms, 3 diffusion stages, 5 telecoupling elements, 4 rural tie types, 2 competing hypotheses) and marches through every slot in identical order (`First... Second... Third...`).
- **Meso-Level Layered Decomposition (递进式层级剥笋)**: Splits compound phenomena into orthogonal layers (`multiplex network layers`), temporal phases (`early / intermediate / late`), or value-chain tiers (`upstream / downstream`), peeling surface empirical patterns back to structural/institutional root causes (e.g., P4 tracing China–Japan dual economic/environmental deficits → upstream GVC specialization → low value-added, energy-intensive intermediates → asymmetric national environmental regulations → global carbon leakage).
- **Local Conditional Contrast (情景化二元对照)**: Binary pairings appear strictly as **controlled scenario comparisons**—positive vs. negative externality (P2/P3), separate vs. integrated peer-effect regression (P3 Sec. 5.2), exit-right vs. exit-cost regimes (P5), kinship-led vs. geography-led villages (P6)—whose goal is to map parameter regimes rather than rhetorically defeat an opponent.

### 4. Rhetorical Strategies for Counterexamples, Competing Explanations & Limitations
When handling anomalies, rival theories, or model boundaries, HX deploys four disciplined boundary-control moves:
1. **Conditional Reconciliation of Rival Hypotheses**: Absorbs seemingly contradictory theories into a single unified parameter space, showing each holds under distinct conditions.
   - *P5*: `"We find the two arguments essentially claim different consequences under different conditions of members' characteristics and team size."`
2. **Mechanistic Anomaly Absorption**: Explicitly calls out empirical exceptions to his own primary pattern and resolves them via a secondary structural variable without smoothing them away.
   - *P4*: `"We also notice that Belgium has a slightly higher upstreamness (3.21) than the USA, but still generates more upstream spillovers than the USA (Figs. 5, 6). This result is shaped by the fact that Belgium has an extremely high proportion of upstream spillovers to gross export (24%...) compared to the USA (0.08%...)."`
   - *P2*: `"This pattern is not found in the scenario of negative externality effect, although both influences are still significant. This is perhaps due to the fact that the opposite effects can offset each other in the diffusion process..."`
3. **Charitable Re-interpretation via Hidden Cancellation**: When critiquing prominent prior studies (e.g., Banerjee et al., 2013), he first grants that the reported null result may reflect reality, then proposes a conditional mechanistic re-interpretation.
   - *P3*: `"This result may capture the fact, but it could be that case that the endorsement effect is underestimated as the positive effects and negative effects it contains cancelled each other. There reminds [remains] a possibility that, as shown by our simulation, both the positive effects and negative effects are significant if they can be examined separately."`
4. **Explicit Scope Demarcation & Modular Extensibility**: States upfront what the model deliberately excludes to stay tractable, and closes limitations by pointing to modular extensions rather than apologetic disclaimers.
   - *P2*: `"It permits us to circumvent the quagmire of whether peers affect each other and be focusing on the discussion on how this influence occurs."`
   - *P3*: `"In the model presented in this paper, we assume a contagion fashion interaction, which is non-strategic. This distinguishes our model from those presented in the literature of network games... Nevertheless, our model can be extended by incorporating strategic interaction..."`

---

## II. Discourse Cohesion & Paragraph Progression Formula

### 1. Empirical Paragraph Baseline & Four-Move Internal Blueprint
Across 243 clean prose paragraphs:
- **Length Profile**: Mean **5.73 sentences / 116.2 words**; Median **5 sentences / 104 words**; IQR **4–7 sentences / 75–152 words**. Paragraphs are compact and modular; sprawling 10+ sentence / 250+ word blocks are rare.
- **Canonical Four-Move Paragraph Formula**:
  1. **Move 1 — Direct Conceptual/Propositional Anchor (1 sentence)**: Names the concept, analytical stage, or empirical pattern immediately in subject position.
  2. **Move 2 — Operational Specification or Exemplification (1–2 sentences)**: Unpacks definitions or instances via `Specifically,`, `That is,`, `For example,`, or `For instance,`.
  3. **Move 3 — Causal Mechanism or Scenario Differentiation (1–2 sentences)**: Traces variable pathways or regime splits using `Because...`, `When...`, `whereas...`, or `However,`.
  4. **Move 4 — Causal Closure or Taxonomic Verdict (1 sentence)**: Locks the paragraph's takeaway with `Thus / Therefore / Consequently / Accordingly` or `Overall / This suggests / This verifies`.

### 2. Functional Division of Topic Sentences vs. Concluding Sentences
- **Paragraph-Initial Topic Sentences**: Function as **structural signposts**, never suspense builders. Dominant openers are: concept/phenomenon subjects (`Experience effect characterises...`, `The small-worldness of Chinese villages is attributed to...`), methodological `We/Our` declarations (`We then simulated...`, `Our primary aim is to...`), participial/conditional frames (`Based on observations...`, `Using the simulation data, ...`, `Analyzing differences in...`), and sequential markers (`First, ...`, `In the intermediate stage, ...`). Paragraphs almost never open with an adversative pivot (only 1 of 243 paragraphs).
- **Paragraph-Final Concluding Sentences**: Function as **causal verdicts** or **procedural bridges**:
  1. *Causal Hammer (Primary)*: Uses `thus`, `therefore`, `consequently`, `accordingly`, or `This [result/phenomenon] + verdict verb` (e.g., `"Experience effect thus mainly occurs through close social relationships..."` [P2]; `"This result verifies Hypothesis 1."` [P5]; `"Therefore, the centralisation of the whole village is low."` [P6]).
  2. *Synthetic Zoom-Out*: Closes multi-point paragraphs with `Overall,`, `In general,`, or `Together,` (P2, P6).
  3. *Adversative Gap Hook / Procedural Handoff*: Ends with a crisp `However,` exposing an overlooked dimension (`"However, the role of negative effects is usually left undiscussed in literature."` [P2]) or bridges to the next section (`"To illustrate this, we first do a schematic analysis, and then conduct simulation experiments."` [P3]).

### 3. Six-Category Discourse Connector & Transitional Phrase Bank (Empirical Counts & Cross-Paper Spread)

| Functional Category | High-Frequency Core Workhorses (4–6 Papers) | Secondary Variants & Signature Constructions |
| :--- | :--- | :--- |
| **1. Contrast & Concession** | `but` (53, 5/6), `however` (49, 5/6), **`whereas`** (33, **6/6** — strong authorial marker), `still` (15, 4/6), `while` (14, 5/6), `although` (10, 4/6) | `nevertheless` (6, 2/6), `yet` (4, 3/6), `though` (4, 3/6), `rather than` (2), `in contrast` (2), `conversely` (2), `on the contrary` (1)<br>*Signature*: `A occurs through X, whereas B occurs through Y.` / `In practice, however, ...` |
| **2. Progression & Elaboration** | `also` (75, 6/6), `then` (35, 6/6), **`specifically`** (25, **6/6**), `especially` (17, 5/6), **`in addition`** (16, **6/6**), `meanwhile` (14, 4/6), `further` (14, 4/6), `next` (12, 4/6) | `in other words` (6, 3/6), `in particular` (6, 2/6), `moreover` (5, 4/6), `additionally` (4, 3/6), `subsequently` (4, 2/6), `finally` (4, 3/6), `likewise` (3, 2/6), `more importantly` (2)<br>*Signature*: **`This is especially true when...`** / `We first..., and then...` |
| **3. Conceptual Definition** | **`i.e.`** (**76, 6/6** — #1 lexical fingerprint), **`namely`** (14, 4/6), **`defined as`** (12, 5/6), `represents` (7, 5/6), `termed (as)` (7, 2/6), `consists of / composed of` (8, 5/6) | `called` (6, 2/6), `referred to as / refers to` (5, 2/6), `that is,`, `means that` (3, 3/6), `denotes` (2), `by which` (2), `hereafter`<br>*Signature*: `... (i.e., ...)` / `... (namely, ...)` / `We term X as Y for the sake of simplicity.` |
| **4. Introducing Evidence** | `Table X` (45, 6/6), `Fig. X / Figure X` (44, 5/6), `such as` (34, 5/6), **`according to`** (28, **6/6**), `e.g.` (23, 5/6), `for instance` (16, 5/6), `including` (14, 6/6), `for example` (11, 4/6), `we find / found` (20, 5/6) | `typically` (9, 4/6), `as shown in` (7, 3/6), `results show` (6, 3/6), `results suggest` (4, 3/6), `we observe` (2), `as depicted in` (1)<br>*Signature*: `as depicted in Fig. 1` / `According to the empirical study...` / `For instance, ...` |
| **5. Citing & Reporting Others** | **Factive/Empirical Verbs**: `show(s/ed)` (57, 5/6), `indicate(s/ed)` (42, 5/6), `find / found` (47, 6/6), `define(s/ed)` (27, 6/6), `examine(s/ed)` (26, 5/6), `observe(s/ed)` (19, 5/6), `demonstrate(s/ed)` (14, 4/6), `identify` (10, 5/6)<br>**Claim/Proposal Verbs**: `suggest(s/ed)` (21, 4/6), `propose(s/ed)` (15, 4/6), `claim(s/ed)` (12, 2/6), `argue(s/ed)` (11, 4/6), `consider(ed)` (12, 4/6) | `introduce(d)` (7, 4/6), `note(d)` (6, 3/6), `view(ed)` (4, 2/6), `investigate(d)` (4, 2/6), `document(ed)` (3, 2/6), `regard(ed)` (2, 2/6)<br>*Constraint*: Strictly neutral reporting verbs; avoids combative verbs (`contend`, `assert`, `posit`, `insist`). |
| **6. Conclusion & Inference** | **`thus`** (**65, 6/6** — dominant inferential marker), `generally / in general` (54, 6/6), **`therefore`** (38, 5/6), `lead(s) to` (19, 5/6), `in order to` (16, 3/6), `consequently` (10, 4/6), `accordingly` (9, 5/6) | `overall` (8, 3/6), `this indicates` (5, 4/6), `this suggests` (4, 3/6), `hence` (4, 3/6), `result(s) in` (4, 2/6), `as a result` (3, 3/6), `in turn` (3, 2/6), `so that / so as to` (5)<br>*Preference Ratio*: `thus` (65) + `therefore` (38) heavily dominate `hence` (4). |

---

## III. Syntactic Rhythm & Punctuation Habits

### 1. Sentence-Length Distribution & Cadence
Measured across 1,810 body sentences:
- **Summary Metrics**: Mean **23.42 words**, Median **20 words**, SD **16.86**, IQR **14–28 words**, P10–P90 **10–39 words**.
- **Solo-Draft Baseline vs. Co-Author Shift**: Across HX's primary-drafted core (P2, P3, P5, P6), median sentence length locks tightly at **18–21 words** (mean 21.7–24.7 words); only in P4 (co-authored with UK geographer Millington) does the median rise to 27 words (mean 28.9). **Target for style transfer: median 19–21 words, mean 22–24 words.**
- **Length Buckets**: Short (≤12 words) **20.2%** | Medium (13–25 words) **48.9%** | Long (26–40 words) **22.2%** | Very Long (>40 words) **8.7%**.
- **Alternation Rhythm (Adjacent-Sentence Transitions)**: Categorizing sentences as Short (`S` ≤14), Medium (`M` 15–26), and Long (`L` ≥27), transitions are dominated by `M→M` (201), `M→S` (180), and `S→M` (169), while back-to-back long sentences (`L→L`, 71) are the rarest transition. This creates a crisp **"medium steady exposition + long mechanistic/enumerative clause + short declarative punchline (`L→S` / `M→S`)"** cadence:
  - *P2*: 36-word contextual specification → `"Such social influence is referred to as peer effects."` (**9 words**)
  - *P5*: 20-word statistical interpretation → `"This result verifies Hypothesis 1."` (**5 words**)

### 2. Syntactic Structure Preferences
- **Linear SVO + Controlled Passive Voice**: Strongly prefers transparent linear SVO syntax with either an **abstract mechanism/system noun** or **operational `We`** in subject position. Objective passive constructions (`be + V-ed/en`) run at a steady **13.03 per 1,000 words** (541 instances), reserved for definitions (`are termed as`), causal attributions (`is attributed to`), and model setups (`are calibrated according to`).
- **Nominalization & Right-Branching Modification**: Nominalization suffix density (`-tion/-sion/-ment/-ity/-ness/-ance/-ence`) is **49.60 per 1,000 words** (2,059 instances). Crucially, HX avoids heavy pre-nominal modifier stacks; instead, he builds complexity via **right-branching `of/in/on` prepositional chains** (`the diffusion of innovations on social networks`, `1.11/1k` for 3-deep chains) and **post-nominal relative clauses** (`through which`, `where`, `wherein` [8 instances]), preserving short subjects and clean end-weight.
- **Existentials, Dummy `It`, and Participial Openers**: Zero colloquial fragments. Regular use of existential `There is/are` (`1.40/1k`, 58 instances), extraposed `It is [adj.] that/to` (`0.58/1k`, 24 instances, plus frequent `It turns out that...`), and sentence-initial participial/prepositional frames (`Based on...`, `Given...`, `Using...`, `Following...`, `By conducting...`; `0.72/1k`, 30 instances).
- **Syntactic Inversion**: **Strictly 0 occurrences across 42,394 words** (`Not only did...`, `Rarely do...`, `Only when... did...` = 0). **Never use literary inversion.**

### 3. Punctuation Quirks & Frequencies (Citations Stripped; Pure Prose Counts)
- **Parentheses `(...)` — Primary Syntactic Extension (39.6–100 per 100 sentences; 449 explanatory parentheses in pure prose)**: Performs three dedicated tasks: (1) inline operational glosses `(i.e., ...)` / `(namely, ...)`; (2) compact exemplification `(e.g., ...)` / `(such as ...)`; and (3) inline numbered lists `(1) ...; (2) ...; and (3) ...` or `(a) ...; (b) ...; and (c) ...` (94 instances).
- **Colons `:` — Structured Taxonomy & Rule Introducer (74 prose instances; ~4–18 per 100 sentences)**: Dedicated to introducing framework inventories, numbered findings, and formalized assumptions (`The framework integrates five elements: ...`, `The main results ... were the following: (1) ...`, `Assumption 1: ...`).
- **Semicolons `;` — Disciplined & Narrowly Functional (42 prose instances outside citations; ~2–11 per 100 sentences)**: Restricted almost exclusively to (1) separating complex numbered list items containing internal commas, and (2) `; that is,` reformulations or tightly symmetric parallel clauses (e.g., P6: `"the centralities of the lineage members in the same generation are close; and those of the members in different generations are also small."`).
- **Em-Dashes `—` & En-Dashes `–` — Near-Total Avoidance (0 em-dashes in 5 of 6 papers)**: Only P2 contains 4 em-dashes; P3 (2) and P6 (9) show rare spaced en-dashes (`–`). HX systematically delegates parenthetical asides to **round parentheses**, avoiding the dramatic pause of dashes.
- **Quotation Marks `'...'` vs. `"..."` — Terminological & Metaphorical Quarantine**: Rarely used for verbatim prose quotes; instead serves as a **conceptual/metaphorical distance marker**. Native drafts and UK-oriented venues (P2, P3, P6) strongly favor **single quotes** (`'coerced'`, `'acquaintance society'`, `'critical mass'`, `'chilling effects'`, `'infects'`, `'peer influence'`, 39 instances), shifting to double quotes only under US journal copy-editing (P1, P4).
- **Exclamation Marks `!` & Question Marks `?`**: **0 exclamation marks**; **0 rhetorical questions** (rare `?` occurrences in P5/P6 appear strictly inside decision-rule pseudocode or survey items).
- **Orthographic Fingerprint**: Default **British academic English** reflecting UCD/KCL training (`behaviour`, `neighbour`, `modelling`, `localised`, `centralisation`, `characterises`, `programme`: P2 UK=46/US=0, P3 UK=50/US=2, P6 UK=139/US=5), switching to US spelling only when required by US publishers (P1, P4).

---

## IV. Conceptual Domains & Verb–Noun Collocation Lexicon

### 1. Core Lexical Networks
Three tightly interlocking lexical fields anchor HX's prose:
- **Network & Complex-Systems Topology**: `multiplex network`, `network layer`, `node`, `tie`, `connectivity`, `transitivity`, `clustering coefficient`, `average path length`, `small-worldness`, `centralisation`, `degree`, `upstreamness`.
- **Micro-Behavioral Mechanisms & Game-Theoretic Economics**: `underlying causal mechanisms`, `adoption decision`, `propensity`, `threshold`, `externality`, `payoff`, `utility`, `shirking`, `disciplining device`, `self-enforcing agreement`, `heterogeneity`, `barriers to entry`.
- **Cross-Scale Flows & Coupled Systems**: `flows`, `spillover effects`, `embedded GHG emissions`, `global value chain (GVC)`, `coupled human and natural systems (CHANS)`, `telecoupling`, `evolutionary history`, `convergence`.

### 2. High-Signature Verb–Noun Collocation Inventory (Verbatim Corpus Attestations)

| Core Verb Lemma (Corpus Count) | Verbatim Signature Collocations | Functional Role |
| :--- | :--- | :--- |
| **`shape` / `reshape`** (35 / 6) | `shape individuals' economic behaviours` / `shape the diffusion process` / `shape the peer effect` / `reshape the social structure` | **Primary causal molding verb** (preferred over generic `impact`) |
| **`generate`** (45, 6/6 papers) | `generate a positive/negative externality` / `generate steep/flat/fluctuating diffusion curves` / `generate high levels of efficiency` / `generate upstream spillovers` | **System emergence & simulation output verb** |
| **`impose`** (17, 3/6 papers) | `impose indirect influence on diffusion` / `impose impacts on the diffusion` / `impose positive or negative externalities` / `impose a severe penalty` / `impose an exit cost` | **Structural/external constraint verb** (highly distinctive) |
| **`play a [adj.] role`** (14, 4/6 papers) | `play a dominant role (in shaping the diffusion)` / `play a critical role in guaranteeing...` / `play an intermediary role` | **Functional attribution** (paired with `dominant/critical/important`, never `pivotal/crucial`) |
| **`incorporate`** (13, 4/6 papers) | `incorporate experience and externality effects` / `incorporate the heterogeneity of individuals` / `incorporate these telecoupling framework elements` / `incorporate strategic interaction` | **Model/framework integration verb** |
| **`distinguish`** (12, 4/6 papers) | `distinguish three basic underlying mechanisms` / `distinguish different types of peer effects` / `distinguishes our model from those...` | **Analytical decomposition & boundary verb** |
| **`examine` / `investigate` / `explore`** (30 / 7 / 7) | `examine the underlying causal mechanisms` / `examine the roles of multiple peer effects` / `investigate the interplay of positive and negative effects` / `explore game theoretical ideas` | **Core analytical inquiry triad** (`examine` dominates) |
| **`account for`** (9, 4/6 papers) | `explicitly accounted for` / `accounted for by the existence of negative effects` / `accounting for environmental aspects of trade` / `account for an overwhelming large percentage` | **Mechanistic explanation & share attribution** |
| **`capture`** (7, 3/6 papers) | `capture the property of...` / `cannot be captured by considering bilateral trade alone` / `not alert enough to capture it` | **Representational capacity of models/metrics** |
| **`facilitate`** (6, 5/6 papers) | `facilitate such understanding` / `facilitate their decision` / `facilitate the comparison between...` / `facilitate or regulate the production` | **Restrained enablement verb** |
| **`sustain` / `maintain` / `guarantee`** (24 / 3 / 4) | `sustain high-effort equilibrium` / `maintain the agreement` / `guarantee members' work incentives` | **Equilibrium & institutional persistence** |
| **`lower` / `extract` / `offset`** | `lower the thresholds / barriers to entry` / `extract effort` / `offset / cancel each other` / `converge at a middle-level rate` / `circumvent the quagmire` | **High-precision micro-economic & dynamical verbs** |

### 3. Analytical Metaphor Systems
HX eschews lyrical or dramatic tropes in favor of **four disciplined scientific–engineering metaphor systems**:
1. **Spatial / Layered Architecture**: Treats social interaction as stacked geometric planes and boundaries—`multiplex layers`, `bridging ties`, `network distance`, `threshold`, `boundary value`, `upstream / downstream position`, `watershed`, `vacuum of social authority`, `quagmire`.
2. **Hydraulic & Mechanical Dynamics**: Models transmission, leakage, and oscillation—`flows`, `channels`, `spillover`, `carbon leakage`, `penetrate`, `vibrate around a middle-level rate`, `fluctuating curve`, `offset / cancel each other`, `trigger strategy`, `disciplining device`, `snowballing process`, `water ripples` (operationalizing Fei Xiaotong's metaphor into spatial decay weights).
3. **Biological Contagion & Evolution**: Frames non-strategic social transmission—`contagion fashion interaction`, `seed adopters`, `interacts with (like 'infects')`, `implanted into`, `evolutionary history`.
4. **Double-Entry Bookkeeping & Coercive Sanction**: Captures dual economic/social accounts and enforcement pressure—`two balance sheets (one measured in money, the other in emotions)` (P6), `holds deficits in both the economic and environmental accounts` (P4), `'coerced' into adopting` (P2/P3), `retaliation strategy`, `penal codes` (P5).

### 4. Negative Blacklist (Empirically Verified Zero-Frequency Terms Across 42,394 Words)
All **20 cliché groups** below are prevalent in generic academic prose and LLM outputs but register **exact frequency = 0** across HX's entire six-paper corpus. Enforce as strict negative constraints during text reconstruction:

| Blacklist Category | Forbidden Words / Phrases (Corpus Count = `0`) | Authentic HX Replacements |
| :--- | :--- | :--- |
| **A. Inflated LLM Buzzwords** | 1. `pivotal` / `play a pivotal role`<br>2. `paramount` / `of utmost importance`<br>3. `multifaceted`<br>4. `holistic`<br>5. `tapestry` / `realm`<br>6. `synergy` / `synergistic`<br>7. `myriad` / `plethora` | `dominant` / `critical` / `major`<br>`important` / `substantial`<br>`multiple` / `various` / `varied`<br>`comprehensive` / `unified` / `integrated`<br>`system` / `context` / `setting` / `framework`<br>`jointly` / `interplay` *(whitelisted, n=4)*<br>`many` / `a variety of` / `various` |
| **B. Ornamental Academic Verbs** | 8. `underscore(s)`<br>9. `leverage` / `leveraging`<br>10. `foster(ing)` / `bolster`<br>11. `elucidate` / `unravel` / `unveil`<br>12. `shed light on`<br>13. `pave the way` / `bridge the gap` | `highlight` / `emphasize` / `illustrate`<br>`use` / `utilize` / `build on`<br>`promote` / `enhance` / `facilitate`<br>`examine` / `explore` / `explain` / `reveal`<br>`allow insights about` / `help better understand`<br>`fill this gap` / `provide an effective approach` |
| **C. Hyperbolic Evaluatives** | 14. `crucial` / `vital` / `fundamental`<br>15. `robust` / `compelling` / `noteworthy`<br>16. `unprecedented` / `groundbreaking` / `innovative`<br>17. `imperative` / `indispensable` / `ubiquitous` | `critical` / `major` / `basic` / `essential`<br>`solid` / `strong` / `significant` / `consistent`<br>`novel` *(whitelisted, n=2)* / `new` / `promising`<br>`necessary` / `widely exist` / `common` |
| **D. Vague Hedges & Absolutist Boosters** | 18. `seem(s) to` / `appear(s) to` / `somewhat` / `mostly`<br>19. `undoubtedly` / `inevitably` / `evidently` / `considerably` / `greatly`<br>20. `in light of` / `it is worth noting` / `whereby` / `aforementioned` | `tend(s) to` / `generally` / `largely` / `mainly` / `relatively`<br>`significantly` / `substantially` / `clearly` / `obviously`<br>`according to` / `based on` / `through which` / `wherein` *(whitelisted, n=8)* |

> **Whitelist Guardrail (Do Not Over-Filter)**: Corpus verification confirms HX *does* occasionally use `delve` (n=2, specifically `delve into the specific underlying causal mechanisms`), `interplay` (n=4), `wherein` (n=8), `critical` (n=6), and `novel` (n=2). Preserve these as rare legitimate choices rather than banning them.

---

## V. Scholarly Persona & Rhetorical Restraint

### 1. Authorial Presence & Perspective: "Operational `We`" Paired with Third-Person Mechanisms
HX adopts neither detached bureaucratic impersonality nor essayistic subjectivity. His persona is that of a **hands-on computational social scientist / empirical modeler**:
- **Steady Operational First-Person Plural (`We`)**: `we / our / us` appears **331 times** (**18.3 per 100 sentences**, stably spanning 13.3–35.7/100 across all six papers), alternating cleanly with `This paper / This study` (38 instances).
- **Verbs Following `We` Are Strictly Procedural & Evidentiary**: Top collocations are `we use` (17, 6/6), `we find / found` (20, 5/6), `we set` (9), `we run` (9), `we measure` (7), `we present` (6, 5/6), `we test` (5), `we take` (5), `we assume` (5), `we calculate` (5), `we term` (4), and `we examine` (3). Subjective or emotive stances are virtually absent (`we believe` occurs only once across 42,394 words, and even there is empirically anchored: `"According to the result, we believe that..."` [P5]).
- **Hands-On Fieldworker Trace in Early Drafts**: In working paper P6 (*Characteristics of Chinese Rural Network*), first-person singular `I` surfaces 7 times in the data-construction subsection (`"I record all the marriages..."`, `"When I examine the network structure in the village, I take kinship ties..."`), revealing direct authorial immersion in fieldwork and coding; in all published journal outputs (P1–P4), this is strictly normalized to `We`.

### 2. Epistemic Intensity & Judgment Boundaries: Conditional Epistemic Restraint
HX's evaluative tone is characterized by **cool, parameter-bounded conditionalism** rather than normative sharpness or polemical force:
- **Possibility-Centered Modality Spectrum**: Epistemic/dynamical modals overwhelmingly dominate (`can` 176, `will` 81 [chiefly simulation trajectories], `could` 59, `would` 22, `may` 14, `might` 11), while deontic/prescriptive modals are tightly rationed (`should` 11, `must` 4, `need to` 4).
- **Scope-Limiting Hedges Over Epistemic Vagueness**: Rather than hedging with tentative impressionistic verbs (`seem to` = 0, `appear to` = 0), he calibrates precision via **scope adverbs**—`generally` (46, 6/6), `mainly` (27, 5/6), `largely` (16, 4/6), `relatively` (9, 4/6)—paired with quantitative magnitude adverbs (`significantly` 17, `substantially` 12) when data warrant them.
- **Conditionalized Policy & Theoretical Takeaways**: Recommendations and conclusions are routinely framed as **`If [regime A] → [mechanism/policy A]; However, in the situation that [regime B] → [mechanism/policy B]`** (e.g., P5 Conclusion on exit rights vs. exit restrictions), and critiques of prior scholarship remain dryly factual (`"We are not aware of any attempt to..."`, `"none of them examines..."`, `"are generally not explicitly accounted for"`).

---

## Verbatim Style-Transfer Anchors

The following three paragraphs are excerpted **verbatim** from three separate peer-reviewed publications by HX (only PDF line-wrap hyphens removed). Together they exemplify his **conceptual decomposition**, **problem-diagnosis & methodological pivot**, and **multi-layered mechanistic attribution**, serving as gold-standard few-shot anchors for style transfer.

### Anchor 1 — Conceptual Decomposition & Stage-Layered Taxonomy
> *Source*: P2 (*Journal of Innovation and Entrepreneurship*, 2018, *Background*, para. 2; 272 words)  
> *Fingerprint Signals*: Colon-introduced triad · `termed as` · `Specifically,` · parenthetical `(e.g. ...)` · `thus mainly` · `In addition,` · `consequently ... which in turn` · `Likewise,` · `In general,` · UK spelling

> The work by (HX et al. 2016) distinguishes three basic interactions through which peer effects take place in the diffusion of innovations: transmitting information, sharing experiences and externalities. They are termed as information effect, experience effect, and externality effect, respectively. Specifically, information effect refers to the influence of the transmission of awareness information of the innovation and general information about the cost and benefit of adopting the innovation. The effect can occur through any relationship ties through which individuals can communicate. Experience effect characterises the influence that one obtains by sharing experiential knowledge (e.g. know-how, localised techniques) or physical resources (e.g. seeds of a new crop, tools) from earlier adopters. Such knowledge and resource are generally scarce at this stage of the diffusion process. Experience effect thus mainly occurs through close social relationships, such as kinship or close friendship. In addition, an individual's adoption behaviour can lead to positive or negative externalities. They can affect other individuals regardless of whether those individuals also adopt the innovation. Negative externalities leads to the reduction of payoff when staying on the original choice, and consequently increases individuals' propensity to choosing the innovation, which in turn increases the diffusion in the group, generating a positive externality effect. Likewise, positive externalities can generate a negative externality effect. In empirical studies, negative externality effect is rarely considered mainly due to the difficulty of collecting data. In general, the three effects have significant impacts on different stages of the diffusion process. Information effect shapes the process mainly at the early stage, experience effect at the intermediate stage, and externality effect at the late stage as depicted in Fig. 1.

### Anchor 2 — Problem Diagnosis & Methodological Pivot
> *Source*: P3 (*Journal of Behavioral and Experimental Economics*, 2016, *Section 5.2: Separate effects versus integrated effect*, para. 1; 132 words)  
> *Fingerprint Signals*: Crisp extraposed thesis opener · epistemic restraint (`can`, `might`) · `In practice, however,` · `This practice ignores... and consequently...` · 8-word verdict hammer · `To illustrate this, we first..., and then...`

> It can lead to bias to measure peer effects as a composite without distinguishing the underlying effects. Peer effects might be mistakenly ignored when the underlying effects are opposite to each other. As discussed previously, peer effects are the result of multiple effects based on different mechanisms which usually take place through different types of ties. In practice, however, the researchers usually can only observe individuals' adoption status over a period of time. They then estimate whether peer effects exist and its magnitude by looking at the fraction of one's adopting peers when he decides to follow. This practice ignores the underlying effects and consequently different types of relationship through which they occur. It usually also does not take the negative effects into consideration. However, this can lead researchers to misestimation. To illustrate this, we first do a schematic analysis, and then conduct simulation experiments.

### Anchor 3 — Empirical Contrast & Layered Institutional Attribution
> *Source*: P4 (*Ecology and Society*, 2018, *DISCUSSION: Flows*, para. 3; 241 words)  
> *Fingerprint Signals*: Gerund-subject topic anchor · `For example,` · `; that is,` · double-entry accounting metaphor · multi-pair parenthetical `(e.g., ...)` · `generally... and thus...` · `For instance,` · `then ... and then ...` · `This phenomenon is rooted in...`

> Analyzing differences in VAX compared to embedded GHG emissions allows insights about the types of industries that use metals within telecoupled trade. For example, China is a net importer from Japan for VAX but a net exporter to Japan of GHG (compare Fig. 3 and Fig. 4); that is, China holds deficits in both the economic and environmental accounts in the trade with Japan. This is a common phenomenon in the trade between countries with more and less developed economies (e.g., between Poland/Hungary/Turkey and Germany/Italy, Russia and Japan/Germany, and Brazil/India and Italy). A major contribution to this phenomenon is that the less developed economy is generally located more upstream in the value chain, and thus more specialized in producing carbon intensive but low value-added products in the global division of labor. For instance, China generally exports intermediate products that require more energy to produce and have lower prices (due to low value added) than Japan. Japan then uses its more advanced technologies to add value to the products with small energy use and then re-exports them to China at much higher prices. The disparity of emissions between the two countries is strengthened by the fact that the emission intensity of metal industries in the less developed economy is higher. This phenomenon is rooted in the institutional situation that more developed countries generally apply stricter environmental regulations, and it is an important contributor to carbon leakage worldwide (e.g., Babiker 2005).
