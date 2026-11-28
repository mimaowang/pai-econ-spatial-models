# Alonso–Muth–Mills Monocentric City

## Model Family Name

Monocentric City / Residential Bid Rent / Muth–Mills Housing Production (单中心城市与竞租). Alonso develops the bid-rent approach. The version below includes housing production in the Muth–Mills tradition, following Brueckner's unified treatment, Section 2.

## Canonical Economic Question

How do households' trade-offs between housing and commuting determine land rents, building intensity, population density, and the edge of a city with a given employment center?

## When to Use This Model

- The puzzle concerns housing or land values at different distances from a given job center.
- A transport improvement changes the cost of reaching the same jobs. The outcomes include building intensity, dwelling size, or the urban footprint.
- A researcher needs to separate within-city relocation from changes in the total size of the city.

## Typical Primitives

- A monocentric city has an employment center at distance $d=0$. A household earns $w$ and pays commuting cost $T(d)$, with $T'(d)>0$. It values composite consumption $c$ and floor space $h$ through $u(c,h)$.
- The housing price $p(d)$ buys a unit of floor space per period. A competitive developer combines land with capital rented at price $i>0$. At capital intensity $s$, one unit of land yields $F(s)$ units of floor space, with $F'>0$ and $F''<0$.
- The outside use of land pays rent $r_A$. Developable area in a distance band of width $\mathrm{d}d$ is $a(d)\mathrm{d}d$. On a featureless plain, $a(d)=2\pi d$.

## Timing

Hold the employment center, wage, commuting technology, and outside land rent fixed. Households choose locations and housing. Developers choose capital intensity. Solve for these choices jointly with rents and the city boundary. For a closed city fix population. For an open city fix the outside utility available to mobile households.

## Information Structure

Households and developers take wage, commuting costs, and the location-specific price schedules as known. The model describes an equilibrium in a housing market with adjustable capital.

## Agent Heterogeneity

The benchmark uses identical households and competitive developers. Income-specific commuting costs or preferences can be introduced through type-specific bid rents. Sorting then depends on how steeply the bids of those types decline with distance.

## Choice Variables

Households choose $d,c,h$. Developers choose $s$ at each location that they develop. The equilibrium determines the developed radius $\bar d$ and either common utility or population.

## Constraints

The household budget is $c+p(d)h=w-T(d)$. On occupied land, the amount of floor space demanded per unit of land equals the floor space produced. If each household occupies $h(d)$, the density is $D(d)=F(s(d))/h(d)$. In a closed city, $N=\int_0^{\bar d} a(d)D(d)\,\mathrm{d}d$.

## Equilibrium Concept or Solution Concept

Households attain the same utility $\bar u$ at occupied distances. Competition among developers yields $r(d)=\max_s\lbrace p(d)F(s)-is\rbrace$ and $p(d)F'(s(d))=i$ at an interior choice. At the margin between urban and outside use, $r(\bar d)=r_A$. The population equation supplies the remaining condition in the closed city. With free migration, outside utility pins down $\bar u$ and the population equation measures the resulting population.

## Main Mechanism

Let $e(p,\bar u)$ be the household expenditure function at the composite-good price of one. Equal utility means $e(p(d),\bar u)=w-T(d)$. At a differentiable interior solution, Shephard's lemma and the developer's envelope condition give

$$
p'(d)=-\frac{T'(d)}{h(d)}, \qquad r'(d)=F(s(d))p'(d).
$$

By living farther out, households give up disposable income and pay less per unit of housing. Developers facing a lower housing price use less capital per unit of land. Along a common utility level, compensated housing demand weakly rises as its price falls. Both adjustments contribute to lower population density farther from the center.

## Common Propositions

