<div align="center">
<img src="assets/profile-banner.svg" width="100%" alt="Dresden — Applied Mathematics · Trustworthy ML · Scientific Open Source"/>
</div>

<div align="center">
<img src="assets/profile-header.svg" width="100%" alt="I build systems that admit when they might be wrong. Then I test them where they break. A confident wrong answer is the most dangerous output. Figure: 38 illustrative cold-event traces; the parts above the 90% interval are red."/>
</div>

<br>

<div align="center">

[![Website](https://img.shields.io/badge/Website-000000?style=flat-square&logo=safari&logoColor=white)](https://dresdengoehner.com)&nbsp;
[![Proof & provenance](https://img.shields.io/badge/Proof_%26_Provenance-000000?style=flat-square&logo=github&logoColor=white)](https://dresdengoehner.com/proof.html)&nbsp;
[![Math Stack Exchange](https://img.shields.io/badge/Math_Stack_Exchange-000000?style=flat-square&logo=stackexchange&logoColor=white)](https://math.stackexchange.com/users/1769665/dresdeng)&nbsp;
[![The Backtest That Lied](https://img.shields.io/badge/The_Backtest_That_Lied-000000?style=flat-square&logo=github&logoColor=white)](https://dresdengman.github.io/the-backtest-that-lied)

</div>

<br>

# I build systems that admit when they might be wrong — then test them where they break.

A confident wrong answer is the most dangerous output a system can give, especially to someone who cannot check it. So I look for the places where models and forecasts fail **silently**, and I build things that say "I don't know" instead of guessing.

<div align="center">

| **64 people** | **0.84 → 0.64** | **0.94 → 0.10** |
|:---:|:---:|:---:|
| have tried the AI glasses I built (survey count); 9 still use them | coverage of my "90%" forecast intervals — winter hours, then the hours of 38 extreme-cold events (pooled; paper under review) | information coefficient of my best trading model, after I found the leak and rejected it |

**[Projects](#projects)** · **[Open source](#open-source)** · **[Mathematics](#mathematics)** · **[Community](#community)** · **[When I was wrong](#when-i-was-wrong)** · **[Competitions, writing and music](#competitions-writing-and-music)**

</div>

<br>

---

## Projects

<img src="assets/exhibit-01.svg" width="100%" alt="Exhibit 01 · QuietFrame — a system built to say uncertain"/>

<table><tr>
<td width="55%"><img src="assets/quietframe-white.jpg" width="100%" alt="QuietFrame Continuous Facets enclosure in white, studio render"/><br><sub>Continuous Facets enclosure, white · Blender render of the editable model, not a photograph of a manufactured device</sub></td>
<td width="45%"><img src="assets/quietframe-gate.svg" width="100%" alt="Confidence gate: four illustrative detections; the one below 0.70 becomes “uncertain” instead of guidance"/><br><sub>The confidence gate · designed animation with illustrative values, not a recording</sub></td>
</tr></table>

I started this because my grandmother lost most of her sight to glaucoma. When I was twelve, she stopped walking to the market alone. Commercial AI glasses cost hundreds of dollars, and most AI sounds equally sure whether it is right or guessing. For someone who cannot double-check with their own eyes, both problems are decisive. So I built the opposite: a pair that costs **under US$35** (US$32.29 itemized) and **stays silent or says "uncertain" rather than guess**. Below a confidence of 0.70, no detection becomes guidance.

- **20 units given away** with accessory kits; making instruction in 3 communities (my own count) · **64** survey respondents have used them · **85** survey responses (raw data published).
- **The survey also told me what's wrong.** Only 9 of the 64 were still using the glasses, and 48% said prompts were inaccurate or missed something important. Prompt accuracy is now the first thing to fix.
- [**OSHWA-certified open-source hardware** (UID US002879)](https://certification.oshwa.org/us002879.html) · [**501(c)(3) nonprofit**](https://hcb.hackclub.com/ai-glasses-for-navigation) — donations are tax-deductible in the US · **First external contributor merged** ([PR #42](https://github.com/DresdenGman/QuietFrame/pull/42)).

*A research prototype — not a medical device, and not a replacement for a cane, a guide dog or mobility training.*

<details>
<summary><b>Evidence, survey charts and limits</b></summary>

<br>

<table><tr>
<td><img src="assets/site/quietframe-survey-helpfulness.jpg" width="100%" alt="Survey chart: helpfulness ratings"/></td>
<td><img src="assets/site/quietframe-survey-problems.jpg" width="100%" alt="Survey chart: reported problems, led by inaccurate prompts"/></td>
</tr></table>

- **Survey:** 85 responses from a self-selected, non-random sample. Mean helpfulness 3.47 / 5 among the 64 who had used the glasses. 51 of the 85 were not filled in by the respondent directly (34 by a family member or volunteer, 14 by an organiser, 3 another way). Raw CSV: [docs/FEEDBACK.md](https://github.com/DresdenGman/QuietFrame/blob/main/docs/FEEDBACK.md).
- **Real traffic-light frames (Bosch dataset):** on 61 single-state red/green frames the laptop-camera path committed to a state on only 4 (coverage 6.6%); one red frame was read as green; on 104 frames with no light it said "green" twice. A distant vehicle-camera benchmark, not head-worn performance. [docs/EVALUATION.md](https://github.com/DresdenGman/QuietFrame/blob/main/docs/EVALUATION.md)
- **Synthetic calibration:** 0 false prompts and 0 misses on 14 drawn frames in 11 clips — drawn lamp discs, not street validation.
- **226 automated tests** (tree at 2026-12-11) · **Privacy:** event history keeps 0 raw video, audio or location fields · **Archive:** [DOI 10.5281/zenodo.23977544](https://doi.org/10.5281/zenodo.23977544)
- **Limits:** default perception is a colour heuristic; near-field performance has not been measured under the same protocol; the v0.4 enclosure has no published photograph of a built unit yet.

- **Status:** an honest status table in the repository separates what is real, what is a demo and what is only planned.
- **Credit:** it builds on an open-source codebase that the repository credits ([AI-FanGe/OpenAIglasses_for_Navigation](https://github.com/AI-FanGe/OpenAIglasses_for_Navigation)). What I developed: the itemized low-cost build, the confidence-gated guidance, the Lifelog app and the community program described below.

</details>

[→ Repository & build guide](https://github.com/DresdenGman/QuietFrame) · [→ Live Lifelog demo](https://dresdengman.github.io/QuietFrame/) · [→ Full record](https://dresdengoehner.com/projects/glasses.html)

**Same rule, smaller side project — QuietForecast.** It reads the National Weather Service outage forecast aloud (English, Spanish, Chinese; four marimba sounds) for people who cannot easily read a screen or depend on powered medical devices, and says "not sure" below 0.70 confidence. Levels are checked against a pre-registered rule; not yet tested with users. [→ Try it](https://dresdengman.github.io/QuietForecast/) · [→ Repository](https://github.com/DresdenGman/QuietForecast)

<img src="assets/quietforecast-strip.jpg" width="100%" alt="QuietForecast's four states in a row: Calm on blue, Watch on yellow, Act now on red, Not sure on grey"/>

<br>

<img src="assets/exhibit-02.svg" width="100%" alt="Exhibit 02 · Cold spells and GERT — when 90% confident means 64%"/>

Over a whole winter, a 90% load-forecast interval covers about 84% of hours, already short of its promise. During extreme cold events it falls further. I tested 38 weather-defined cold events in PJM, MISO, ERCOT, SPP, NYISO and ISO-NE (2014–2026), using only information available when the forecast was issued, with two base forecasts: my gradient-boosting quantile forecaster and the operators' own day-ahead forecasts.

- **A large gap, not yet established.** Conformal 90% intervals cover **0.64** of event hours against 0.84 of winter hours (20.3 points; 95% interval 10.0–30.5). This pooled 38-event analysis was not pre-specified; the 13 pre-specified primary events alone are inconclusive (12.9 points, −5.0 to 30.8).
- **It is not just a weak forecaster.** Intervals around the operators' day-ahead forecasts (36 events) show a gap of 18.2 points (12.8–23.6), although those forecasts are more accurate than mine.
- **The obvious repairs mostly fail.** About 92% of event misses lie above the interval. Recalibration selected without the target event repairs 3 of 23 large-gap events; calibrating on earlier cold events restores coverage only by widening intervals about 1.9-fold.

**Two solo-author papers, both under review.** *Under review means exactly that — neither has been accepted.*

- **"Calibrated for the Winter, Not for the Cold Snap"** — *International Journal of Forecasting*. Preprints: [Zenodo](https://doi.org/10.5281/zenodo.24490221) · [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7770198) · [Research Square](https://doi.org/10.21203/rs.3.rs-11870999/v1).
- **"Evaluation design and the skill of day-ahead probabilistic load forecasts during heat and cold spells"** — under review at *Applied Energy*. A pre-registered factorial study across 40 U.S. balancing authorities and 1,029 temperature-percentile events: the choice of evaluation design changes which calibration method looks best in 81% of events.

<details>
<summary><b>Study design and version history</b></summary>

<br>

- **Versions:** these are the results of version 2.0.0 of the code and data repository, which supersedes an earlier version (see [When I was wrong](#when-i-was-wrong)).
- **Protocol timing:** The first version's protocol was published in the same commit as its results, with no earlier timestamp; for the redesign behind version 2.0.0, the main plan (A9) was merged as a public pull request before the pull requests that contain its results, though that shows publication order, not that no result had been computed first; some later plans were published together with their results.
- In the first version's four PJM events, PJM's own day-ahead forecasts underestimated every peak (by 1.3% to 6.6%).

</details>

[→ PJM Cold-Spell Calibration Benchmark](https://github.com/DresdenGman/PJM-Cold-Calibration-Benchmark) · [DOI 10.5281/zenodo.24010849](https://doi.org/10.5281/zenodo.24010849)

**GERT (Grid Extreme Risk Toolkit)** puts that lesson into a tool: a forecast may be served only after it clears a calibration gate written before the evaluation window was opened. Version 1.4 missed the gate, so the forecast endpoint refuses to serve it, and the decision is published.

<table><tr>
<td width="50%"><img src="assets/gert-pipeline-dark.jpg" width="100%" alt="Pipeline: recorded data, features, model, the gate, evidence. Pass, and it serves; fail, and it is published anyway"/><br><sub>How a candidate earns the right to serve · today, no candidate has passed</sub></td>
<td width="50%"><img src="assets/gert-gate-dark.jpg" width="100%" alt="Gate chart: pre-registered gate 0.030; Q50 passes, Q90, Q95 and Q99 fail"/><br><sub>The gate: Q50 passed; Q90, Q95 and Q99 failed — 1 of 4, rejected</sub></td>
</tr></table>

<details>
<summary><b>GERT details</b></summary>

<br>

<table><tr>
<td width="50%"><img src="assets/site/gert-lab.jpg" width="100%" alt="GERT P50–P99 risk view, interface capture"/><br><sub>P50–P99 risk view · interface capture</sub></td>
<td width="50%"><img src="assets/gert-scenario.jpg" width="100%" alt="How much demand has to move, summer 2023 case: no cut, 21 hours above and 66,683 MWh short; 5% cut, 7 hours and 4,458 MWh; 6.393% cut, 0 hours"/><br><sub>How much demand has to move · summer 2023 case, assumed 80,000 MW</sub></td>
</tr></table>

- **Pilot sessions:** I ran two pilot sessions of the Historical Lab myself: **115+ participants** by my own attendance count (not published sign-ins), and **57 follow-up survey responses** (53 from the two sessions, 4 from people who ran the lab on their own) **averaging 4.33 / 5** (raw responses not published); GERT is listed on [MERLOT](https://www.merlot.org) and OER Commons (self-submitted listings), and was mentored and tested by Energy Innovation.
- **v1.4 was not promoted.** Absolute coverage errors Q90 0.035, Q95 0.044, Q99 0.032 against a gate of ≤ 0.03. Pinball skill against the seasonal baseline was +0.76 to +0.84 — skilled, and still rejected: the gate is the decision, not the skill score. [Decision record](https://github.com/DresdenGman/Grid-Extreme-Risk-Toolkit-GERT-/blob/main/docs/DECISION_RECORD_ERCOT_v1_4.md)
- **Historical Lab:** 216 hours of measured ERCOT load in three 72-hour cases. In the summer-2023 case (72 hours), at an assumed 80,000 MW, observed load exceeds capacity for 21 hours (66,683 MWh unserved-energy proxy); with a 5% load reduction, 7 hours. The capacity is an assumption, not a measurement.
- **Tests:** 147 backend and 83 frontend, passing on 2026-12-05. **Archives:** software [DOI 10.5281/zenodo.23982226](https://doi.org/10.5281/zenodo.23982226) · dataset [DOI 10.5281/zenodo.22975251](https://doi.org/10.5281/zenodo.22975251)
- **Limits:** the v1.4 window is 96 hours, small for tail quantiles; GERT is decision-support research, not a grid controller; a v1.5 candidate has been evaluated, but its freeze was committed after its evaluation window closed, so it is not a prospective pre-registration and its record is not yet on main.

</details>

[→ gertgrid.space](https://gertgrid.space) · [→ Repository](https://github.com/DresdenGman/Grid-Extreme-Risk-Toolkit-GERT-) · [→ Full record](https://dresdengoehner.com/projects/gert.html)

<br>

<img src="assets/exhibit-03.svg" width="100%" alt="Exhibit 03 · The Backtest That Lied — rejecting my own best result"/>

I built an A-share machine-learning strategy and ran **200+ LightGBM fits** across six experimental phases. The information coefficient looked excellent at **0.94**. It was contemporaneous target leakage. After the fix it fell to **0.10**. A genuine signal remained, concentrated in the least-liquid stocks, and it did not survive costs and realistic execution. I formally terminated the strategy.

> *The signal was real. The strategy was not. Statistical predictability and economic investability are different things.*

A clean negative result is worth more to me than a profitable-looking lie, and I wrote the project up that way. *Stated plainly: the original training and the RQAlpha data are not in the repository, so the 200+ fits cannot be reproduced from it.*
[→ Interactive write-up](https://dresdengman.github.io/the-backtest-that-lied) · [→ Repository](https://github.com/DresdenGman/the-backtest-that-lied)

**EPSILON** turns that habit into a system other people run. I built its core backtesting and assumption-audit engine; after I founded the AA Club (below), its members took over the review worksheet (now v2), the front end, data-preprocessing scripts and the beginner docs, while I keep core computation, the perturbation engine and release review. Its fixed reference case is a recorded **rejection**: baseline −7.75%, 0 of 5 stress tests passed.

<table><tr>
<td width="62%"><img src="assets/site/epsilon-evidence.jpg" width="100%" alt="EPSILON lab, evidence view, demo mode"/><br><sub>Lab · evidence view · demo-mode screenshot, not historical performance</sub></td>
<td width="38%"><img src="assets/site/diamond-challenge.jpg" width="100%" alt="Diamond Challenge 2026 certificate, Third Prize"/><br><sub>Diamond Challenge 2026 · Semifinal Event (Beijing) · Third Prize</sub></td>
</tr></table>

<details>
<summary><b>EPSILON details</b></summary>

<br>

<table><tr>
<td><img src="assets/site/epsilon-setup.jpg" width="100%" alt="EPSILON lab setup view"/></td>
<td><img src="assets/site/epsilon-overview.jpg" width="100%" alt="EPSILON overview screen"/></td>
</tr></table>

- **Case 001:** baseline −7.75%, 0/5 perturbations, rejected — a maintainer observation dated 2026-09-13, not an independent reproduction. **Independent replications: 0.**
- **Assumption Clinics:** the club's review sessions run on the EPSILON worksheet — five so far, each deep-reviewing 2–3 models in front of the people who built them. The most recent clinics were run entirely by members.
- **Recognition:** Diamond Challenge 2026 Semifinal Event (Beijing), Third Prize — a regional award. The worksheet is listed in [awesome-quant](https://github.com/wilsonfreitas/awesome-quant/pull/735) (one list entry, not adoption evidence).
- **History:** a December 2025 Python desktop simulator, then Next.js / FastAPI generations, then the current no-login evidence instrument. Educational research, not investment advice.

</details>

[→ epsilonfield.space](https://epsilonfield.space) · [→ Repository](https://github.com/DresdenGman/EPSILON-trading-simulator) · [→ Full record](https://dresdengoehner.com/projects/epsilon.html)

<br>

<img src="assets/exhibit-04.svg" width="100%" alt="Exhibit 04 · FutureOS — decisions that remember why they changed"/>

<img align="right" src="assets/site/futureos.jpg" width="42%" alt="FutureOS guided walkthrough, interface capture"/>

A decision operating system that keeps the contract made before anyone knew the answer — the question, a probability, a success rule, a deadline — then keeps each update you record, with the evidence you cite, until it resolves. The original forecast is scored with the Brier rule, so later updates cannot improve the score; separating process from luck is a written reflection, not a computed score.

**The thinnest evidence of anything here:** the public impact ledger records 2 instrument starts and 2 completions. It makes no claim yet that using it improves judgment.

[→ futureos.space](https://futureos.space) · [→ Repository](https://github.com/DresdenGman/futureos)

<br clear="right">

<br>

#### Also in the workshop

Three smaller design studies. Every picture here is a render, and each caption says what kind.

<table><tr>
<td width="33%" valign="top">
<img src="assets/form-follows-force.jpg" width="100%" alt="Form Follows Force: a chair, a bridge model and a lamp stand shaped by topology optimization, Blender render of the STL files"/>

**[Form Follows Force](https://github.com/DresdenGman/Form-Follows-Force)** · A chair, a lamp and a bridge model in which every gram of material was placed by a load, and a ledger of where that idea won and where it lost. In simulation, conventional twins built from exactly the same amount of material deflect 4.9× to 5.5× as much (lower bounds are in the repo's ledger).

<sub>Blender render of the STL files · a linear-elastic simulation study: nothing has been printed or load-tested yet</sub>
</td>
<td width="33%" valign="top">
<img src="assets/tactile-math-atlas.jpg" width="100%" alt="Tactile Math Atlas: six tactile math plates with braille labels, from a linear graph to the Riemann zeta function, renders of the meshes"/>

**[Tactile Math Atlas](https://github.com/DresdenGman/Tactile_Atlas)** · A graph you can read with your hands, hear left to right, and have explained aloud: 28 3D-printable plates for blind and low-vision students, from y = x to the Riemann zeta function, each with a spoken tour and a tone file. [Live atlas ↗](https://dresdengman.github.io/Tactile_Atlas/site/)

<sub>Renders of the meshes, not photographs · nothing has been printed, reviewed by a braille transcriber, or tried with a blind or low-vision student yet</sub>
</td>
<td width="33%" valign="top">
<img src="assets/code-rain-ring.jpg" width="100%" alt="Code Rain Ring: left, a square-headed metal ring with green code rain on a small display, AI-assisted concept render based on the CAD; right, exploded CAD render showing glass, OLED, PCB, batteries, cover strip and charging socket"/>

**[Code Rain Ring](https://github.com/DresdenGman/code-rain-ring)** · A metal ring with Matrix-style code rain on a 0.66" OLED: tap to wake, magnetic charging, a head about 4.15 mm thick, in two sizes. Designed from scratch in parametric CAD (Python + CadQuery) over 10 iterations, inspired by Daniel Idle's Digital Rain Ring.

<sub>Left: AI-assisted concept render based on the CAD, not a photograph · right: direct CAD render, exploded (glass, OLED, PCB, batteries, strip, socket) · the repo lists the open issues, including how the display goes into the shell</sub>
</td>
</tr></table>

---

## Open source

**32 merged pull requests across 21 third-party repositories** (GitHub search, December 10, 2026; my own projects are excluded), plus one curated-list entry. Every pull request, with its file and line counts and the maintainer exchange behind it, is on [my open-source page](https://dresdengoehner.com/contributions).

**The repositories I have contributed to have 300,000+ combined GitHub stars** (Dify, Argo CD, PEFT, NetworkX, Tornado and others). That is the reach of the projects I worked in, not stars earned by my patches.

What I want you to see is how the work changes in review:

- **SALib — Goda Shapley effects** ([PR #686](https://github.com/SALib/SALib/pull/686), 11 files, +659). A new estimator from a research paper. After discussion with the maintainer, the API keeps raw variance-unit effects and exposes normalised shares separately. The maintainer's final optimisation made it roughly 15–50× faster, and I record that as their work. SALib is where my contribution is deepest: 8 merged PRs.
- **NetworkX — PageRank tolerance** ([PR #8735](https://github.com/networkx/networkx/pull/8735)). I proposed a warning with tests. Reviewers judged it too much, so I cut the PR down to documentation, and the maintainers improved the wording.
- **MAPIE** ([#953](https://github.com/scikit-learn-contrib/MAPIE/pull/953)): AUROC/AUARC uncertainty metrics · **Fairlearn** ([#1674](https://github.com/fairlearn/fairlearn/pull/1674)): confidence intervals in `plot_metric_frame` · **Briefcase** ([#2939](https://github.com/beeware/briefcase/pull/2939)): CI hardening with zizmor.

<details>
<summary><b>Merged pull requests — screenshots and index</b> (most maintainer exchange first)</summary>

<br>

<img src="assets/site/upstream-merges.jpg" width="100%" alt="Nine merged pull requests: pandapower, Dify, NetworkX, PEFT, MAPIE, Argo CD, StatsForecast, Pint and Tornado"/>

<table><tr>
<td><img src="assets/site/pr-mapie-953.jpg" width="100%" alt="scikit-learn-contrib/MAPIE#953 merged"/></td>
<td><img src="assets/site/pr-salib-686.jpg" width="100%" alt="SALib/SALib#686 merged"/></td>
</tr><tr>
<td><img src="assets/site/pr-statsforecast-1175.jpg" width="100%" alt="Nixtla/statsforecast#1175 merged"/></td>
<td><img src="assets/site/pr-black-5660.jpg" width="100%" alt="psf/black#5660 merged"/></td>
</tr></table>

| Repository | Pull request | What it does | Size |
|:--|:--|:--|--:|
| scikit-learn-contrib/MAPIE | [#953](https://github.com/scikit-learn-contrib/MAPIE/pull/953) | AUROC and AUARC uncertainty metrics | +349 −0 |
| beeware/briefcase | [#2939](https://github.com/beeware/briefcase/pull/2939) | zizmor pre-commit hook; GitHub Actions security fixes | +78 −38 |
| SALib/SALib | [#678](https://github.com/SALib/SALib/pull/678) | Sobol analysis with partially constant multi-output columns | +92 −12 |
| Nixtla/statsforecast | [#1175](https://github.com/Nixtla/statsforecast/pull/1175) | `conformal_error` prediction-interval method | +81 −5 |
| Nixtla/neuralforecast | [#1563](https://github.com/Nixtla/neuralforecast/pull/1563) | FreDF loss: time-domain MSE + frequency-domain MAE | +121 −1 |
| networkx/networkx | [#8735](https://github.com/networkx/networkx/pull/8735) | Documentation note on PageRank tolerance (first proposed as a warning) | +6 −0 |
| huggingface/peft | [#3417](https://github.com/huggingface/peft/pull/3417) | IA3 documentation: usage, module selection, LoRA comparison | +20 −1 |
| repowise-dev/repowise | [#788](https://github.com/repowise-dev/repowise/pull/788) | Architectural decisions delivered into Codex SessionStart | +64 −15 |
| fairlearn/fairlearn | [#1674](https://github.com/fairlearn/fairlearn/pull/1674) | Auto-detect built-in confidence intervals in `plot_metric_frame` | +322 −0 |
| SALib/SALib | [#694](https://github.com/SALib/SALib/pull/694) | Retained bootstrap resamples in Morris analysis | +278 −16 |
| SALib/SALib | [#686](https://github.com/SALib/SALib/pull/686) | Goda Shapley effects method | +659 −0 |
| ronsse/trellis-ai | [#352](https://github.com/ronsse/trellis-ai/pull/352) | Document the `save_experience` trace schema | +36 −1 |
| Nixtla/statsforecast | [#1176](https://github.com/Nixtla/statsforecast/pull/1176) | `py.typed` marker (PEP 561) | +0 −0 |
| SALib/SALib | [#716](https://github.com/SALib/SALib/pull/716) | Group-aware Shapley effects | +212 −44 |
| psf/black | [#5660](https://github.com/psf/black/pull/5660) | Keep commented expressions together (preview style) | +103 −9 |
| e2nIEE/pandapower | [#3351](https://github.com/e2nIEE/pandapower/pull/3351) | `pf_res_plotly` accepts plotly and matplotlib colorscale names | +268 −35 |
| tornadoweb/tornado | [#3855](https://github.com/tornadoweb/tornado/pull/3855) | `Allow` header on 405 responses (RFC 9110) | +67 −0 |
| bashtage/linearmodels | [#862](https://github.com/bashtage/linearmodels/pull/862) | No weighted copies when all weights are 1 | +213 −3 |
| hgrecco/pint | [#2551](https://github.com/hgrecco/pint/pull/2551) | `Quantity.__setitem__` across Quantity classes | +24 −1 |
| Nixtla/statsforecast | [#1241](https://github.com/Nixtla/statsforecast/pull/1241) | Fixed theta parameter for Theta models | +47 −0 |
| SALib/SALib | [#693](https://github.com/SALib/SALib/pull/693) | Non-finite Morris samples for unbounded distributions | +125 −0 |
| fairlearn/fairlearn | [#1673](https://github.com/fairlearn/fairlearn/pull/1673) | Clearer fitted-state check in adversarial mitigation | +6 −6 |
| koaning/scikit-lego | [#805](https://github.com/koaning/scikit-lego/pull/805) | Clearer equal-opportunity warning | +5 −2 |
| e2nIEE/pandapower | [#3291](https://github.com/e2nIEE/pandapower/pull/3291) | MATPOWER round trip keeps three-winding transformers | +238 −18 |
| SALib/SALib | [#688](https://github.com/SALib/SALib/pull/688) | Seed the delta SVM regression test | +2 −1 |
| SALib/SALib | [#685](https://github.com/SALib/SALib/pull/685) | Seed the discrepancy test sample | +1 −1 |
| ag2ai/faststream | [#3015](https://github.com/ag2ai/faststream/pull/3015) | Redis `StreamSub` declare option | +55 −1 |
| argoproj/argo-cd | [#29173](https://github.com/argoproj/argo-cd/pull/29173) | Fix config-management-plugin docs link | +1 −1 |
| langgenius/dify | [#38626](https://github.com/langgenius/dify/pull/38626) | `caplog` instead of patching `logger.warning` in a test | +6 −5 |
| SALib/SALib | [#719](https://github.com/SALib/SALib/pull/719) | Warn when second-order Sobol indices are requested with fewer than 3 parameters or groups | +174 −1 |
| scikit-rf/scikit-rf | [#1466](https://github.com/scikit-rf/scikit-rf/pull/1466) | `interpolate_from_params`: interpolate on each network's own parameter value, and raise a clear error on duplicated or ambiguous values | +154 −9 |
| perrygeo/python-rasterstats | [#334](https://github.com/perrygeo/python-rasterstats/pull/334) | `zonal_stats` masked-array and nodata handling | +80 −4 |
| wilsonfreitas/awesome-quant | [#735](https://github.com/wilsonfreitas/awesome-quant/pull/735) | List entry for EPSILON (disclosed as the author's own) | +1 −0 |

Size is the whole merged diff, including commits maintainers pushed to my branch. For example, in SALib #693 my commit is +42 lines; the maintainer added the extra tests and a refactor.

</details>

[→ Write-ups for selected merges](https://github.com/DresdenGman/open-source-contributions) · [→ Case studies: SALib, StatsForecast](https://github.com/DresdenGman/open-source-case-studies)

---

## Mathematics

**30 proof-based answers across five Stack Exchange communities — combined reputation 1,663; on Math Stack Exchange, reputation 1,174** (checked November 28, 2026). The questions run from algebraic geometry and spin geometry to martingales, measure theory and the generalised Monty Hall problem.

**[Why prove it yourself?](https://github.com/DresdenGman/why-prove)** — a short essay on why I still write proofs by hand: *"AI made generating answers cheap. It did not make mattering who checked them cheap."*

<details>
<summary><b>Selected answers</b> (most exchange with the asker first)</summary>

<br>

<table><tr>
<td><img src="assets/site/mse-clifford.jpg" width="100%" alt="Answer: decomposition of the Clifford algebra, accepted"/></td>
<td><img src="assets/site/mse-group-homology.jpg" width="100%" alt="Answer: group homology of the integers, accepted"/></td>
</tr><tr>
<td><img src="assets/site/mse-monty-hall.jpg" width="100%" alt="Answer: the generalised Monty Hall problem"/></td>
<td><img src="assets/site/mse-metric-embedding.jpg" width="100%" alt="Answer: embedding the square-root metric on R into R^n"/></td>
</tr></table>

| Question | Result |
|:--|:--|
| [Hardy–Littlewood maximal function in Axler's *Measure, Integration & Real Analysis*](https://math.stackexchange.com/questions/5143561/hardy-littlewood-maximal-function-in-axlers-measure-integration-real-analysi/5143569#5143569) | Accepted |
| [Decomposition of the Clifford algebra and complexified Clifford algebra](https://math.stackexchange.com/questions/5143489/decomposition-of-the-clifford-algebra-and-complexified-clifford-algebra/5143499#5143499) | Accepted |
| [Backwards paths leave compact sets inside a basin of attraction](https://math.stackexchange.com/questions/5143580/backwards-path-leave-compact-sets-inside-basin-of-attraction/5143601#5143601) | Accepted |
| [A confusion on Mazur's discussion (Galois deformations)](https://math.stackexchange.com/questions/5143587/a-confusion-on-mazurs-discussion/5143599#5143599) | Accepted |
| [Injectivity of a homomorphism of sections (algebraic geometry)](https://math.stackexchange.com/questions/5143544/how-to-show-that-the-homomorphism-rho-gammav-f-to-fdf-k-is-injectiv/5143549#5143549) | |
| [Group homology of (ℤ, +)](https://math.stackexchange.com/questions/5143478/calculate-group-homology-h-ng-a-for-g-mathbbz/5143511#5143511) | Accepted |
| [Neighbourhood with convex sections for the graph of a correspondence](https://math.stackexchange.com/questions/5143582/neighborhood-with-convex-sections-for-the-graph-of-a-correspondence/5143600#5143600) | Accepted |
| [A normal form forced by a cyclic digit-step shell](https://math.stackexchange.com/questions/5143492/is-this-normal-form-forced-by-a-reverse-orientation-cyclic-digit-step-shell/5143536#5143536) | Accepted |
| [How does the Monty Hall problem look generalised?](https://math.stackexchange.com/questions/5143495/how-does-the-monty-hall-problem-look-generalized/5143500#5143500) | |
| [For which composite s does pᵏ − s hit a prime?](https://math.stackexchange.com/questions/5143502/for-which-composite-s-does-pk-s-hit-a-prime-for-small-prime-p-and-integ/5143507#5143507) | |
| [Tensor derivatives in continuum mechanics](https://math.stackexchange.com/questions/5143667/tensor-derivatives-in-continuum-mechanics/5143734#5143734) | Accepted |
| [Does ℝ with d(x, y) = √\|x − y\| embed into some ℝⁿ?](https://math.stackexchange.com/questions/5143660/does-the-metric-space-mathbb-r-with-metric-dx-y-sqrtx-y-embed-into/5143762#5143762) | |
| [New solutions of x₁⁸+x₂⁸+x₃⁸+x₄⁸ = y₁⁸+y₂⁸+y₃⁸+y₄⁸](https://math.stackexchange.com/questions/5144004/new-solutions-for-the-equation-8-4-4-or-x-18x-28x-38x-48-y-18y-28/5144065#5144065) | |
| [A reference for Gagliardo–Nirenberg on bounded domains](https://math.stackexchange.com/questions/5143443/looking-for-a-reference-gagliardo-nirenberg-inequality-on-bounded-domains/5143550#5143550) | |
| [Are X and Y martingales, given the tables?](https://math.stackexchange.com/questions/5143344/are-x-and-y-martingales-given-the-values-in-the-tables/5144061#5144061) | Accepted |
| [Molar concentration via nonstandard analysis](https://math.stackexchange.com/questions/5139104/how-could-we-define-molar-concentration-using-nonstandard-analysis/5143823#5143823) | Accepted |
| [Flatness of a finite-type morphism from closed points of closed fibres](https://math.stackexchange.com/questions/5143464/proving-flatness-of-a-finite-type-morphism-from-flatness-at-closed-points-of-clo/5143539#5143539) | Accepted |
| [Completeness of Lᵖ spaces](https://math.stackexchange.com/questions/5153764/proof-of-the-completeness-of-lp-spaces/5154593#5154593) | |
| [Products of generating classes and the product σ-algebra](https://math.stackexchange.com/questions/5148907/is-the-product-of-generating-classes-a-generating-class-for-the-product-sigma-al/5154589#5154589) | |
| [The σ-algebra on C(ℝ₊, E) generated by coordinate maps](https://math.stackexchange.com/questions/5149051/space-c-mathbbr-e-endowed-with-sigmax-mapsto-x-tt-geq-0/5149622#5149622) | |
| [A line and its corresponding homogeneous point](https://math.stackexchange.com/questions/5143510/relationship-between-line-and-corresponding-homogeneous-point/5143634#5143634) | Accepted |
| [A divisibility property of polynomial values](https://math.stackexchange.com/questions/5143558/a-divisibility-property-of-polynomial-values/5143568#5143568) | |

Three early answers were deleted on 2026-11-16 after a self-audit of how they had been received, and are not listed.

</details>

[→ Profile](https://math.stackexchange.com/users/1769665/dresdeng) · [→ Every answer with its exchange](https://dresdengoehner.com/math.html)

---

## Community

<table><tr>
<td width="35%" valign="top"><img src="assets/site/club-brochure-en.jpg" width="100%" alt="The club's brochure: mathematical modeling, data visualization projects and club activities"/><br><sub>The club's own brochure</sub></td>
<td width="65%" valign="top">

**AA Club — Applied Mathematics and AI** · *founded and led*

A club built as a system, not a meeting. New members learn by doing real projects, and when they are stuck they get questions instead of answers.

- **20+ members · 30 completed projects** across individual, group and showcase collections — census and population structure, sentiment, forecasting.
- **Assumption Clinics:** five sessions so far, each deep-reviewing 2–3 members' models against the EPSILON worksheet. The recent ones were run entirely by members — the system now works without me in the room.

</td>
</tr><tr>
<td width="35%" valign="top"><img src="assets/site/proof-to-ai-group.jpg" width="100%" alt="Proof to AI students and mentors, group photo"/><br><sub>Proof to AI · students and mentors</sub>

> **AI generates —<br>you prove.**

[→ prooftoai.org](https://prooftoai.org)

</td>
<td width="65%" valign="top">

**Proof to AI** · *U.S. 501(c)(3) nonprofit · First Student Ambassador, China Region*

A nonprofit about how math students survive and thrive in the AI era. Its premise: treat a model's answer as the starting point — check every step, find the gap, and only then trust it.

Since August 2025 I have adapted the English AI-proof error bank for Chinese students, hosted bilingual AI Proof Audit sessions, and run three hands-on workshops (25–40 students each) across 4–6 partner schools and math clubs, where students hunt for the hidden logical leaps in model-generated proofs. I am now handing the China region's day-to-day hosting to the next ambassador.

</td>
</tr></table>

**[Nexus Club OS](https://github.com/DresdenGman/nexus-club-os)** · a bilingual (English / Chinese) club platform I built for my school: club directory, membership applications, activity coordination and approvals in one workspace. It is a code project; no usage numbers are claimed.

**Digital help for low-vision seniors** · *since grade 8* — a separate, offline line of work: at a community elder-service station in Beijing, and now at a senior center in California, I sit with a fixed group of older adults with low vision and set up the tools already on their phones — screen readers, large text, scam-text blocking, appointment and bill help. Before leaving Beijing I trained two younger students to take over, and left each regular a one-page card of their own settings and habits. No prototypes, no testing on them — just the help itself.

---

## When I was wrong

Most portfolios list wins. These are mine in the other direction, and each is documented in its repository:

- **A 0.94 information coefficient** that was target leakage. Fixing it and rejecting the strategy is [Project 3](https://github.com/DresdenGman/the-backtest-that-lied).
- **A release I did not promote.** My grid-risk toolkit's v1.4 missed its own predeclared coverage gate (absolute error ≤ 0.03; the Q90 error was 0.035), so I did not ship it as an improvement. [GERT](https://github.com/DresdenGman/Grid-Extreme-Risk-Toolkit-GERT-)
- **A pre-specified criterion I narrowly missed.** In the first version of my cold-spell study, the strictest form of the collapse hypothesis failed on Winter Storm Elliott, and I report it that way.
- **Cold-spell results I superseded.** The score normaliser in my own leave-one-event-out calibration was wrong, so I corrected it and no longer stand by the first version's leave-one-event-out numbers (they stay in the repository for the record); the original frontier condition in the repair test was also mis-coded. The first version's headline claims are marked superseded, and a "replication" by my second learner does not count, because that learner turned out to predict almost the same value for every hour. [PJM benchmark](https://github.com/DresdenGman/PJM-Cold-Calibration-Benchmark)
- **A PR I shrank.** My NetworkX warning was reduced to documentation after review.
- **Glasses that don't yet work well enough.** Nearly half of surveyed users found the prompts inaccurate, and only 9 of 64 were still using them.
- **Answers I took down.** I deleted three early Math Stack Exchange answers after auditing how they had been received.

<details>
<summary><b>How I use AI tools, and what I verify myself</b></summary>

<br>

I am responsible for every change I submit. I use AI tools as a secondary aid, not as a substitute for reading the code or designing the fix.

- **What I own:** choosing which issues to work on, tracing root causes, designing and writing the core fix, running the test suite locally, and replying to maintainer review myself.
- **Where AI is bounded:** searching unfamiliar modules for historical API behavior, expanding repetitive `pytest` parameter tables after I specify the edge cases, and checking derivations and docstrings for slips. Nothing generated enters a commit without line-by-line review and independent verification.

**Calibration in practice:** In [NetworkX #8735](https://github.com/networkx/networkx/pull/8735), my first patch added a runtime warning. A maintainer pointed out that warnings add overhead and are often ignored for a parameter-interpretation issue, so I removed the warning and its tests and reduced the PR to a documentation note, which was then improved by a second maintainer and merged. Knowing when to pull back is part of the work.

</details>

---

## Competitions, writing and music

**Competitions.** USAMO 2026 Qualifier · AIME 2026 14/15 · BMO Round 2 Distinction · SMT 2026 Algebra 3rd, Discrete 7th · BPhO Round 1 Global Top Gold · USACO Gold. Certificates are on [my proof page](https://dresdengoehner.com/proof.html).

**[The result I refused to call reliable](https://dresdengoehner.com/notes/the-result-i-refused-to-call-reliable.html)** — an essay (August 2026) on why GERT v1.4 was not shipped:

> *If a test cannot stop a release, it is not a gate; it is decoration.*

**Marimba and orchestra.** I have played percussion since grade 3 and led my school symphony orchestra as its president since grade 7; we took a city-level first place. The music playing on [my website](https://dresdengoehner.com) is me on marimba, and QuietForecast's four alert sounds are marimba figures: a held roll means "not sure".

---

<div align="center">

**Energy Policy Modeling Intern, [Energy Innovation: Policy & Technology LLC](https://energyinnovation.org/), summers 2025 and 2026** — electricity-demand forecasting, extreme-weather calibration and tail-risk analysis.

[website](https://dresdengoehner.com) · [proof & provenance](https://dresdengoehner.com/proof.html) · [Math Stack Exchange](https://math.stackexchange.com/users/1769665/dresdeng)

</div>
