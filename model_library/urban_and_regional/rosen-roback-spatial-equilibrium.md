# Rosen–Roback Spatial Equilibrium

## Model Family Name

Intercity Spatial Equilibrium / Wage and Land-Rent Capitalization (城际空间均衡). Rosen's wage-based approach and Roback's joint treatment of households and firms establish the lineage. The equations below follow Roback (1982), Section II.

## Canonical Economic Question

How do local productivity and amenities affect wages, land rents, and population when workers and firms can move across locations?

## When to Use This Model

- The question concerns who gains from local productivity growth, amenities, or employment shocks.
- Workers and firms respond to local wages and land costs. The analysis needs both price adjustments.
- A researcher wants a tractable benchmark with an outside option before introducing moving costs or skill differences.

## Typical Primitives

- A location has fixed usable land $\bar L$ and an exogenous attribute $a$. The attribute enters household utility, firms' production costs, or both.
- A household supplies one unit of labor and chooses a numeraire and residential land. Income is $w+I$, where $I$ is portable nonlabor income. Roback's ownership assumption gives every household the same share of all cities' land and capital. In a small local comparison, hold $I$ and outside utility fixed.
- A competitive firm makes a tradable numeraire with constant returns using labor and production land. Mobile capital is priced on an outside market and absorbed into the unit cost function $C(w,r;a)$.
- In the simplified land market below, a common price $r$ applies to residential and production land.

## Timing

Take the local attribute and outside opportunities as given. Households and firms choose where to locate, taking prices as given, and choose their local demands. Clear land and labor markets jointly. This is a comparison across spatial equilibria.

## Information Structure

Mobile households and firms observe $a$, factor prices, and their outside opportunities. The benchmark values attributes known to both sides of the market.

## Agent Heterogeneity

Households are identical in skills and preferences in the benchmark. Differences across places arise from amenities, productivity, and land supply. Introduce immobile residents, skill groups, or costly mobility when distribution within a place is central.

## Choice Variables

Workers choose city, residential land $\ell_H$, and numeraire consumption. Firms choose city and their cost-minimizing inputs. The equilibrium determines wages, land rents, local employment $N$, and local output $Q$.

## Constraints

The household budget is $c+r\ell_H=w+I$. If the tradable sector operates with labor requirement per unit of output $C_w$, labor clearing gives $QC_w=N$. Local land clearing gives $N\ell_H+QC_r=\bar L$, where $C_r$ is production land used per unit of output. With a fixed national population, sum local employment across places and determine the common utility nationally.

## Equilibrium Concept or Solution Concept

At an occupied location with an active tradable sector, indirect utility and unit cost satisfy

$$
V(w,r;a)=\bar V,\qquad C(w,r;a)=1.
$$

Equal utility prevents worker relocation at the margin. Unit cost equals the product price at an active location. Together the conditions determine the two factor prices locally, with employment and output then determined from market clearing. A corner with an inactive sector requires the relevant entry inequality.

## Main Mechanism

Let $m_a=V_a/V_w$ be household willingness to pay per unit of the attribute and use Roy's identity $-V_r/V_w=\ell_H$. The worker and firm conditions imply

$$
w_a-\ell_Hr_a=-m_a,\qquad C_ww_a+C_rr_a=-C_a.
$$

For $C_r+C_w\ell_H>0$, differentiation across locations with the same outside options gives

$$
r_a=\frac{C_wm_a-C_a}{C_r+C_w\ell_H},\qquad
w_a=\frac{-C_rm_a-\ell_H C_a}{C_r+C_w\ell_H}.
$$

A residential amenity attracts workers who are willing to accept lower compensation. A productive amenity allows firms to pay more for inputs. The observed wage traces both adjustments.

## Common Propositions

- For a pure household amenity with $m_a>0$ and $C_a=0$, land rents rise and wages fall when firms use land. Wages are unchanged in this case if $C_r=0$.
- For a pure productivity improvement with $C_a<0$ and $m_a=0$, land rents and wages rise when workers use land.
- A change that raises household utility and either helps or leaves firms unaffected raises land rents under these conditions. Its wage effect depends on the relative strengths of the two channels. An amenity that raises firms' costs can instead have an ambiguous rent effect.

## Comparative Statics Usually Available

Local attribute changes trace wage and land-rent gradients at fixed portable income and outside utility. Land per worker is then $\ell_H+C_r/C_w$, which helps translate the factor-price changes into employment effects. A large national policy changes outside options or total rent income and calls for a new national equilibrium.

## Welfare Implications

For a small locality with frictionless worker mobility, the marginal worker stays at outside utility. Rent changes affect the owners of land, including owners elsewhere. When moving is costly or ownership varies across households, use the corresponding household-specific welfare changes.

## Common Modeling Pitfalls

- In the equations above, one rent prices a unit of land. Translating a dwelling's sale price into that rent requires assumptions about structures and ownership.
- Wage differences alone can mix the household valuation and firm productivity effects of an amenity.
- A regression of local prices on amenities requires an independent source of identifying variation. Spatial equilibrium supplies the economic conditions, while local unobservables and selective mobility remain empirical concerns.

## How to Extend the Model

- Introduce housing supply elasticities and skill-specific outside options or mobility costs. Notowidigdo (2020) combines these ideas with transfers to study the incidence of local labor demand shocks.
- Separate residential from business land and connect their rents through a land-use rule when the two uses face distinct restrictions.

## Example Research Questions This Model Can Support

- Who benefits from an increase in local employment demand when housing supply is slow to expand?
- How do changes in public services affect real wages, rents, and who lives in the city?
- How do homeowners and renters divide the gains from local pollution abatement?

## Closely Related Model Families

[Compensating differentials](https://github.com/maxwell2732/pAI-Econ-claude/blob/e34c14b8b0e40c119c39671690e27897577eb5fe/model_library/human_capital_and_labor/compensating-differentials.md) studies the pricing of job attributes. [Residential hedonic prices](rosen-hedonic-prices.md) describes the price schedule over distinct housing attributes. [AMM](alonso-muth-mills-monocentric-city.md) provides a model of commuting and housing within a city.

## When This Model Is Not Appropriate

Use a within-city land-use model for questions about where people live relative to jobs. Use a spatial migration model with explicit relocation costs when persistence and adjustment over time are the object of interest.

## Key References

- Rosen, Sherwin (1979). “Wage-Based Indexes of Urban Quality of Life.” In Current Issues in Urban Economics, edited by Peter Mieszkowski and Mahlon Straszheim, 74–104. Johns Hopkins University Press.
- Roback, Jennifer (1982). “Wages, Rents, and the Quality of Life.” Journal of Political Economy, 90(6), 1257–1278. Section II and footnotes 5–7 give the model, ownership assumptions, and market-clearing interpretation. [Journal article](https://doi.org/10.1086/261120) · [Full text](https://matthewturner.org/ec2410/readings/Roback_JPE_1982.pdf)
- Notowidigdo, Matthew J. (2020). “The Incidence of Local Labor Demand Shocks.” Journal of Labor Economics, 38(3), 687–725. Section 2 states the link to Roback and defines the labor-demand exercise. [Article](https://doi.org/10.1086/706048) · [Author manuscript](https://faculty.wcas.northwestern.edu/noto/research/Notowidigdo_labor_demand_20190305.pdf)
