# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Alon–Grabarz–Grytczuk–Więcławska Question 4.11, second question, on an absolute cut overhead for fair flipping sequences

## Original statement

    A bisection of an open necklace assigns every bead to one of two shares. It is fair if both shares contain the same number of beads of each colour. A cut is a gap between consecutive beads assigned to different shares.
    
    A fair flipping sequence starts from a fair bisection and at each step exchanges two beads of the same colour from opposite shares. Each bead changes shares exactly once over the whole sequence, so the final bisection swaps the two initial shares. Write $\operatorname{cut}(N)$ for the least $r$ such that $N$ admits a fair flipping sequence in which each bisection, including the initial and final ones, has at most $r$ cuts.
    
    Does there exist an absolute constant $C\in\mathbb{N}$ such that $\operatorname{cut}(N)\le k+C$ for every open necklace $N$ with $k$ colours, each occurring an even number of times? The same $C$ must work for every $k$, every necklace length and every colour order.

## Source or original work

    Noga Alon, Zuzanna Grabarz, Jarosław Grytczuk and Marta Więcławska, Fair splitting of necklaces with valued beads, arXiv:2612.09956v1 (6 December 2026). Section 4.6, Question 4.11, second question, printed and PDF p. 15. The flipping sequence and the cut parameter are defined in Sections 4.1 and 4.3.

## Definitions and assumptions

    $N$ is a finite, linearly ordered necklace with exactly $k$ colours present. Each colour present has positive even multiplicity. Fairness is imposed on the two shares by bead counts of each colour.
