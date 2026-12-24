# Anchor-heavy reference book

The reference book underweights the anchor sleeve. ANCHOR_W 0.35 -> 1.2
(anchor book, slight extrapolation against the prim book), ANCHOR_MOM
0.2 -> 0.05 (less raw momentum in the anchor book), ANCHOR_GAMMA
12.2 -> 18 (more risk aversion in the anchor QP). In the joint book,
REFERENCE 55 -> 110 and AVERSION 38 -> 18: trust the reference book
more against the forecast, with less standalone risk aversion.

On the 32 public sample paths plus their mirrors (64 paired paths,
check engine): head Sharpe 6.75, candidate 7.07, paired delta +0.313
(SE 0.100, rho 0.981), mean gross 0.624, turnover 1.05x head, delta at
double costs +0.391. Each step (anchor weight up, reference up,
aversion down) was monotone positive on those paths.
