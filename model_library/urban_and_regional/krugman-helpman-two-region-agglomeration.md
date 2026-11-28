# Krugman–Helpman Two-Region Agglomeration

## Model Family Name

Two-Region New Economic Geography / Market Access and Local Housing (两地区市场可达性与集聚). Krugman (1991) combines increasing returns, costly trade, and mobile manufacturing labor with immobile agricultural labor. The worked baseline below follows Helpman (1998), Section 2, where fixed local housing is the dispersing force and housing income is portable.

## Canonical Economic Question

When will access to large markets and local varieties draw workers and producers into one region, and when will rising local housing costs limit the concentration?

## When to Use This Model

- Both the location of workers and the scale of local production respond to infrastructure, a border, or a change in market access.
- Differentiated goods, increasing returns at the firm level, and costly shipping are central to the mechanism.
- The relevant adjustment can be studied with two places and a fixed national labor force.

## Typical Primitives

- Regions $i,j\in\lbrace 1,2\rbrace$ have housing supplies $H_i>0$, one tradable industry, and labor $L_i$. Workers live where they work. The national labor force is $\bar L>0$.
- Preferences are Cobb–Douglas over a CES basket of differentiated tradables and local housing, with tradables expenditure share $\mu\in(0,1)$ and variety elasticity $\sigma>1$.
- Each variety requires $f+a q$ units of labor for output $q$, with $f,a>0$. A unit arriving in region $j$ uses $\tau_{ij}\geq1$ units at the factory, with $\tau_{ii}=1$.
- Under Helpman's ownership rule each worker holds the same share of all housing stocks, so the housing dividend stays with a worker who moves. Housing expenditures depend on rent at the place of residence.

## Timing

Given regional endowments and trade costs, solve goods and factor markets for a candidate distribution of workers. Under free migration, occupied locations give the same utility. Treat any adjustment rule used to pick among equilibria as an additional assumption.

## Information Structure

Workers and firms observe prices and transport costs. A firm takes aggregate expenditures and price indices as given under monopolistic competition. Workers compare real consumption opportunities, including local rent.

## Agent Heterogeneity

Workers and manufacturing technologies are identical in the baseline. Housing supplies and market access can differ by region. Plants produce distinct varieties.

## Choice Variables

Workers choose a region and consume manufactures and housing. Firms choose prices, produce to meet demand, and enter under zero profits. The equilibrium includes population, nominal wages, the number of varieties, housing rents, and trade flows.

## Constraints

Let $w_i$ be the wage, $r_i$ the housing rent, $p_i$ the factory price, $n_i$ the mass of varieties, and $E_i$ total expenditure in region $i$. Define $D$ as the per-worker housing dividend. The price index, housing market, and income equations are

$$
P_j=\Big[\sum_i n_i(\tau_{ij}p_i)^{1-\sigma}\Big]^{1/(1-\sigma)},\quad
r_i H_i=(1-\mu)E_i,\quad
E_i=L_i(w_i+D),\quad
D=\frac{1-\mu}{\mu\bar L}\sum_i w_i L_i.
$$

The dividend equation uses national housing clearing and equal ownership. Total labor is $L_1+L_2=\bar L$.

## Equilibrium Concept or Solution Concept

An active plant charges $p_i=\sigma a w_i/(\sigma-1)$. Zero profits imply output $q=(\sigma-1)f/a$, so it uses $\sigma f$ units of labor and $n_i=L_i/(\sigma f)$. For each active region, demand by destination must cover the plant's revenue requirement:

$$
\sigma f w_i=\sum_j \mu E_j
       \left(\frac{\tau_{ij}p_i}{P_j}\right)^{1-\sigma}.
$$

Revenue at destination prices includes payment for the goods that melt in transit. Up to a common normalization, workers' indirect utility is

$$
V_i=\frac{w_i+D}{P_i^\mu r_i^{\,1-\mu}}.
$$

Set $V_1=V_2$ for an interior allocation. Use one nominal normalization and check markets after solving. The equations for active regions assume positive populations and prices. A corner candidate requires a separate entry and migration calculation.

## Main Mechanism

Close access to producers lowers the cost of buying varieties. Close access to customers increases the demand a plant can serve at a given shipping cost. As an area's population expands, demand for its fixed housing rises and rent increases. Its attractiveness depends on both the goods market and the housing market.

## Common Propositions

