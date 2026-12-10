# DESeq2: raw and shrunk log2 fold changes versus effect size

How do DESeq2's raw log2 fold change (LFC), its shrunk versions (`apeglm`, `ashr`) and a standardized effect size

$$d = \text{LFC} \,\big/\, \big(\sqrt{1/\mu + \alpha}\,/\ln 2\big)$$

differ, and which comes closest to the truth? One notebook answers this on simulated counts, where the true values are known.

- [`workflow/98_notebooks/00_lfc_vs_effsize.qmd`](workflow/98_notebooks/00_lfc_vs_effsize.qmd) ([rendered HTML](workflow/98_notebooks/00_lfc_vs_effsize.html), download to view)

## In short, for this simulation

- Shrinkage mainly changes low-count genes, and brings their LFCs closer to the truth.
- LFC and *d* answer different questions: how large a change is, versus how large it is relative to the noise between samples.
- With two equal groups, *d* computed from DESeq2 estimates is nearly the Wald statistic divided by √(N/2).

The results come from one simulated dataset per sample size, with normally distributed true LFCs. An appendix looks at p-value calibration when nothing changes (DESeq2, t-test, negative binomial regression).

## Requirements

R with `DESeq2`, `apeglm`, `ashr`, `dplyr`, `tidyr`, `ggplot2`, `knitr` and `MASS`; Quarto to render. No data files are needed. The render takes several minutes.

```bash
quarto render workflow/98_notebooks/00_lfc_vs_effsize.qmd
```

Drafted with AI assistance.

## License

MIT — see [`LICENSE`](./LICENSE).
