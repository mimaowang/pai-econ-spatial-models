# Harris–Todaro Rural–Urban Migration

## Model Family Name

Harris–Todaro / Expected Earnings and Urban Job Rationing (哈里斯–托达罗城乡迁移). Harris and Todaro (1970) use agriculture and manufacturing with a fixed urban minimum wage. The equations below express both sectors' wages in one numeraire and hold product prices fixed for the local comparative static.

## Canonical Economic Question

Why do rural workers migrate to the city when some city residents are unemployed, and when does creating urban jobs attract more migrants than it employs?

## When to Use This Model

- The gain from migration depends on access to a rationed set of destination jobs.
- A sector pays a wage above the level that would clear its labor market.
- A researcher needs a small model that links migration to labor-market conditions, housing, or migration costs.

## Typical Primitives

- A labor force of size $\bar L$ can live in the rural area or city. Let $N_U$ be the urban labor force and $N_A=\bar L-N_U$ rural employment.
- Agriculture produces with labor and fixed factors. Its competitive wage in the common numeraire is $w_A(N_A)$, with $w_A$ decreasing in employment if fixed factors are scarce.
- Manufacturing employers offer a binding wage $\bar w$ and fill $E$ formal jobs. Employment satisfies the firms' labor-demand condition at $\bar w$. If urban output is valued in the numeraire and production is $F_U(E)$, the interior condition is $F_U'(E)=\bar w$.
- With more urban job seekers than jobs, each has the same probability $p=E/N_U$ of formal employment. Urban unemployment pays zero in the worked benchmark.

## Timing

Take sectoral technology and the urban wage rule as given. Workers choose where to seek work based on prospective earnings. When urban jobs are rationed, a worker who chooses the city later learns whether a job is available. In the original model migration responds to the expected earnings difference until that difference closes.

## Information Structure

Risk-neutral workers know wages and the chances of employment when they decide where to work. $p$ is a probability in the model. It is equated to the employment share under identical access and random allocation of available jobs.

## Agent Heterogeneity

The baseline uses homogeneous workers. Heterogeneous job chances, moving costs, or urban housing access can be added, in which case the equality of expected earnings becomes a condition for the relevant marginal migrant.

## Choice Variables

Workers choose whether to remain rural or seek urban work. Firms choose employment subject to sectoral wage conditions. The equilibrium determines $N_U$, $N_A$, urban employment, and unemployment.

## Constraints

On the rationed branch, $0<E<N_U<\bar L$, all rural workers are employed, and $N_U-E$ workers are unemployed. The product-market terms of trade are endogenous in Harris and Todaro's full model. The exercise below varies job capacity at fixed product prices and fixed $\bar w$.

## Equilibrium Concept or Solution Concept

In an interior migration equilibrium with urban unemployment,

$$
\bar w\,\frac{E}{N_U}=w_A(\bar L-N_U).
$$

On a full-employment branch, the job probability is one and employment is constrained by labor supply. Check whether the wage floor binds before applying the rationed-branch equation. Corner allocations use the corresponding location inequalities.

## Main Mechanism

A high urban wage is valuable only to workers who can obtain a job. Extra migration lowers the chance of employment at a fixed job count. It also withdraws labor from agriculture and can raise the rural wage. Both adjustments reduce the expected earnings gap.

## Common Propositions

- A binding urban wage floor can coexist with unemployment in migration equilibrium. A sufficiently high wage for the employed compensates for the chance of earning zero, in expectation.
- Treating an increase in $E$ as a shift in urban labor demand at given prices and wages, differentiation of $N_U w_A(\bar L-N_U)=\bar w E$ gives

$$
\frac{\mathrm{d}N_U}{\mathrm{d}E}
  =\frac{\bar w}{w_A-N_U w_A'},\qquad
\frac{\mathrm{d}(N_U-E)}{\mathrm{d}E}
  =\frac{\bar w}{w_A-N_U w_A'}-1.
$$

Here $w_A'$ is evaluated at $\bar L-N_U$. More urban jobs raise urban population on this branch. The number of unemployed rises only when the first derivative exceeds one. For a constant rural wage below $\bar w$, this condition holds and the unemployment *rate* stays constant. For a strictly decreasing rural wage schedule, the unemployment rate falls in this fixed-price exercise even if the number unemployed rises.

## Comparative Statics Usually Available

Study how rural productivity, urban job creation, or moving costs affect the expected earnings comparison. A policy that changes the urban wage rule may also change job demand and the terms of trade. Recompute those margins for the policy in question.

## Welfare Implications

Job creation changes employment probabilities for existing urban job seekers and may change marginal agricultural output. Comparing urban job subsidies with a wage or rural policy requires those effects and the financing cost. Expected private earnings equalization alone does not settle the welfare ranking.

## Common Modeling Pitfalls

- Keep urban residents, workers who seek jobs, and people holding formal jobs distinct.
- Compare wages in a common numeraire. The original paper distinguishes rural purchasing power and urban manufactured-good wages through the relative product price.
- The unemployment level and rate can move in different directions. The induced increase in unemployment is conditional.
- Include housing and transport expenses when they matter for the return to migration.

## How to Extend the Model

- Fields (1975) adds an urban traditional sector, search from rural areas, and differences in the ability to find modern jobs.
- Brueckner and Zenou (1999) add an urban land market so rents and job probabilities jointly equilibrate migration.
- Allow locations within the city to differ in rents or access to jobs when the research also concerns residential choice.

## Example Research Questions This Model Can Support

- Can higher urban rents offset the effect of higher formal wages on migration?
- How large must a rural earnings improvement be to offset new employment opportunities in the city?
- When does formal job creation raise the total number of urban job seekers without jobs?

## Closely Related Model Families

[Spatial job search](spatial-mismatch-job-search.md) makes job access depend on where a worker lives and how hard they search. [Farm households](farm-household-land-and-migration.md) adds the effect of leaving on family production and rights to land. [Rosen–Roback](../urban_and_regional/rosen-roback-spatial-equilibrium.md) supplies a competitive labor-market benchmark for migration among localities.

## When This Model Is Not Appropriate

Use a Roy or residential sorting model when workers select on returns or amenities and destination labor markets clear. Use an explicit dynamic search model when waiting time, vacancy contact, or offer acceptance is the main outcome.

## Key References

- Harris, John R., and Michael P. Todaro (1970). “Migration, Unemployment and Development: A Two-Sector Analysis.” American Economic Review, 60(1), 126–142. The expected wage and equilibrium conditions appear on pp. 127–130. [AEA full text](https://assets.aeaweb.org/asset-server/files/9445.pdf)
- Fields, Gary S. (1975). “Rural-Urban Migration, Urban Unemployment and Underemployment, and Job-Search Activity in LDCs.” Journal of Development Economics, 2(2), 165–187. [Search and informal employment extension](https://www.sciencedirect.com/science/article/pii/0304387875900140)
- Brueckner, Jan K., and Yves Zenou (1999). “Harris-Todaro Models with a Land Market.” Regional Science and Urban Economics, 29(3), 317–339. [Housing and land market extension](https://doi.org/10.1016/S0166-0462%2898%2900040-4)
