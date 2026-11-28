# Tiebout Sorting and Local Public Goods

## Model Family Name

Tiebout Local Public Goods / Residential Sorting across Jurisdictions (地方公共品与居民择居). The original source describes choice among local tax and expenditure bundles. The two-community housing market below is a simplified implementation of the sorting tradition formalized by Epple and Sieg.

## Canonical Economic Question

Who chooses to live in each jurisdiction when households value local public services differently and must pay the corresponding housing costs and taxes?

## When to Use This Model

- The policy varies at the level of a municipality, school district, or other residential jurisdiction.
- The outcomes include neighborhood composition, housing prices, or who gains access to local public services.
- Residential sorting can change the population exposed to the policy.

## Typical Primitives

- Tiebout (1956) describes informed and mobile residents choosing among many communities, with local fiscal bundles, no intercommunity spillovers, and a cost-minimizing size for each community. Local governments below that size seek residents, while those above it seek a smaller population.
- For a two-jurisdiction version let $j\in\lbrace A,B\rbrace$ have public service level $g_j$ and lump-sum tax $\tau_j$. Each household occupies one dwelling at rental price $p_j$. Let $S_j(p_j)$ be the quantity of housing supplied.
- A household of income $y$ and taste $\theta\geq0$ chooses $j$ to maximize $y-p_j-\tau_j+\theta g_j$. Take incomes high enough for the relevant choices to be feasible. Let $F$ be the distribution of tastes. The quasilinear version sorts by taste, taking income and affordability as given.

## Timing

Give households the two fiscal bundles and let rents adjust as households sort. Fiscal policy is given in this version. If voting or tax-base feedback is the research question, add a policy choice stage and a government budget before solving the joint equilibrium.

## Information Structure

Households observe local taxes, services, and rents and know their tastes. Realized composition affects utility only if the application explicitly includes preferences over peers.

## Agent Heterogeneity

Differences in $\theta$ sort residents by valuation of services. Empirical models can allow income differences to alter the demand for public services and housing, and use single-crossing conditions to characterize the direction of sorting.

## Choice Variables

Each household chooses one community. In a version with variable dwelling size, it also chooses housing quantity. Housing suppliers in each jurisdiction respond to the local rental price.

## Constraints

Each household can live in one community and must afford housing and taxes there. Housing market clearing requires $S_j(p_j)=N\Pr(j)$ in the one-dwelling formulation with $N$ households. If bundles are set endogenously from local revenues, a lump-sum financing rule would require $N_j\tau_j=C_j(g_j,N_j)$, where $C_j$ is the cost of providing the specified service. Use the actual tax base in models of property taxes.

## Equilibrium Concept or Solution Concept

A residential sorting equilibrium consists of rents and households' location choices such that each household chooses its preferred affordable bundle and both housing markets clear. With $g_B>g_A$, fixed rents and taxes, and all relevant choices affordable, households select $B$ when

$$
\theta\geq\theta^{\ast},\qquad
\theta^{\ast}=\frac{p_B+\tau_B-p_A-\tau_A}{g_B-g_A}.
$$

For continuously distributed tastes, $\Pr(B)=1-F(\theta^*)$ with the usual tail values at the support boundaries. With fixed supplies of both housing types and full occupancy, quantities determine the cutoff and the indifference condition determines the rent difference. An outside option or a supply condition can anchor absolute rent levels when the analysis requires them.

## Main Mechanism

Moving changes the bundle of public services and taxes a household consumes. High valuations for a local service increase willingness to pay for housing in the jurisdiction that supplies it. Changes in rents then affect who can afford to move and how many households change jurisdictions.

## Common Propositions

- The cutoff sorts households with high $\theta$ into the high-service jurisdiction. The result follows directly from the utility difference in the two-community version.
- At given taxes and rents, improving services in $B$ weakly increases demand for its housing. With both stocks fixed, all units occupied, and the same one-dimensional taste ordering, the sorting cutoff stays fixed and the rent difference adjusts. In a richer model, a change in which households value the bundle most can change composition even at fixed stock.
- A fiscal reform can affect local outcomes by changing who lives in the jurisdiction, even with the original residents' preferences held fixed.

## Comparative Statics Usually Available

Differentiate the choice threshold with fixed prices for a direct demand effect. Solve both housing markets again to obtain the price and composition responses. If the fiscal bundle itself depends on population, include that relationship in the comparison.

## Welfare Implications

Evaluate households' chosen net utilities, local service costs, and ownership of housing claims. Tiebout's efficiency analogy depends on the availability of suitable jurisdictions, mobility, and local service costs. Spillovers, excluded households, congestion, or restricted building change that comparison.

## Common Modeling Pitfalls

- Treat housing rents and local taxes consistently. A quoted gross housing payment can already include part of a tax charge.
- Changes in school quality can be correlated with changes in who enters a district. A model that takes school quality as exogenous needs a design or a source of variation that isolates it.
- A sorting model with fixed service bundles cannot answer how voting changes those bundles without a policy rule.
- A single-crossing example with service tastes does not by itself yield sorting by income.

## How to Extend the Model

- Give jurisdictions different housing supply elasticities or school admission boundaries.
- Add income variation and ordinary housing demand to characterize who sorts into which town. Use a voting model when tax rates and expenditures depend on resident preferences.
- Add a moving cost and define the current home as a state when studying responses to short-run school or tax changes.

## Example Research Questions This Model Can Support

- Does a school improvement bring in families with different incomes, and does new housing supply broaden access?
- Can residents capture the benefits of a public service improvement when rents adjust?
- How does local tax competition change the distribution of public services across municipalities?

## Closely Related Model Families

[Discrete choice](https://github.com/maxwell2732/pAI-Econ-claude/blob/e34c14b8b0e40c119c39671690e27897577eb5fe/model_library/discrete-choice-random-utility.md) allows flexible residential tastes and several alternatives. [Hedonic pricing](rosen-hedonic-prices.md) studies the implicit price of attributes. [Rosen–Roback](rosen-roback-spatial-equilibrium.md) adds intercity wage and firm-side land price responses.

## When This Model Is Not Appropriate

For questions driven by commuting to a given workplace, begin with AMM. For questions about governing a fixed community whose residents cannot move, use an explicit collective-choice model.

## Key References

- Tiebout, Charles M. (1956). “A Pure Theory of Local Expenditures.” Journal of Political Economy, 64(5), 416–424. The assumptions and sorting argument are on pp. 419–422. [Article](https://doi.org/10.1086/257839) · [Full text](https://gabriel-zucman.eu/files/teaching/Tiebout56.pdf)
- Epple, Dennis, and Holger Sieg (1999). “Estimating Equilibrium Models of Local Jurisdictions.” Journal of Political Economy, 107(4), 645–681. A formal equilibrium treatment and evidence on sorting across communities. [Article](https://doi.org/10.1086/250074)
- Bayer, Patrick, Fernando Ferreira, and Robert McMillan (2007). “A Unified Framework for Measuring Preferences for Schools and Neighborhoods.” Journal of Political Economy, 115(4), 588–638. An application of residential sorting that combines heterogeneous discrete choice with school attendance boundaries. [Article](https://doi.org/10.1086/522381) · [Full text](https://matthewturner.org/ec1410/readings/Bayer_Ferreira_Mcmillan_JPE_2007.pdf)
