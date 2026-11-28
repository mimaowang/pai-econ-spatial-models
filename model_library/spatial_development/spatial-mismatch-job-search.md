# Spatial Mismatch and Job Search

## Model Family Name

Spatial Mismatch / Residential Location and Job Search (就业机会的空间错配与求职搜寻). Kain (1968) formulates the empirical problem. Coulson, Laing, and Wang (2001) and Smith and Zenou (2003) build spatial search models. The two-state equations below are a fixed-residence illustration of their class of mechanisms.

## Canonical Economic Question

How does the location of a worker's home change the cost of looking for work and the probability of finding a job?

## When to Use This Model

- Travel to interviews or vacancy information is costly, or employers and job seekers occupy different parts of a city.
- Housing is cheaper far from jobs. The resulting trade-off may matter for unemployment duration or job access.
- The research distinguishes the cost of job search before employment from commuting costs after employment.

## Typical Primitives

- At residence $d$, a worker pays housing rent $r(d)$ in both employment states. An unemployed worker receives flow income $b$. An employed worker receives $w$ and pays flow commuting cost $t(d)$.
- Job contacts arrive at rate $s\lambda(d)$, where $s\geq0$ is search effort and $\lambda(d)>0$ is contact efficiency. Search costs $k(s,d)$. Jobs end at separation rate $\delta>0$.
- Let $\rho>0$ be the discount rate. In the illustration the wage is known, offers are homogeneous, and an employed worker's location stays fixed. Work with parameters under which an acceptable job yields positive surplus.

## Timing

An unemployed worker chooses search intensity, pays the search cost, and receives offers. Employment continues until separation, after which the worker resumes search. With endogenous residential location, specify when workers can move and whether a rental contract survives a job transition. Smith and Zenou jointly solve the job-search and residential land markets.

## Information Structure

Workers know the local search technology, offer wage, and costs. They do not know when the next offer or separation will arrive. Offer heterogeneity and learning can be added if the application requires them.

## Agent Heterogeneity

Workers at different addresses face different travel costs or job contact rates. An extension can change transport access, cash constraints, or the distribution of jobs across different occupations.

## Choice Variables

Unemployed workers choose effort $s$ and accept an available offer if employed value exceeds unemployed value. In a residential extension, households also choose a location and housing quantity.

## Constraints

The quasilinear example values net income and assumes workers can meet rent and search payments in each state. To study liquidity constraints, put a cash budget at the time of travel and track the resources available to the worker. For fixed populations at each address, stationarity balances the inflow to unemployment against exits as jobs are found.

## Equilibrium Concept or Solution Concept

Let $U(d)$ and $W(d)$ be the values of unemployment and employment for a worker at $d$. In the fixed-residence example with wage $w$ and accepted offers,

$$
\rho U=b-r(d)+\max_{s\geq0}\lbrace s\lambda(d)(W-U)-k(s,d)\rbrace,
\qquad
\rho W=w-r(d)-t(d)+\delta(U-W).
$$

At an interior search choice, $k_s(s,d)=\lambda(d)(W-U)$. If the labor force at $d$ is fixed and local rates are stationary, its unemployment share is

$$
u(d)=\frac{\delta}{\delta+s(d)\lambda(d)}.
$$

With housing choice, clear the land or housing market and specify state-specific bids or moving rules. With endogenous vacancies, add firm entry or recruiting behavior and solve for matching rates.

## Main Mechanism

A distant address can raise the cost of each search trip or lower the rate of productive contacts. Workers then weigh cheaper housing against lower access to jobs. The rent paid in both states has the same additive effect on each value in the fixed-residence quasilinear illustration. To make rent affect the ability to search at a given address, add the actual liquidity or consumption channel.

## Common Propositions

