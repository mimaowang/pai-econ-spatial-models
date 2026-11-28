# Farm Households, Land Rights, and Migration

## Model Family Name

Agricultural Household / Farm–Household Separability / Land Tenure and Labor Mobility (农户生产、土地权利与外出务工). Singh, Squire, and Strauss (1986) give the separable benchmark. De Janvry, Fafchamps, and Sadoulet (1991) study market failures. The simple migration comparison below isolates the land-use requirement studied by de Janvry and coauthors (2015).

## Canonical Economic Question

How do opportunities outside the village and the ability to keep or rent out land determine who works on the family farm and who migrates?

## When to Use This Model

- A household supplies labor to its own farm and can earn income in another location.
- The researcher wants to separate the opportunity cost of family labor from effects of tenure, hiring constraints, or a missing rental market.
- A land reform or a labor-demand shock affects migration and potentially who farms the land.

## Typical Primitives

- A household has time $\bar T$, land rights over $\bar A$, and farm productivity $z$. The farm produces $F(A,n;z)$ using area $A$ and total labor $n$. Let $p$ be the output price, $w$ the local wage, and $r$ the rental price of land.
- The household values consumption and leisure $\ell$. In the separable benchmark it can hire or sell homogeneous local labor at $w$. Output can be bought or sold at $p$.
- The benchmark in Singh, Squire, and Strauss holds land fixed. A separable version with an active land rental market allows rented area at $r$ and gives the household the value of its land endowment. The migration extension relaxes the separability conditions.

## Timing

For the benchmark, choose the farm plan at market prices and then use full income to choose consumption and leisure. The ordering is a way to solve the problem. In the migration extension, the household chooses who leaves before any tenure loss is realized and evaluates the continuation value of land rights.

## Information Structure

The household observes prices, its farm technology and household labor, and the land tenure rule. It compares the risks or eligibility conditions associated with staying and migrating.

## Agent Heterogeneity

Households can differ in farm productivity, land size, working-age adults, wages available elsewhere, and the security of their claims. Differences in the ability to hire or rent matter when those markets are incomplete.

## Choice Variables

Choose total farm labor $n$, the division between hired and family labor, operated area $A$ if rentals are possible, marketed output, leisure, and which household members take off-farm work or migrate.

## Constraints

With complete markets and rental land, the farm problem and household full income are

$$
\pi(p,w,r;z)=\max_{A,n}\lbrace pF(A,n;z)-wn-rA\rbrace,
\qquad
Y^{\mathrm{full}}=\pi+r\bar A+w\bar T.
$$

Let $c$ be consumption of the composite numeraire and $c_a$ consumption of the farm good, valued at market price $p$ whether bought or produced at home. The household's full-income constraint is

$$
c+pc_a+w\ell\leq Y^{\mathrm{full}}.
$$

With fixed owned land, set $A=\bar A$ and omit both rental terms. A missing labor market can tie total farm labor to available family labor. In that case, solve the production and consumption decisions jointly.

## Equilibrium Concept or Solution Concept

The household chooses a utility-maximizing production and consumption plan at the given prices and institutional rules. In the complete-market case, the farm's interior labor choice satisfies $pF_n=w$ irrespective of household leisure demand. To endogenize wages or land rents, clear the corresponding market across households.

For a small two-date illustration, let $w_U-k$ be one adult's current net earnings from migration. Let $Y_R^S-Y_R^M$ be the household's difference in current rural net income if that adult stays versus migrates. Let $q_S,q_M$ be probabilities of keeping land rights next period, $\delta$ the discount factor, and $B\geq0$ the continuation payoff gain from retaining the right. Holding these values fixed and using monetary payoffs, migration is chosen when

$$
w_U-k-(Y_R^S-Y_R^M)+\delta(q_M-q_S)B\geq0.
$$

This is an illustrative decision rule. The paper's model connects tenure to own labor and restrictions on land transactions in more detail.

## Main Mechanism

A well-functioning wage market gives family time a market opportunity cost. Own labor and hired labor can then be separated from total farm input demand. When a family must keep farming its own plot to retain the claim, leaving can also forfeit future land income. Secure tenure and a rental market give the household ways to preserve that income while working elsewhere.

## Common Propositions

