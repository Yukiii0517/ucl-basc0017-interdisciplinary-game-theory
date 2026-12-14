# BASC0017 – Coursework 2: Sleep vs Leisure as a Bargaining Game

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Yukiii0517/BASC0017/blob/main/BASC0017_CW2.ipynb)

This repository holds the code and figures for Coursework 2 of the UCL module BASC0017.

## The question

Many people say they don't get enough sleep because they don't have enough time. But a typical full-time worker in the UK still has about 12 hours of free time each day, which is more than the recommended 7–9 hours of sleep. So **are people really short of time, or do they choose to sleep less?**

The essay models this as a conflict between two "selves":

- **Current Self (CS)**: wants leisure now (Netflix, TikTok, socialising).
- **Future Self (FS)**: wants sleep, for tomorrow's productivity and well-being.

The two selves split a fixed amount of free time in an **infinite-horizon alternating-offers (Rubinstein) bargaining game**. In each period one self proposes a split and the other self accepts or rejects it.

## Model

- $x$ = share of time given to **leisure** (CS) and $1 - x$ = share given to **sleep** (FS)
- $\delta_{CS}$ and $\delta_{FS}$ = the discount factors of each self (how patient they are)
- Payoffs: $\delta_{CS}^{\,t}\, u(x)$ for CS and $\delta_{FS}^{\,t}\, u(1 - x)$ for FS

In the stationary subgame perfect Nash equilibrium (SPNE), the first offer is accepted straight away. The notebook plots the case where **CS is the proposer**, under two utility functions.

**Linear utility**, $u(x) = x$

$$
\text{Leisure (CS)} = \frac{1 - \delta_{FS}}{1 - \delta_{FS}\,\delta_{CS}}
\qquad
\text{Sleep (FS)} = \frac{\delta_{FS}\,(1 - \delta_{CS})}{1 - \delta_{FS}\,\delta_{CS}}
$$

**Diminishing utility**, $u(x) = \sqrt{x}$

$$
\text{Leisure (CS)} = \frac{1 - \delta_{FS}^{2}}{1 - \delta_{FS}^{2}\,\delta_{CS}^{2}}
\qquad
\text{Sleep (FS)} = \frac{\delta_{FS}^{2}\,(1 - \delta_{CS}^{2})}{1 - \delta_{FS}^{2}\,\delta_{CS}^{2}}
$$

## Figures

| Figure | What it shows |
|---|---|
| **Figure 1** – CS vs FS shares under linear vs diminishing utility | A 3D surface plot of all four shares as $\delta_{CS}$ and $\delta_{FS}$ each vary from 0.01 to 0.99. |
| **Figure 2** – Cross-section of CS and FS shares | A 2D slice of Figure 1, with $\delta_{FS}$ fixed at 0.7 and 0.9. Dashed lines show linear utility and solid lines show diminishing utility. |

**Main result:** with diminishing utility, CS gets a larger share and FS gets a smaller one (red above blue, purple below green). As time becomes worth less at the margin, FS cares less about losing some of it, so CS can take more.

Note: in the notebook, the code for Figure 2 appears before the code for Figure 1.

## Key takeaways from the essay

1. **Present bias**: CS discounts the future more heavily than FS, so $\delta_{CS} < \delta_{FS}$.
2. **Proposer advantage**: in in-the-moment choices such as "one more episode?", CS (linked to the limbic system) makes the offer, so leisure wins and sleep loses.
3. **How to fix it**: commit to rules made in advance, such as a fixed bedtime or planned leisure time. This lets FS (linked to the prefrontal cortex) be the proposer more often.

## Repository structure

```
BASC0017/
├── BASC0017_CW2.ipynb   # Notebook that produces Figures 1 and 2
└── README.md
```

## How to run

**Option 1 – Google Colab (easiest)**
Click the **Open in Colab** badge at the top of this page, then choose *Runtime → Run all*.

**Option 2 – On your own computer**

```bash
git clone https://github.com/Yukiii0517/BASC0017.git
cd BASC0017
pip install numpy matplotlib jupyter
jupyter notebook BASC0017_CW2.ipynb
```

## Requirements

- Python 3
- NumPy
- Matplotlib

## Author

Yuki Jiang, University College London