- In the fixed-residence example, take $k(s,d)=c(s)+a(d)s$ with $c''>0$, fixed contact efficiency, and an interior solution. Define $z=\lambda(W-U)-a(d)=c'(s)$. Subtracting the value equations gives $(\rho+\delta)(z+a(d))/\lambda+\max_s\lbrace zs-c(s)\rbrace=w-b-t(d)$. At given commute cost, increasing the cost per unit of search lowers $z$ and therefore effort. This result accounts for the endogenous change in the surplus from employment.
- With a fixed separation rate, a fall in the accepted-offer arrival rate raises stationary unemployment at a fixed residence.
- A city can exhibit spatial mismatch even if households voluntarily choose a cheaper address. In equilibrium, location decisions depend on the entire income and cost comparison.

## Comparative Statics Usually Available

Compare a search-travel subsidy with a reduction in the cost of ordinary commuting. One changes the marginal cost of finding a job, and the other changes the value of holding it. If addresses and firms relocate, solve again for rents, vacancy locations, and who occupies each neighborhood.

## Welfare Implications

Value both the improvement in job-finding opportunities and any rise in local rent. With matching congestion or a vacancy response, account for how one worker's search affects others and how firms respond. Comparative statics of observed unemployment need not give the welfare effect.

## Common Modeling Pitfalls

- Observed residential distance can be a result of employment and income. Separate selection into a location from the effect of that location on the job search process.
- A destination can be hard to reach for interviews even if it would be cheap to commute there once hired, for example when interviews require trips at particular times.
- The two-state flow equation requires fixed residence and closed local worker flows. Movers and labor-force exits change that accounting.

## How to Extend the Model

- Let unemployed people allocate search across multiple employment centers, or distinguish public transport fares from travel time.
- Introduce budgeting or savings to study whether a temporary subsidy lets a worker keep searching after cash would otherwise run low.
- Add entry into the city before choosing residence if both rural-to-urban migration and within-city search are outcomes.

## Example Research Questions This Model Can Support

- Does a bus route from an outlying neighborhood let job seekers contact more employers?
- Can a peripheral relocation program increase unemployment duration by raising the cost of visiting employers?
- Does subsidizing interviews have a different effect from subsidizing ordinary commuting?

## Closely Related Model Families

[Sequential search](https://github.com/maxwell2732/pAI-Econ-claude/blob/e34c14b8b0e40c119c39671690e27897577eb5fe/model_library/search-models.md) supplies wage-offer and acceptance decisions. [Harris–Todaro](harris-todaro-rural-urban-migration.md) links migration to destination job chances. [AMM](../urban_and_regional/alonso-muth-mills-monocentric-city.md) supplies residential bid rents near a given employment center.

## When This Model Is Not Appropriate

Use a commuting and bid-rent model when every worker already holds a job and the question is only where to live. Use a matching or discrimination model when employer screening is the main obstacle and travel is secondary.

## Key References

- Kain, John F. (1968). “Housing Segregation, Negro Employment, and Metropolitan Decentralization.” Quarterly Journal of Economics, 82(2), 175–197. [Original spatial mismatch study](https://doi.org/10.2307/1885893)
- Coulson, N. Edward, Derek Laing, and Ping Wang (2001). “Spatial Mismatch in Search Equilibrium.” Journal of Labor Economics, 19(4), 949–972. [Search equilibrium model](https://doi.org/10.1086/322824)
- Smith, Tony E., and Yves Zenou (2003). “Spatial Mismatch, Search Effort, and Urban Spatial Structure.” Journal of Urban Economics, 54(1), 129–156. Section 2 jointly specifies the job and land markets. Sections 3 and 4 analyze effort and city configurations. [Article](https://www.sciencedirect.com/science/article/pii/S0094119003000408) · [Author manuscript](https://www.seas.upenn.edu/~tesmith/JUE2003.pdf)
- Franklin, Simon (2018). “Location, Search Costs and Youth Unemployment: Experimental Evidence from Transport Subsidies.” Economic Journal, 128(614), 2353–2379. The Ethiopian experiment and its own dynamic search model provide an application of the search-cost channel. [Article](https://doi.org/10.1111/ecoj.12509) · [Author working paper](https://www.theigc.org/sites/default/files/2015/04/FranklinLocationSearchCosts.pdf)
