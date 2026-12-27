# Risk Allocation in Finite Pools

**First deposited:** December 18, 2026\
**Author:** Zhouding Liu\
**Original manuscript:** [View the initial verified commit](https://github.com/ffxrqyzby954-create/Risk-Allocation-in-Finite-Pools/commit/e385f1f729792995b3d35074124609b0a7f0c4f0)\
**Version history:** Available in the repository's commit history.

[Read the 61-page manuscript (PDF)](./Mao_Jiang%20(2).pdf)

## Conjectures and open problems addressed

The theorem and page numbers below refer to the manuscript linked above. Each entry gives the original question, the result proved in the manuscript, and its scope.

### Mao–Wang–Wang conjecture (2019) on aggregation sets and convex order

**Tiantian Mao, Bin Wang and Ruodu Wang**, [*Sums of Standard Uniform Random Variables*](https://doi.org/10.1017/jpr.2019.52), Journal of Applied Probability 56, 918–936. See the [unnumbered conjecture at the end of the introduction](https://sas.uwaterloo.ca/~wang/papers/2019Mao-Wang-Wang-JAP.pdf#page=3).

**Question.** For sufficiently smooth bounded marginals, does every distribution below the comonotonic sum in convex order become attainable in sufficiently large dimension? The equality Dₙ = Cₙ requires every such target, including nonconstant ones.

**Theorem 5.1, pp. 14–18.** For finitely many integrable types with fixed positive shares, let B be the nonconstant rank-matched weighted mean. Some finite quotas implement every convex-order contraction of B if and only if every sufficiently large set of quotas does. Both conditions are equivalent to η(B) > 0. On each nonconstant rank interval, take the distance of the conditional mean to the nearer endpoint of its range and divide by the width. The infimum of these ratios is η(B).

- For one law F, the necessary pool size is at least 1/η(F), and every n ≥ 2⌈64/η(F)⌉ suffices.
- Theorem 5.2 and Lemma 5.3 localize the cost to one rank interval and reduce the test to targets with at most two values there.
- Section 5.4 gives a smooth density positive throughout the interior for which equality fails at every finite size. It also explains the obstruction from a dominant position when the margins vary without a fixed type structure.

### Bernard–Jiang–Wang Conjecture 6.1 (2014) on gamma and lognormal risks

**Carole Bernard, Xiao Jiang and Ruodu Wang**, [*Risk Aggregation with Dependence Uncertainty*](https://doi.org/10.1016/j.insmatheco.2013.11.005), Insurance: Mathematics and Economics 54, 93–108. See [Conjecture 6.1 in the authors’ version](https://sas.uwaterloo.ca/~wang/papers/2014Bernard-Jiang-Wang-IME.pdf#page=36).

**Question.** Can copies of the same gamma or lognormal risk be coupled to have a constant sum on the critical quantile interval, making the convex-order lower bound sharp?

**Theorem 7.1, p. 22.** For every n ≥ 3, every positive gamma shape and rate, and every nondegenerate lognormal law, the critical interval is uniquely determined and the conditional law on it is n-completely mixable. Combining the middle and tail assignments gives a least sum law in convex order. The case n = 2 uses opposite ranks.

**Heterogeneous risks.** Theorem 8.2, p. 28, treats the pooled bound separately. For n ≥ 3 and a nonidentical list of gamma or lognormal laws, the minimum call price is strictly above the pooled price at every sufficiently high strike. This concerns equality in the bound. The lower bound itself remains valid under its hypotheses.

### Ruodu Wang (2015), Open Problems 11 and 12

Source — [*Current Open Questions in Complete Mixability*](https://doi.org/10.1214/14-PS250), Probability Surveys 12, 13–32, [Sections 2.9 and 2.10](https://sas.uwaterloo.ca/~wang/papers/2015Wang-PS.pdf#page=16).

| Question | Manuscript result |
| --- | --- |
| **Open Problem 11.** When does the aggregation set have a least element in convex order? | Theorems 2.2 and 3.5, pp. 4 and 9, give an attainability criterion and tests using the integrable marginals. Corollary 4.2, p. 12, shows that for identical marginals and n ≥ 3 the smallest support allowing failure has four points. |
| **Open Problem 12.** Can a specified law G be the law of a sum with prescribed marginals? | Theorem 3.2, p. 8, gives necessary and sufficient tests for arbitrary real probability laws. Theorem A.2 gives a dual test. Appendix B distinguishes finite decision for known finite supports from the limits of finitely many distribution-function queries. |

## Open question in this manuscript

**Conjecture 6.3, p. 21, remains open in this version.** It proposes the sharp universal density ratios (n − 1)²/2 for unrestricted densities on a compact interval and n(n − 2) for decreasing densities. Proposition 6.4 gives a reduction to two density levels.

## Keywords

Risk aggregation, dependence uncertainty, aggregation sets, comonotonic sum, convex order, convex-order minimum, Fréchet class, joint mixability, complete mixability, gamma distribution, log-normal distribution, stop-loss insurance, deductible, finite quotas, Mao Wang Wang conjecture, Bernard Jiang Wang Conjecture 6.1, Wang Open Problems 11 and 12.
