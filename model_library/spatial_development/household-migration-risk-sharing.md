# Household Migration and Village Risk Sharing

## Model Family Name

Household Migration as Risk Diversification / Limited-Commitment Village Insurance (家庭迁移与村庄风险分担). Stark and Levhari (1982) study migration as a way for a family to diversify income. Ligon, Thomas, and Worrall (2002) formalize village insurance under limited commitment. Simple formulations of the two mechanisms are given below. Morten (2019) makes temporary migration part of the risk-sharing arrangement.

## Canonical Economic Question

When does sending a family member to work elsewhere diversify household income, and when do insurance arrangements at home reduce or change the incentive to leave?

## When to Use This Model

- Income shocks in different locations are imperfectly correlated.
- Migration is temporary or only some household members move.
- Village transfers or insurance depend on whether and how members participate, so a migration policy can change both mobility and risk sharing.

## Typical Primitives

- The household values pooled consumption through increasing and risk-averse utility $u$. At least one member stays in the origin. Another member can also stay or take a job at a destination.
- In the illustrative one-period version, $Y_1^R$ is rural income earned by the member who stays. $Y_2^R$ and $Y_2^U$ are income available to the second member in the rural or urban location, respectively. The move has resource cost $k$.
- For village insurance, multiple households face idiosyncratic and aggregate income shocks over time. They can transfer resources and can walk away from the arrangement. The discount factor is $\beta\in(0,1)$.
- Pay attention to which resources, migration opportunities, and transfer claims remain available after breaking the agreement.

## Timing

In the one-period diversification illustration, the household assigns members to locations before earnings shocks are known. In Ligon, Thomas, and Worrall, transfers must remain acceptable after shocks are realized. In Morten's joint model, households first observe village endowments, then choose temporary migration, then observe migration income and make transfers. For a new application, locate the migration decision and the option to leave the arrangement at their actual points in this sequence.

## Information Structure

The household knows its opportunities and the distribution of earnings by location. The village illustration assumes income realizations relevant for transfers are observable to participants. If migration income is private, add reporting incentives to the participation conditions.

## Agent Heterogeneity

Families can differ in income risk, transfer claims, ability to migrate, or gains from insurance. Locations can differ in the level and correlation of shocks. Permanent migration can change access to village insurance in a different way from temporary migration.

## Choice Variables

Households choose whether to send a migrant. Under risk sharing, the arrangement specifies consumption and transfers given the history of shocks and migration choices. Household members can elect to leave that arrangement whenever the participation decision is available.

## Constraints

In the one-period, pooled-income illustration, compare

$$
\mathbb E[u(Y_1^R+Y_2^U-k)]
\quad\text{and}\quad
\mathbb E[u(Y_1^R+Y_2^R)].
$$

For the village illustration, let $h$ be the current public history at the transfer stage and $y_i(h)$ the resources available to household $i$, net of any costs already paid. Resource feasibility requires $\sum_i c_i(h)\leq\sum_i y_i(h)$. Participation after the current shock requires

