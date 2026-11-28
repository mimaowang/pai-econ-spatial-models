# Migrant Networks and Endogenous Moving Costs

## Model Family Name

Network Migration / Endogenous Moving Costs (同乡网络与内生迁移成本). Carrington, Detragiache, and Vishwanath (1996) make migration costs depend on previous migrants at the destination. The overlapping sequence of fresh cohorts below is a minimal illustration of that mechanism.

## Canonical Economic Question

Why do migration flows build up along particular routes, even after the earnings advantage of moving begins to shrink?

## When to Use This Model

- Earlier migrants can help people from an origin reach the same destination later.
- The research concerns how migration routes form, persist, or expand to households that initially could not afford to move.
- The model needs a simple distinction between destination earnings and a migration cost that responds to the history of the route.

## Typical Primitives

- There is one origin and one destination. At date $t$, a cohort of $M>0$ origin residents has a one-time choice to move.
- Let $N_t$ be the stock of effective origin-specific contacts at the destination. The common moving cost is $c(N_t)$, with $c'\leq0$. Individuals also have additional cost $\varepsilon$ with cumulative distribution $F$ and density $f$ where differentiable.
- Let $\Delta V_t$ be the present value of the gain from living and working at the destination, before moving costs. It is measured in the same units as the one-time cost.
- Each new migrant adds one contact and a share $\delta\in[0,1]$ of prior contacts leaves or ceases to provide assistance each period.

## Timing

A new cohort observes its corridor's network stock and returns to migration. Individuals decide whether to move. New moves join the contact stock for the next cohort. Carrington and coauthors study intertemporal migration in a richer setting. The one-time choice used here gives a simple feedback calculation.

## Information Structure

Prospective migrants observe the common location benefits and the current network stock. They know their own additional costs. If contacts convey information about uncertain jobs, make the information technology and beliefs explicit.

## Agent Heterogeneity

The additional cost $\varepsilon$ differs across workers. Within a cohort, the workers who move are those whose costs are below the cutoff. Origins can also have different initial networks, and destinations can offer different payoffs.

## Choice Variables

Each worker chooses whether to move. With several destinations, the person chooses the best net payoff among all routes and staying. The effective stock is a state for the next period.

## Constraints

A migrant chooses to move when $\Delta V_t-c(N_t)-\varepsilon\geq 0$. The per-period migrant flow cannot exceed the cohort size. Stock depreciation and subsequent inflows determine the effective stock.

## Equilibrium Concept or Solution Concept

With exogenous destination returns and one-time choices, the path follows individually optimal decisions and the following law of motion:

$$
m_t=M F\bigl(\Delta V_t-c(N_t)\bigr),\qquad
N_{t+1}=(1-\delta)N_t+m_t .
$$

For constant $\Delta V$ and $0<\delta\leq1$, any finite steady state satisfies $\delta N=M F(\Delta V-c(N))$. If wages depend on migration, solve for them in the origin and destination along with the flows.

## Main Mechanism

A migrant can share information, offer temporary accommodation, or help a contact reach employers. That assistance reduces the cost faced by the next cohort. A flow of migration can sustain itself for a time after the cause of the initial flow has weakened.

## Common Propositions

- For fixed $\Delta V_t$ and a smooth positive density at the cutoff, the slope of flow with respect to the stock is $-M f(\Delta V_t-c(N_t))c'(N_t)\geq0$.
- A positive contact stock can generate different flows in two otherwise identical corridors. In the one-destination illustration, later cohorts can have higher migration flows even as $\Delta V_t$ falls if moving costs fall by more.
- Multiple steady states require additional conditions on the strength and shape of the feedback. In this illustration, an interior differentiable steady state is locally attracting when $-M f(\Delta V-c(N))c'(N)<\delta$.

## Comparative Statics Usually Available

Increase the initial stock or temporarily lower the cost on one route and trace migration across cohorts. The persistence depends on depreciation and the response of flows to contacts. A one-unit increase in the present value of destination income shifts the cutoff by the same amount as a one-unit fall in the common moving cost. To distinguish those shocks empirically, use variation that identifies each channel.

## Welfare Implications

A worker deciding whether to move considers their own cost and returns. Future migrants can benefit through the effect of that decision on network size. In an application with shared housing or congested labor markets, include the costs one migrant can impose on other migrants and residents.

## Common Modeling Pitfalls

- The relevant stock links an origin to a particular destination. Total destination population is a weak proxy when the assistance is origin-specific.
- Historical flows can predict new flows because of persistent destinations and wage differences. Isolate the network channel before interpreting that prediction causally.
- An effective contact stock can decay even if people do not physically move back. An observed stock of residents and a stock of accessible contacts may require different measures.
- Persistent differences in flows, multiple steady states, and permanent effects of a short intervention are distinct claims with distinct conditions.

## How to Extend the Model

- Give migrants several destinations with destination-specific contacts, travel costs, and wage schedules.
- Let the network affect a specified component of the moving cost, such as the cost of obtaining housing or making the first trip.
- Introduce cash constraints separately from expected costs if families can know a move is profitable while lacking the resources to finance it.

## Example Research Questions This Model Can Support

- Why do otherwise similar origin counties send workers to different destination cities?
- Does a new train connection deepen an established migration corridor or create a new one?
- Can short-term accommodation by earlier migrants change which families can afford to move?

## Closely Related Model Families

[Discrete choice](https://github.com/maxwell2732/pAI-Econ-claude/blob/e34c14b8b0e40c119c39671690e27897577eb5fe/model_library/discrete-choice-random-utility.md) provides a framework for several destinations with heterogeneous tastes. [Harris–Todaro](harris-todaro-rural-urban-migration.md) supplies a separate mechanism in which the population of job seekers affects destination job chances. [Migration and risk sharing](household-migration-risk-sharing.md) emphasizes the cost of losing support from the origin.

## When This Model Is Not Appropriate

Use a forecast or destination-choice model with exogenous costs when the composition of earlier migrants has no plausible effect on later migration. Use a risk-sharing model when the primary role of the network is insurance.

## Key References

- Carrington, William J., Enrica Detragiache, and Tara Vishwanath (1996). “Migration with Endogenous Moving Costs.” American Economic Review, 86(4), 909–930. The published abstract describes declining moving costs with the size of an established migrant community and relates the resulting dynamics to the Great Migration in the United States. [Journal record](https://www.jstor.org/stable/2118311) · [Published abstract](https://econpapers.repec.org/article/aeaaecrev/v_3a86_3ay_3a1996_3ai_3a4_3ap_3a909-30.htm)
- McKenzie, David, and Hillel Rapoport (2007). “Network Effects and the Dynamics of Migration and Inequality: Theory and Evidence from Mexico.” Journal of Development Economics, 84(1), 1–24. The introduction and Section 2 connect prior migration, moving costs, and household wealth. [Article](https://doi.org/10.1016/j.jdeveco.2006.11.003)
- Kinnan, Cynthia, Shing-Yi Wang, and Yongxiang Wang (2018). “Access to Migration for Rural Households.” AEJ: Applied Economics, 10(4), 79–119. Uses connections created by China's sent-down youth program to study access to later internal migration. [Empirical application](https://doi.org/10.1257/app.20160395)
