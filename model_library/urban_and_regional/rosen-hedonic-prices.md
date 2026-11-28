# Rosen Hedonic Prices

## Model Family Name

Hedonic Prices / Implicit Markets for Product Characteristics (特征价格与住房属性估值). The competitive market below follows Rosen (1974), Sections I–II. Housing is one application of the general model.

## Canonical Economic Question

How do market prices for differentiated products reflect the value of their characteristics, and what can price data reveal about willingness to pay for one characteristic?

## When to Use This Model

- Housing, land, or another product sells as a bundle of measurable attributes.
- The question involves the market valuation of an attribute such as quietness, local air quality, or structural quality.
- Prices and choices can be matched to product attributes at a level that supports estimation of a price schedule.

## Typical Primitives

- A product is a vector $z=(z_1,\ldots,z_K)$ of characteristics. The market price of the bundle is $p(z)$. Each household buys one bundle and consumes a composite good whose price is one.
- A buyer with income $y$ and taste parameter $\theta$ has utility $U(c,z;\theta)$, increasing in composite consumption $c$.
- A firm with technology $\xi$ chooses a bundle design and quantity $q$. Its total cost is $C(q,z;\xi)$. It takes the price schedule as given.
- The derivatives below require differentiability and interior choices of the characteristic in question.

## Timing

Given a common price schedule, buyers choose bundles and firms select designs and quantities. Prices and product offerings adjust to clear the market. This timing describes the competitive allocation, with no bargaining over an individual transaction in the baseline.

## Information Structure

Buyers can evaluate offered characteristics and their prices. Attribute observability to buyers and sellers is part of the model. The researcher may observe fewer attributes than market participants.

## Agent Heterogeneity

Buyers can differ in income and tastes. Producers can differ in their cost of supplying particular attributes. A curved price schedule can match different buyer and producer types along the set of observed bundles.

## Choice Variables

The buyer chooses $(c,z)$. The firm chooses quantity $q$ and design $z$. A housing application can treat part of the stock as fixed in the short run and leave construction or conversion to a longer-run model.

## Constraints

The buyer faces $c+p(z)=y$. A firm earns $q p(z)-C(q,z;\xi)$. The relevant equilibrium must match the quantities demanded and supplied across bundles, including bundles buyers and sellers can choose instead of observed transacted designs.

## Equilibrium Concept or Solution Concept

A competitive hedonic equilibrium is a bundle-price schedule and a distribution of transactions such that buyers maximize utility, sellers maximize profit, and bundles clear. At an interior differentiable match,

$$
\frac{\partial p(z)}{\partial z_k} =
\frac{U_{z_k}(y-p(z),z;\theta)}{U_c(y-p(z),z;\theta)} =
\frac{C_{z_k}(q,z;\xi)}{q}, \qquad
p(z)=C_q(q,z;\xi).
$$

The last two equalities use an active supplier with positive quantity that can vary design and quantity at the margin. Rosen obtains the same tangency by constructing buyers' bid functions at fixed utility and sellers' offer functions at fixed profit.

## Main Mechanism

A household chooses among bundled alternatives. At its chosen bundle, a small increase in an attribute costs the local slope of the price schedule. At an interior optimum this price equals the household's marginal willingness to pay. The slope at another bundle generally refers to another household's optimum.

## Common Propositions

- The implicit marginal price at the chosen bundle reveals the buyer's marginal valuation under the interior conditions above.
- A competitive price schedule supports the tangency between buyer and seller reservation schedules. Its curvature is determined by sorting, tastes, and technology jointly.
- To recover a willingness-to-pay function away from observed choices, use identifying restrictions or variation that separates preferences from the equilibrium price schedule.

## Comparative Statics Usually Available

At fixed $p(\cdot)$, a change in income or tastes changes which bundle a buyer chooses. When many buyers' incomes, preferences, or local amenities change, clear the market again before comparing prices. If the attribute is discrete or bundles are scarce, utility comparisons across feasible bundles replace marginal tangencies.

## Welfare Implications

The price slope can value a marginal change at the buyer's initial choice under the stated conditions. Valuing a large change calls for an expenditure comparison that allows residents to adjust their bundles and considers how the price schedule responds. Housing price gains accrue to owners and can imply higher costs for future buyers.

## Common Modeling Pitfalls

- The first-stage gradient is an equilibrium implicit price. A whole demand curve requires a second identification step.
- A unit of an attribute can be measured in physical units, travel time, or a risk probability. Keep those units consistent when converting the slope to willingness to pay.
- A rent schedule applies per rental period. Sale prices reflect claims over future housing services, which matter when comparing a capitalized price difference with annual household benefits.
- Attribute changes may accompany school, neighborhood, or composition changes. The model alone does not isolate the price effect of one changing attribute.

## How to Extend the Model

- Use observations across markets, buyer choices across price schedules, or changes over time with a design that supports identification of the second stage.
- Include moving costs and future amenity expectations if people buy homes before amenities change.
- Combine with residential sorting when the counterfactual rearranges which households live in which neighborhoods.

## Example Research Questions This Model Can Support

- How does willingness to pay for a reduction in local violent crime vary with current exposure?
- How much of a school quality improvement capitalizes into home prices, and how does household reassignment affect that comparison?
- Does a pollution reduction change residents' valuations or primarily the number of households choosing cleaner locations?

## Closely Related Model Families

[Tiebout sorting](tiebout-local-public-goods.md) explicitly models household choice across jurisdictions and local services. [Rosen–Roback](rosen-roback-spatial-equilibrium.md) links wages and land rents across labor markets. [Discrete choice](https://github.com/maxwell2732/pAI-Econ-claude/blob/e34c14b8b0e40c119c39671690e27897577eb5fe/model_library/discrete-choice-random-utility.md) can describe a finite set of feasible housing bundles.

## When This Model Is Not Appropriate

Use causal housing market designs for the standalone price impact of a policy. Use a sorting or search model when selection across a finite set of alternatives or the process of obtaining an offer governs the research question.

## Key References

- Rosen, Sherwin (1974). “Hedonic Prices and Implicit Markets: Product Differentiation in Pure Competition.” Journal of Political Economy, 82(1), 34–55. Sections I–II develop the price schedule, tangencies, and market clearing. [Article](https://doi.org/10.1086/260169) · [Full text](https://matthewturner.org/ec2410/readings/Rosen_JPE_1974.pdf)
- Bishop, Kelly C., and Christopher Timmins (2019). “Estimating the Marginal Willingness to Pay Function without Instrumental Variables.” Journal of Urban Economics, 109, 66–83. The empirical application recovers willingness to pay to avoid violent crime from housing data. [Article](https://doi.org/10.1016/j.jue.2018.11.006) · [Author-hosted article](https://www.kellycbishop.com/jue2019.pdf)
