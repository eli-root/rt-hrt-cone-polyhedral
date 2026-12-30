# Is the vacuum HRT cone polyhedral? One inequality could settle it

Eli Root, December 30, 2026\
We reduce the question to one linear inequality on one face of the five-region cone. If vacuum HRT entropies obey it there, the vacuum HRT cone is not polyhedral, so no finite list of linear inequalities is enough ([one-page argument](HRT-Cone_Smaller-Test_2026-12-30_v5.pdf)).

**Why it matters.** For static (RT) states and a fixed number of regions, finitely many linear inequalities describe all allowed entropies: the RT entropy cone is polyhedral (Bao et al. 2015). Whether that survives when space moves is open.

**The inequality.** Take regions A, B, C, D, E and the rest, O, and subtract all pairwise mutual informations from the entropies. On the face of the closed cone where\
S(A)+S(B)+S(C)+S(D)−S(ABCD), I(B:C|E), I(A:D|CE) and I(A:D|BCE) all vanish, is I(A:D|E) ≤ I(A:D|BE)?

**The idea.** A cone with finitely many generators that obeys the inequality on this face would also obey a nearby version of it everywhere, with one finite constant. Arhan Canli's thin lenses ([inequality map](https://github.com/arhancanli/quantavane-hrt-inequality-map), Theorem 5) violate that for every constant. This type of argument goes back to Matúš ([Kaced and Romashchenko](https://arxiv.org/abs/1207.5742), Section VI).

**How it relates to Canli's bound.** Canli [proved a curved bound](https://github.com/arhancanli/quantavane-entropy-cone-curved-boundary) for static states and thin lenses, and asks whether it holds for all regions. A version of that bound for all regions would imply our inequality, which asks for less.

**What is open.** Whether vacuum entropies obey the inequality. Monogamy of mutual information leaves 11 extreme rays on this face, and exactly one breaks it. If vacuum geometry gets close enough to that ray, this route closes and the question stays open.

**What it rests on.** Canli's Theorem 5, which is in a preprint.

**AI usage.** The AI system Codex found the reduction, and Claude cross-checked it. The author guided the work and takes responsibility for the content. Not peer reviewed.

**Related.**

- [HRT breaks an RT inequality in AdS₄](https://github.com/eli-root/rt-hrt-4d-counterexample): shows that the HRT and RT cones differ, which is why this question is open.
- [HRT obeys the cyclic RT inequalities in two settings](https://github.com/eli-root/rt-hrt-cyclic-inequality): shows that another five-region RT inequality survives there.
