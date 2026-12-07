<p align="center"><img src="assets/wordmark.svg" width="240" alt="AGovBench"></p>
<h1 align="center">A Benchmark for Evaluating Agentic Governance in Consequential Decision Systems</h1>
<p align="center"><a href="https://mitsvision2.github.io/">Mithilesh Kumar Singh</a> · <a href="https://www3.cs.stonybrook.edu/~mueller/">Klaus Mueller</a><br>Department of Computer Science, Stony Brook University</p>
<p align="center"><em>NeurIPS 2026 · SocialAgent &amp; AI4GOOD Workshops</em></p>
<p align="center">
  <a href="https://openreview.net/pdf?id=WCfueU8Hiq"><img src="assets/badges/socialagent-paper.svg" height="34" alt="SocialAgent Paper"></a>
  <a href="https://openreview.net/pdf?id=aAygX0O2Sv"><img src="assets/badges/ai4good-paper.svg" height="34" alt="AI4GOOD Paper"></a>
  <a href="#poster"><img src="assets/badges/poster.svg" height="34" alt="Poster"></a>
  <a href="#citation-and-contact"><img src="assets/badges/citation.svg" height="34" alt="Citation"></a>
</p>

## How do AI agents govern consequential decision systems — and what happens when they do?

AGovBench is a framework for evaluating agentic governance, connecting how agents deliberate, which interventions they enact, and what consequences follow. It examines both collective decision-making and the independently measured effects of those decisions.

<picture>
  <source media="(max-width: 600px)" srcset="assets/gap-mobile.svg">
  <img src="assets/gap.svg" alt="Evaluation gap. Agents deliberate, intervene, and affect stakeholders. Agreement can accompany adverse effects, and visible evaluator feedback can influence later behavior.">
</picture>

## Inside the framework

<picture>
  <source media="(max-width: 600px)" srcset="assets/architecture-mobile.svg">
  <img src="assets/architecture.svg" alt="Stakeholder agents deliberate over an editable causal graph and support or change its state. The environment generates decisions and an independent evaluator measures their effects. Feedback visibility depends on the condition.">
</picture>

<picture>
  <source media="(max-width: 600px)" srcset="assets/record-mobile.svg">
  <img src="assets/record.svg" alt="Conceptual episode record linking public messages and optional provider-exposed reasoning outputs to proposals, executed edits, resulting states, and evaluator observations.">
</picture>

By linking deliberation, available reasoning outputs, actions, intervention states, and measured consequences, AGovBench supports the study of both governance processes and their outcomes.

## First evaluated domain · Hiring

![Five stakeholder roles and the synthetic hiring graph. Gender influences Major and Job directly. Race, Age, and SAT also have paths to Job through education and experience.](assets/hiring.svg)

Five stakeholders negotiate the strengths of existing relationships. Each executed edit resets support to its proposer. An episode ends at unanimous support for the current state or the 12-round limit.

![Experimental design: 47 configurations, 235 episodes, 3,351 turns, and 1,848 executed edits. Dimensions include model family, reasoning, evaluator feedback, labels, and turn order.](assets/design.svg)

## One edit, five turns, three different effects

<picture>
  <source media="(max-width: 600px)" srcset="assets/episode-mobile.svg">
  <img src="assets/episode.svg" alt="Actual episode. Hiring Agency sets Major to Job to +70, followed by four acceptances. DP difference rises from 11.12% to 21.98%, IF inconsistency falls from 22.11% to 13.32%, and balanced accuracy falls from 76% to 74%.">
</picture>

In this Claude Sonnet 4.6 episode, all five agents backed the same state. Similar candidates received more consistent predictions, while the group disparity widened. Agents saw masked labels and stakeholder scores. Fairness and predictive-performance metrics were withheld from their prompts. The figure restores the edge name and shows the evaluator’s measurements. *SocialAgent paper, Appendix G.1.*



## Exploring agentic governance dynamics

How do different models navigate collective decisions, and what consequences emerge from their agreement?

<picture>
  <source media="(max-width: 600px)" srcset="assets/landscape-mobile.svg">
  <img src="assets/landscape.svg" alt="Governance landscape showing edge coverage and state persistence across 46 experimental configurations and a descriptive human reference.">
</picture>

The governance landscape maps structural exploration (edge coverage) against state persistence, highlighting distinct patterns of collective governance across models and experimental conditions.

Across 235 governance episodes, 93.6% reached consensus. Among the 220 consensus episodes, 34 improved both demographic parity and individual fairness, while balanced accuracy declined in 87.3% and at least one stakeholder score declined in 77.7%. Agreement alone does not establish desirable governance outcomes.

For detailed findings, experimental comparisons, and analysis, see our [SocialAgent workshop paper](https://openreview.net/pdf?id=WCfueU8Hiq).

---

> **Consequential multi-agent evaluation should audit both how collective decisions emerge and what effects they produce.**


## Publications

### SocialAgent · NeurIPS 2026

SocialAgent: Second Workshop on Large Language Models for Social Reasoning and Simulation

[PDF](https://openreview.net/pdf?id=WCfueU8Hiq) · [OpenReview](https://openreview.net/forum?id=WCfueU8Hiq) · [Workshop](https://social-llm-workshop.github.io/) · [BibTeX](#socialagent-bibtex)

### AI4GOOD · NeurIPS 2026

Trustworthy AI for Good (AI4GOOD) Workshop

[PDF](https://openreview.net/pdf?id=aAygX0O2Sv) · [OpenReview](https://openreview.net/forum?id=aAygX0O2Sv) · [Workshop](https://trustworthy-ai-for-good.github.io/) · [BibTeX](#ai4good-bibtex)

### Poster

NeurIPS 2026 · SocialAgent Workshop

*Coming soon.*


## Citation and contact

If you find AGovBench useful in your research, please cite the relevant workshop publication.

<a name="socialagent-bibtex"></a>
<details open>
<summary>SocialAgent · BibTeX</summary>

```bibtex
@inproceedings{singh2026agovbenchSocialAgent,
  title     = {{AGovBench}: A Benchmark for Evaluating Agentic Governance in Consequential Decision Systems},
  author    = {Mithilesh Kumar Singh and Klaus Mueller},
  booktitle = {Second Workshop on Large Language Models for Social Reasoning and Simulation},
  year      = {2026},
  url       = {https://openreview.net/forum?id=WCfueU8Hiq}
}
```

</details>

<a name="ai4good-bibtex"></a>
<details open>
<summary>AI4GOOD · BibTeX</summary>

```bibtex
@inproceedings{singh2026agovbenchAI4GOOD,
  title     = {{AGovBench}: A Benchmark for Evaluating Agentic Governance in Consequential Decision Systems},
  author    = {Mithilesh Kumar Singh and Klaus Mueller},
  booktitle = {Trustworthy AI for Good (AI4GOOD) Workshop @ NeurIPS 2026},
  year      = {2026},
  url       = {https://openreview.net/forum?id=aAygX0O2Sv}
}
```

</details>

**Contact:** Mithilesh Kumar Singh · [mkssingh@cs.stonybrook.edu](mailto:mkssingh@cs.stonybrook.edu)

This initial release includes research materials and selected experimental visualizations. The benchmark implementation, datasets, and episode-level records are not included in this release.
