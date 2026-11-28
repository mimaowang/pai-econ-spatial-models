# Von Thünen Agricultural Location

## Model Family Name

Von Thünen / Agricultural Bid Rent / Urban Market Hinterlands (农业区位与城镇腹地). Von Thünen's Isolated State (1826) relates farming at different distances from a single market to transport costs and land rents. The linear bid schedules below are a modern constant-yield representation of this idea.

## Canonical Economic Question

How do transport costs and access to an urban market determine farming patterns, land values, and the edge of commercially cultivated land?

## When to Use This Model

- Farms in a town or county hinterland differ in the delivered cost of getting products to market.
- The question concerns agricultural specialization, production for sale versus home use, or competition among land uses.
- A road, market, or storage improvement changes economic distance for some products or locations.

## Typical Primitives

- A single market pays $p_k$ per delivered unit of commodity $k$. The benchmark holds market prices fixed and takes parcels to have the same productive characteristics. Let $d$ be distance to market.
- Crop $k$ produces $q_k>0$ units per hectare and incurs nonland costs $c_k$ per hectare. Shipping costs $\tau_k d$ per unit, where $\tau_k\geq0$ is the unit transport cost per unit of distance.
- Land is competitively rented. The outside use yields rent $r_A$. Under isotropic travel costs, parcels at the same radius from the market have the same bids.

## Timing

Given market prices and delivery costs, operators compute the return to each use at each parcel. They bid for land based on that return. Solve land use and rent jointly. Endogenize agricultural prices if the new location pattern is large enough to affect the destination market.

## Information Structure

Operators know yields, market prices, and delivery costs. A crop subject to uncertain prices or perishability can instead enter through expected or state-dependent net revenue.

## Agent Heterogeneity

Crops differ in value per hectare and the transport costs that their output incurs. Parcels can be identical except for distance in the benchmark. Soil quality or accessibility of alternative markets can vary across parcels in extensions.

## Choice Variables

Each operator chooses a crop or an outside use for a parcel. With variable input intensity, it also chooses inputs conditional on the local net price of output.

## Constraints

Delivered revenue must cover production, shipping, and the land rental bill. All crop and outside-use rents below are per hectare for the same accounting period.

## Equilibrium Concept or Solution Concept

Competitive bids and land use satisfy

$$
B_k(d)=q_k(p_k-\tau_k d)-c_k,\qquad
r(d)=\max\lbrace r_A,B_1(d),\ldots,B_K(d)\rbrace.
$$

A crop is grown where its bid is highest and exceeds the outside-use bid. Equal bids permit either use at a boundary. Let $A_k=q_kp_k-c_k$ and $T_k=q_k\tau_k$. For $T_i\ne T_j$, the intersection of two crop bids lies at

$$
d_{ij}=\frac{A_i-A_j}{T_i-T_j}.
$$

It is a land-use boundary where it is feasible and both bids equal the upper envelope. A crop priced out by a third use does not appear on the map.

## Main Mechanism

Distance reduces the farm-gate price implicit in the market price. The reduction per hectare is larger for crops with a high cost of transporting output from a hectare. A nearby crop with high net revenue can therefore lose its advantage over a cheaper-to-ship crop as distance increases.

## Common Propositions

- With fixed yields and $\tau_k\geq0$, every bid is weakly decreasing in distance. The equilibrium rent profile is also weakly decreasing.
- For two active crops, a crop with both higher near-market net revenue and a steeper bid can occupy land near the market, while the other crop occupies land farther away. Which crops appear follows from the envelope and outside bid.
- With a single crop, $T_k>0$ and $A_k>r_A$, commercial cultivation extends to distance $(A_k-r_A)/T_k$ in the featureless benchmark.

## Comparative Statics Usually Available

A reduction in $\tau_k$ increases crop $k$'s bid away from the market. Its set of strictly preferred parcels expands weakly at fixed prices and competing bids. A road that lowers costs for several products changes their relative bids, so the use of a given parcel must be determined again.

## Welfare Implications

An increase in land rent can reflect greater access to markets. The owners of the land receive the rent increase, while producer and consumer effects depend on price changes and tenure. Comparing a road's benefits with its cost also requires the resources used in building and operating it.

## Common Modeling Pitfalls

- Use shipping cost per hectare for the slope. Per-unit transport costs alone ignore differences in yields.
- Isotropic travel creates rings. With rivers, highways, or more than one market, compute bids using actual travel costs and the relevant destination.
- A cross section of current rents can reflect soil, irrigation, or urban development prospects as well as transport costs.
- Remote production for a household's own consumption has a different payoff from selling all output at the central market. Give it a separate use or a household demand problem where this matters.

## How to Extend the Model

- Replace straight-line distance with route cost, including spoilage or cold storage.
- Allow farmers to choose their market and production intensity in response to farm-gate prices. Add productive attributes when sites differ systematically.
- Introduce local nonfarm work and self-provision to study the full economic composition of an urban hinterland.

## Example Research Questions This Model Can Support

- Which villages become specialized in perishable crops after a rural road improvement?
- Does a new wholesale market change farms' crop choices or raise land values without much change in production?
- How does growth of a county seat change the extent of its commercial farming hinterland?

## Closely Related Model Families

[AMM](../urban_and_regional/alonso-muth-mills-monocentric-city.md) uses the bid-rent logic for housing and commuting. [Farm households](farm-household-land-and-migration.md) connects local farm returns to hired labor, household demand, and migration. [Two-region agglomeration](../urban_and_regional/krugman-helpman-two-region-agglomeration.md) makes market size and local production jointly endogenous.

## When This Model Is Not Appropriate

Use a multi-market model when shifts in prices and the size or location of markets drive the question. Use a farm-household model for decisions primarily constrained by tenure or family labor.

## Key References

- Von Thünen, Johann Heinrich (1826). Der isolirte Staat in Beziehung auf Landwirthschaft und Nationalökonomie. Hamburg. Part I opens with the isolated market, differences in shipping cost, and the resulting patterns of agriculture. [First edition, digitized by Deutsches Textarchiv](https://www.deutschestextarchiv.de/book/show/thuenen_staat_1826)
- Fafchamps, Marcel, and Forhad Shilpi (2003). “The Spatial Division of Labour in Nepal.” Journal of Development Studies, 39(6), 23–66. Adapts the von Thünen prediction to allow urban centers of different sizes and studies both farm activities and nonfarm employment. [Article](https://doi.org/10.1080/00220380312331293577) · [Author working paper](https://web.stanford.edu/~fafchamp/nepal.pdf)
- Jacoby, Hanan G. (2000). “Access to Markets and the Benefits of Rural Roads.” Economic Journal, 110(465), 713–737. Uses Nepalese data and the relationship between farmland values and distance to markets to estimate road benefits. [Article](https://doi.org/10.1111/1468-0297.00562)