- With price taking, freely traded output and labor, and perfect substitutability of hired and household labor, optimal total farm labor at given prices and productive inputs is independent of family labor endowment. Family labor itself can still change.
- If $q_M<q_S$ and $B>0$, the tenure rule reduces the gain from migration. Increasing $q_M$ raises that gain at given rural payoffs and prices.
- Cultivated area can respond differently from household migration. When land can transfer to other operators, fewer family workers need not imply the land goes unused.

## Comparative Statics Usually Available

Evaluate how the participation margin changes with city wages, travel costs, land size, tenure security, or access to rentals. At fixed plot size and unrestricted labor exchange, changes in nonlabor income can change household labor supply without changing the farm's total labor demand.

## Welfare Implications

A tenure reform can remove a cost of leaving and change the returns to investing on the farm. Gains depend on actual rental options and land values. In a village-wide policy experiment, changes in wages and rents also matter for households that do not migrate.

## Common Modeling Pitfalls

- Distinguish owned area from operated area, and family labor from total labor used by the farm.
- A separability test needs controls for differences in farm productivity and production conditions correlated with family composition.
- Model the tenure rule explicitly. Residence-based eligibility, own-cultivation requirements, and periodic reallocation can affect different decisions.
- Count future land income once. In the illustration $B$ is the incremental continuation payoff, with current net income already in $Y_R^S$ or $Y_R^M$.

## How to Extend the Model

- Replace the exogenous value of retained land with the option to rent it to another farmer. This links migration to tenant demand and land reallocation.
- Allow temporary migration and seasonal farm demands so the household can send a member away only when local labor is less valuable.
- Combine family production choices with [migration and risk sharing](household-migration-risk-sharing.md) if household income risk affects who leaves.

## Example Research Questions This Model Can Support

- Does protecting land-use rights increase out-migration among families with small plots?
- Do new commuting opportunities lead farmers to transfer land or hire replacements?
- When does a decline in village labor supply reduce cultivated acreage rather than reallocate cultivation?

## Closely Related Model Families

[Harris–Todaro](harris-todaro-rural-urban-migration.md) explains rationed jobs at the destination. [Von Thünen](von-thunen-agricultural-location.md) explains how distance to market changes the return to farming particular land. [Roy](https://github.com/maxwell2732/pAI-Econ-claude/blob/e34c14b8b0e40c119c39671690e27897577eb5fe/model_library/human_capital_and_labor/roy-model.md) gives a selection benchmark when return differences reflect multiple skills.

## When This Model Is Not Appropriate

Use a direct job-search model for destination vacancy access. Use an urban land tenure or housing supply model when dwelling access at the destination is the main constraint.

## Key References

- Singh, Inderjit, Lyn Squire, and John Strauss, eds. (1986). Agricultural Household Models: Extensions, Applications, and Policy. Johns Hopkins University Press for the World Bank. The opening chapter develops full income and production–consumption separability. [Chapter text](https://documents1.worldbank.org/curated/en/375621468770663615/pdf/multi-page.pdf)
- De Janvry, Alain, Marcel Fafchamps, and Elisabeth Sadoulet (1991). “Peasant Household Behaviour with Missing Markets: Some Paradoxes Explained.” Economic Journal, 101(409), 1400–1417. [Article](https://doi.org/10.2307/2234892) · [Author working paper](https://ageconsearch.umn.edu/record/198579/files/agecon-cal-578.pdf)
- LaFave, Daniel, and Duncan Thomas (2016). “Farms, Families, and Markets: New Evidence on Completeness of Markets in Agricultural Settings.” Econometrica, 84(5), 1917–1960. [Separability test](https://doi.org/10.3982/ECTA12987) · [Full text](https://web.colby.edu/drlafave/files/2016/10/lafavethomas2016.pdf)
- De Janvry, Alain, Kyle Emerick, Marco Gonzalez-Navarro, and Elisabeth Sadoulet (2015). “Delinking Land Rights from Land Use: Certification and Migration in Mexico.” American Economic Review, 105(10), 3125–3149. [Article](https://doi.org/10.1257/aer.20130853) · [Author working paper, Section 3](https://gspp.berkeley.edu/assets/uploads/research/pdf/migration_v11.pdf)
- Giles, John, and Ren Mu (2018). “Village Political Economy, Land Tenure Insecurity, and the Rural to Urban Migration Decision: Evidence from China.” American Journal of Agricultural Economics, 100(2), 521–544. [China tenure and migration application](https://doi.org/10.1093/ajae/aax086)