$$
u_i(c_i(h))+\beta\,\mathbb E[V_i(h')\mid h]\geq V_i^{\mathrm{out}}(h)
$$

for each household at each feasible history. The continuation values use the same timing and units as the outside value. In a pure autarky punishment, the household consumes its own resources outside the arrangement and chooses any migration options still available to it.

## Equilibrium Concept or Solution Concept

The one-period household chooses the location assignment with greater expected utility. With full commitment, a feasible risk-sharing allocation maximizes a weighted sum of expected utilities. At an interior sharing solution, the weighted marginal utilities of consumption are equal within each state with fixed Pareto weights. Under limited commitment, characterize an efficient allocation subject to the state-by-state participation constraints. The set of feasible transfers can depend on history.

## Main Mechanism

Working in two places can reduce the chance that all earnings fall at the same time. At equal mean net income and given marginal variances, a lower covariance reduces the variance of household income. Risk-averse families gain from a mean-preserving reduction in risk. Village insurance can supply similar protection. Migration can also change a household's outside option and thus the terms on which it will share risk.

## Common Propositions

- A family may prefer migration with a lower expected net return when it yields a sufficiently less risky household income distribution. A variance comparison alone ranks utility only with additional restrictions on distributions or preferences.
- When the full-commitment allocation satisfies every participation constraint, households achieve the full-insurance benchmark against idiosyncratic shocks. When constraints bind, consumption can react to household-specific shocks as the enforceable transfer changes.
- Giving households a better outside option through migration can weaken some transfers. It can also change the value created by sharing risk inside the village. The overall effect on participation and transfers depends on the model and policy.

## Comparative Statics Usually Available

Vary the covariance of origin and destination earnings, migration costs, insurance outside the village, or the ability of migrants to remain insured at home. Compare shocks at fixed history and initial promises when the arrangement has memory.

## Welfare Implications

Evaluate changes in expected consumption utility, moving costs, and enforceable transfers together. A fall in observed transfers can reflect reduced need for insurance or reduced ability to insure. Those cases have different welfare interpretations.

## Common Modeling Pitfalls

- Temporary work in town and permanent relocation can imply different claims on village mutual assistance.
- Consumption risk depends on the joint distribution of earnings across locations. Average wage gaps alone leave this mechanism unspecified.
- Distinguish payments between members of one household from transfers between different households. Both can respond to migration, through different constraints.
- At a participation decision after a shock, compare values conditional on the realized information. An unconditional participation condition does not impose the same incentives.

## How to Extend the Model

- Let seasonal earnings and migration opportunities determine which member leaves and when.
- Change formal insurance outside the village to study the loss of protection suffered by someone who leaves the informal network.
- Add a rural job or safety-net program and allow households to adjust both migration and transfers.

## Example Research Questions This Model Can Support

- Do households send members farther away when nearby earnings are strongly exposed to the same weather shocks?
- Does access to formal insurance increase migration among workers who otherwise rely on village transfers?
- Does a rural public employment program change who migrates and the insurance still available to those who stay?

## Closely Related Model Families

[Migrant networks](migrant-networks-endogenous-moving-costs.md) focuses on help at a destination that reduces moving costs. [Farm households](farm-household-land-and-migration.md) introduces production and land-tenure costs of leaving. [Harris–Todaro](harris-todaro-rural-urban-migration.md) gives an expected-wage baseline with rationed jobs.

## When This Model Is Not Appropriate

Use an individual location model when earnings are certain and the setting offers no consequential family or village insurance. Use a tenure and production model when keeping productive assets is the primary cost of moving.

## Key References

- Stark, Oded, and David Levhari (1982). “On Migration and Risk in LDCs.” Economic Development and Cultural Change, 31(1), 191–196. The article makes income risk and the family allocation of workers part of the migration decision. [Journal article](https://doi.org/10.1086/451312) · [Authors' abstract at Tel Aviv University](https://cris.tau.ac.il/en/publications/on-migration-and-risk-in-ldcs/)
- Townsend, Robert M. (1994). “Risk and Insurance in Village India.” Econometrica, 62(3), 539–591. A full-insurance benchmark and tests of village consumption risk. [Article](https://doi.org/10.2307/2951659)
- Ligon, Ethan, Jonathan P. Thomas, and Tim Worrall (2002). “Informal Insurance Arrangements with Limited Commitment: Theory and Evidence from Village Economies.” Review of Economic Studies, 69(1), 209–244. Sections 2–3 define the outside option and history-dependent enforceable arrangements. [Article](https://doi.org/10.1111/1467-937X.00204) · [Full text](https://pages.nyu.edu/debraj/Courses/Readings/LigonThomasWorrallRES.pdf)
- Munshi, Kaivan, and Mark Rosenzweig (2016). “Networks and Misallocation: Insurance, Migration, and the Rural-Urban Wage Gap.” American Economic Review, 106(1), 46–98. Studies how the value of staying in a rural insurance network affects mobility. [Article](https://doi.org/10.1257/aer.20131365)
- Morten, Melanie (2019). “Temporary Migration and Endogenous Risk Sharing in Village India.” Journal of Political Economy, 127(1), 1–46. The joint model separates the timing of rural endowments, migration, urban income, and transfers. [Article](https://doi.org/10.1086/700763) · [Author manuscript, Section 2](https://web.stanford.edu/~memorten/ewExternalFiles/Morten_IndiaMig.pdf)
