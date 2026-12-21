# Model & Assumptions Overview

## Purpose and scope

The Housing Policy Impact Simulator helps state analysts and local planners compare five housing reforms over 2026–2030. The starting point is the number of privately owned housing units authorized by permits. The tool extends that pace and estimates a separate change for each reform. It covers 50 states, the District of Columbia, and 3,144 counties and county equivalents. Minnesota is the worked example.

## Core assumptions and their rationale

| Assumption | Default choice | Reason and evidence to check |
| --- | --- | --- |
| Current-rules baseline | Repeat the latest annual permit pace for five years. | This rule performed best among four candidates on the historical periods used for selection. A local slowdown, recovery, or rule change can alter the pace. |
| ADU participation | 1% of detached homes add one ADU over five years. | The ACS counts detached homes consistently across states. The participation rate is a scenario assumption. Owner interest, financing, and the number of legally eligible sites require local evidence. |
| Missing middle | 0.25% of detached homes redevelop, each yielding two net additional homes. | This separates the likelihood of redevelopment from the change in units on each site. Existing zoning and redevelopment economics affect both. |
| Transit density | Production rises 25% on the share exposed to qualifying transit stops. | The half-mile radius defines comparable proximity across states. Service quality, walking access, and developable land vary locally. |
| Parking minimums | Half of baseline development is affected. Each affected unit avoids 0.4 parking spaces at $30,000 per space. The assumed supply response is 0.5. | Some developers would provide parking voluntarily. Only the assumed avoided spaces generate savings. Local parking costs and lender requirements matter. |
| Development fees | Cut the challenge's standardized $50,000 fee by half. The assumed supply response is 0.5. | A common $25,000 saving allows comparisons across states. Actual fee schedules and how builders respond vary. |

The chosen participation rates and cost responses are illustrative. The parameter file records their units, alternatives, and interpretation. [Parameter values](../config/assumptions.json)

## Data sources and cleaning steps

| Input | How it enters the calculation |
| --- | --- |
| Census Building Permits Survey | Final 2025 state and county permit counts establish the reference pace. Historical state series support baseline selection and testing. Convert state and county valuations to common units and preserve permit balances that cannot be assigned to counties. |
| American Community Survey, 2020–2024 | Table B25024 supplies detached-home counts and tract housing totals. Join records by geographic identifier, keep leading zeros, carry available survey margins, and treat suppressed values as missing. |
| Bureau of Transportation Statistics and Census TIGER/Line | Select qualifying fixed-guideway stops, combine overlapping half-mile buffers, intersect them with tracts, and weight the intersected shares by tract housing units. This approximates the distribution of housing within a tract. |
| Census population estimates and HUD CHAS | Household change, rents, crowding, and income-specific housing problems describe local conditions. The five production equations use separate inputs. |

The source inventory documents editions, access dates, terms, transformations, and coverage. [Data Provenance](DATA_PROVENANCE.md) · [Downloadable inventory](data-provenance.csv)

## Methodological approach

**Baseline.** The historical evaluation compared the latest year, three-year mean, five-year mean, and a damped trend. The selected rule gives Minnesota **20,947 × 5 = 104,735** units authorized over five years. The national reference is **1,431,616 × 5 = 7,158,080**. County references use 2025 shares of state permits. In the reserved 2021–2025 historical test, mean state error was about 12% and Minnesota's error was about 6.4%. That test evaluates the permit baseline. Evidence about reform responses must come separately.

| Reform and benchmark rule | How the model estimates possible additions |
| --- | --- |
| Allow one detached or semi-detached ADU of at least 600 square feet at an existing single-family property, with no additional parking requirement. | Multiply detached homes by five-year participation. |
| Permit 2–6 homes, up to three stories, on single-family-only sites, assuming setbacks and lot coverage allow the change. | Multiply detached homes by the redevelopment share and net extra homes per redevelopment. |
| Increase allowable density near major transit stops. | Multiply baseline permits by the share exposed to qualifying stops and by the assumed increase in production. |
| Reduce or remove residential parking minimums. | Calculate the cost of avoided spaces per affected home and divide by permit valuation per unit. Cap that share at 30%. Multiply by the permit reference, affected share, and supply response. |
| Reduce all major development fees by 50%. | Divide $25,000 by permit valuation per unit and cap the share at 30%. Multiply by the permit reference and supply response. |

The model rounds county additions to whole units. It sums rounded counties for ADUs and missing middle, reconciles county permit coverage for cost reforms, and uses state exposure directly for transit. National results sum the states and DC when all required inputs are available. Each reform is compared separately with the reference. [Detailed methods](MODEL.md) · [Release calculations](RELEASE_NOTES.md)

## Limitations and known edge cases

Detached-home counts approximate the pool of possible properties. They do not identify binding zoning, eligible lots, or willing owners. Permit valuations omit land and other project costs. Parking costs and permit valuations use different price years. The straight-line transit buffer assumes an even distribution of housing within each tract. Fourteen withheld New York tract observations leave the Suffolk County, New York State, and national transit point estimates unavailable. [Reconstruction and coverage](DATA.md)

## Sensitivity notes

Holding Minnesota's permit baseline at **104,735**, changing five-year ADU participation from **0.3%** to **1%** to **2.5%** changes modeled additions from **5,037** to **16,803** to **42,007**. County rounding explains small differences from multiplying the statewide stock directly. With the Low assumptions, fee reduction moves ahead of missing middle. Under Default assumptions, missing middle ranks second. These cases show how assumptions affect the ranking. They carry no assigned probabilities. [Minnesota comparison (PDF)](POLICY_SCENARIO_COMPARISON.pdf)

## Intended users and appropriate use cases

A state analyst can use the comparison to identify reforms worth investigating. A local planner can check whether the assumed constraint actually applies. For example, the Minnesota ADU result makes owner interest, financing, and local eligibility worth measuring. Use permit records and completion data to assess delivery, and rent or income-restriction data to assess affordability. Several reforms may affect the same homes, so adding their individual estimates would double-count opportunities.
