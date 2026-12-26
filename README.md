# Optimal Regret for Online Storage Control via Cumulative Policies

Research manuscript by **Kamiar Asgari**.

**[Read the 21-page PDF](output/pdf/arxiv-2609.21262-v2.pdf)** · [Submitted source archive](output/arxiv-2609.21262-v2.zip) · [arXiv record](https://arxiv.org/abs/2609.21262)

**Generative AI disclosure.** I used Astra GPT-6 (OpenAI) throughout this work, except for the core research idea. The model generated most of the mathematical development, derivations, proofs, and manuscript text.

This work studies online control of a scalar storage system with adversarial nonnegative arrivals and convex costs that depend on both storage and allocation. A controller must respect current resource availability before the current arrival and cost are revealed.

The manuscript reparameterizes simplex disturbance-action policies using cumulative allocation fractions. It develops a decay-weighted projected subgradient method and analyzes its regret, memory requirements, and lower bounds. Precise statements depend on the retention coefficient, cost assumptions, feedback model, and comparator class specified in the paper.

## Repository contents

The 21-page arXiv replacement corrects the byline and adds the disclosure on page 1. It keeps the four-phase proof for $T \ge 4$ from v1. The 20-page working draft in the repository root uses a two-phase proof for $T \ge 8$.

| File | Purpose |
| --- | --- |
| [Replacement PDF](output/pdf/arxiv-2609.21262-v2.pdf) | Local build of the submitted source. |
| [Replacement ZIP](output/arxiv-2609.21262-v2.zip) | Source files submitted to arXiv. |
| [Replacement fields](output/arxiv-2609.21262-v2-fields.txt) | Upload guide for the 21-page version. |
| [main.tex](main.tex) | LaTeX entry point for the working draft. |
| [references.bib](references.bib) | Bibliographic sources. |
| [arxiv-submission.zip](arxiv-submission.zip) | Source package for the working draft. |
| [arxiv-upload-fields.txt](arxiv-upload-fields.txt) | Metadata for the working draft. |

## Source preparation

`main.tex` declares its LaTeX dependencies and uses BibTeX with `references.bib` and the `plain` bibliography style. The manuscript source is the reference for theorem assumptions, definitions, and attribution.

## Related work and code

- [Online Dynamic Resource Allocation with State Constraints](https://github.com/kamiaras/online-dynamic-resource-allocation) develops the simplex disturbance-action control setting.
- [Adversarial online control for finite-capacity storage](https://github.com/kamiaras/Adversarial-Online-Control-for-Finite-Capacity-Storage) contains related storage-control algorithms and experiments.

Those repositories are related projects, not a verified implementation or reproduction package for this manuscript's cumulative-policy results. Check the policy parameterization, assumptions, and manuscript version before comparing results.