- Within a homogeneous city with strictly increasing commuting costs and interior housing production, floor-space prices and land rents decline with distance.
- Under the stated production conditions, capital and floor space per unit of land decline with distance. The result concerns local density within the occupied city.
- The boundary follows from competitive bids for the marginal land parcel. A change in wages or the commuting schedule shifts bids throughout the city and may change common utility or population, depending on the closure.

## Comparative Statics Usually Available

Compare the price and density gradients across commuting schedules. For a given utility level, lowering the local commuting cost raises the household's bid for floor space at that distance. In a closed city, solve again for common utility before interpreting changes in equilibrium rent. Increasing $r_A$ lowers the amount of land offered for urban use at any fixed bid schedule.

## Welfare Implications

In a closed city, compare the utility households can attain and account for landowner income and transport costs. In an open city, common utility is set by the outside option, so population and land rents carry much of the adjustment. The ownership of land determines who receives the rent gain.

## Common Modeling Pitfalls

- Distinguish rent per unit of land, price per unit of floor space, and expenditure on a dwelling. The last equals $p(d)h(d)$, so the sign of its gradient can differ from that of $p'(d)$.
- A spatial gradient compares locations in one equilibrium. A policy comparison requires solving for prices and the boundary under both policies.
- A new job center changes the employment geography. Remote work can also change the location of jobs, in which case an intracity bid-rent model is only one part of the analysis.

## How to Extend the Model

- Let the number of commuting days or the choice between rail and road determine $T(d)$.
- Put a floor-area cap on developers or allow commuting and amenities to vary by location. Compare household bids and identify which constraint binds.
- Introduce firm location choices with [Fujita–Ogawa](fujita-ogawa-employment-centers.md) when the location of work is a proposed outcome.

## Example Research Questions This Model Can Support

- Do fewer weekly commutes flatten the housing price gradient around employment centers?
- Does a new rail connection change floor-space prices enough to induce taller buildings along its route?
- How do zoning restrictions affect the response of residential density to a travel-time improvement?

## Closely Related Model Families

[Rosen–Roback](rosen-roback-spatial-equilibrium.md) treats workers' choice among cities. [Tiebout sorting](tiebout-local-public-goods.md) gives households different reasons to choose jurisdictions. [Von Thünen](../spatial_development/von-thunen-agricultural-location.md) compares the bids of agricultural uses for land near a market.

## When This Model Is Not Appropriate

Use an employment-center formation model when the location of jobs is the main outcome. Use a housing search model when the availability of listings or time to find a unit is the primary constraint.

## Key References

- Alonso, William (1960). “A Theory of the Urban Land Market.” Papers in Regional Science, 6(1), 149–157. [Original article](https://doi.org/10.1111/j.1435-5597.1960.tb01710.x)
- Alonso, William (1964). Location and Land Use. Harvard University Press. [Original book](https://doi.org/10.4159/harvard.9780674730854)
- Mills, Edwin S. (1967). “An Aggregative Model of Resource Allocation in a Metropolitan Area.” American Economic Review, 57(2), 197–210. [Original article](https://legacy.econ.tuwien.ac.at/hanappi/AgeSo/rp/Mills_1967.pdf)
- Muth, Richard F. (1969). Cities and Housing. University of Chicago Press. [Book record](https://trid.trb.org/View/545388)
- Brueckner, Jan K. (1987). “The Structure of Urban Equilibria: A Unified Treatment of the Muth–Mills Model.” Handbook of Regional and Urban Economics, vol. 2, 821–845. Section 2 gives the housing demand, developer problem, and boundary conditions used here. [Author-hosted chapter](https://sites.socsci.uci.edu/~jkbrueck/course%20readings/handbook%20chapter.pdf)
- Brueckner, Jan K., Matthew E. Kahn, and Gary C. Lin (2023). “A New Spatial Hedonic Equilibrium in the Emerging Work-from-Home Economy?” AEJ: Applied Economics, 15(2), 285–319. The intracity analysis links working from home to a flatter price gradient. [Application](https://doi.org/10.1257/app.20210190)