- In the frictionless-goods benchmark $\tau_{12}=\tau_{21}=1$ with both regions active, the goods price index is common and equal markups with zero profits imply equal wages. Equal portable income then gives equal housing rents, so $L_1/H_1=L_2/H_2$.
- Helpman's symmetric housing example can support asymmetric equilibria even when both regions have the same housing stock. The role of trade costs depends on expenditure shares and substitution between varieties.
- The Krugman (1991) model uses immobile agricultural labor to disperse demand and has a different long-run population condition. The two models can yield different responses to the same fall in trade costs.

## Comparative Statics Usually Available

Compare the distribution of residents and production under alternative trade costs or housing stocks. With symmetric primitives, use the change in the utility gap for a small population shift to assess stability of the symmetric allocation under a stated migration rule.

## Welfare Implications

Measure real consumption opportunities, including housing rents and the value of dividends, and account for the trade cost. Private location decisions change price indices and demand faced by other firms. Equilibrium concentration need not maximize welfare.

## Common Modeling Pitfalls

- The income closure affects goods demand. Redding and Sturm (2008) redistribute housing rents to each city's residents. Their local rule gives $E_i=w_iL_i/\mu$ and gives the worker total income $w_i/\mu$ in the location comparison.
- Define market access using trade costs, destination expenditure, and the price index consistently. Changing the network generally changes all three.
- Distinguish the cost of shipping goods from the cost of moving workers. The baseline uses frictionless labor mobility.
- Fixed local housing provides the dispersing force here. Removing it without an alternative local cost changes the mechanism.

## How to Extend the Model

- Let firms use land together with labor and let production bid against housing, as in Pflüger and Tabuchi (2010).
- Increase trade costs to nearby markets while leaving other routes unchanged. Redding and Sturm use German division and reunification to study changes in access.
- Add mobility costs if the data concern flows between regions and the time it takes them to adjust.

## Example Research Questions This Model Can Support

- Can a new highway make a small region lose industry to a nearby hub?
- Does expanding housing supply allow a region to gain population from better market access?
- How does the use of land in production change the relationship between regional size and market access?

## Closely Related Model Families

[Krugman (1980) new trade theory](https://github.com/maxwell2732/pAI-Econ-claude/blob/e34c14b8b0e40c119c39671690e27897577eb5fe/model_library/new-trade-theory-krugman.md) provides the differentiated-goods and free-entry block. [Rosen–Roback](rosen-roback-spatial-equilibrium.md) emphasizes cross-city wage and rent adjustments without modeling goods-market access. [Dynamic spatial general equilibrium](https://github.com/maxwell2732/pAI-Econ-claude/blob/e34c14b8b0e40c119c39671690e27897577eb5fe/model_library/dynamic-spatial-general-equilibrium.md) adds intertemporal investment and migration.

## When This Model Is Not Appropriate

For a one-time firm location decision with fixed market sizes and rents, use an explicit profit-based [location choice](https://github.com/maxwell2732/pAI-Econ-claude/blob/e34c14b8b0e40c119c39671690e27897577eb5fe/model_library/discrete-choice-random-utility.md) model. For the placement of different activities around one urban market, consider [Von Thünen](../spatial_development/von-thunen-agricultural-location.md).

## Key References

- Krugman, Paul (1991). “Increasing Returns and Economic Geography.” Journal of Political Economy, 99(3), 483–499. [Article](https://doi.org/10.1086/261763) · [Author working paper](https://www.nber.org/papers/w3275)
- Helpman, Elhanan (1998). “The Size of Regions.” In Topics in Public Economics, edited by David Pines, Efraim Sadka, and Itzhak Zilcha, 33–54. Cambridge University Press. Section 2 derives prices and owned housing income in the two-region benchmark. [Author's draft, Section 2](https://matthewturner.org/ec2410/readings/Helpman_unp_1995.pdf)
- Redding, Stephen J., and Daniel M. Sturm (2008). “The Costs of Remoteness: Evidence from German Division and Reunification.” American Economic Review, 98(5), 1766–1797. [Article](https://doi.org/10.1257/aer.98.5.1766) · [Model appendix, Section A](https://personal.lse.ac.uk/sturmd/papers/appendix/Appendix_Redding-Sturm-AER-2008.pdf)
- Pflüger, Michael, and Takatoshi Tabuchi (2010). “The Size of Regions with Land Use for Production.” Regional Science and Urban Economics, 40(6), 481–489. [Production land extension](https://doi.org/10.1016/j.regsciurbeco.2010.06.005)
