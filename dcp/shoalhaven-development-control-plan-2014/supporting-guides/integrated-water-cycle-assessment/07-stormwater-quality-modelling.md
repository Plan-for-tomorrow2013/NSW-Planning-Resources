---
title: "7 Stormwater Quality Modelling"
document_id: shoalhaven-development-control-plan-2014/supporting-guides/integrated-water-cycle-assessment/stormwater-quality-modelling
register_id: DCP-NSW-SHOALHAVEN-2014
authoritative_url: "https://www.shoalhaven.nsw.gov.au/files/assets/public/v/1/documents/dcp/area-specific-chapters/north-bomaderry-uras/chapter-nb3-integrated-water-cycle-assessment.pdf"
---
## 7 Stormwater Quality Modelling

Pre and post development sediment and nutrient loads were modelled using MUSIC (Model for Urban Stormwater Improvement Conceptualisation), developed by the CRC for Catchment Hydrology (now eWater).

MUSIC contains algorithms based on the known stormwater runoff, pollutant generation from typical land uses and the performance characteristics of common stormwater quality treatment measures. These data are derived from research undertaken by eWater and others in Australia and overseas. To comply with Council’s  DCP,  the models have been developed using MUSIC default parameters from the 2010 DRAFT NSW MUSIC Modelling Guidelines developed by the Sydney Metropolitan Catchment Management Authority. Statistics are produced in MUSIC for the following parameters:

Flow (ML/yr) TSS - Total Suspended Solids (kg/yr) TP - Total Phosphorus (kg/yr) TN - Total Nitrogen (kg/yr) Gross Pollutants (kg/yr).

The MUSIC model does not cater for hydrocarbons or heavy metals. However, it is assumed if the total suspended solids are reduced, then any associated/attached pollutants will also be reduced.

### 7.2 Climate Data Selection

Creation of a MUSIC catchment file requires an associated meteorological data file.  CMA

(2010) recommends using data obtained from the Bureau of Meteorology’s pluviougraph rainfall station at Nowra for the period 1964 to 1970 (Rainfall Station 68076 - Nowra RAN Air).  However, that data has a mean annual rainfall value of just 874 mm and so is not suitable2. Therefore, Nowra data from 1970 to 1975 was used as that has a higher mean annual rainfall (1,191 mm). Basic rainfall and evapotranspiration statistics are in Table 21 and the time-series graph is in Figure 10.

2 Nowra’s mean annual rainfall  is 901.5 mm

#### Table 21 - Rainfall and PET statistics adopted

![Picture on page 39](images/integrated-water-cycle-assessment-page-39-2.gif)

> [Picture on page 39: a picture, saved as a picture (images/integrated-water-cycle-assessment-page-39-2.gif, 150 dpi).]

![Picture on page 39](images/integrated-water-cycle-assessment-page-39-3.gif)

> [Picture on page 39: a picture, saved as a picture (images/integrated-water-cycle-assessment-page-39-3.gif, 150 dpi).]

#### Figure 10 - Rainfall and PET Statistics

### 7.3 MUSIC Data

The DRAFT MUSIC modelling guideline states all urban residential lots and urban parklands are to be modelled as residential land use. There are other categories for sealed roads and roofs, both of which will be defined separately in the MUSIC model. The guidelines also include a category for rural residential land but, for this URA, the large lots are not considered big enough to meet the description and so the normal residential pollutant and runoff parameters have been adopted; however, the level of imperviousness was reduced appropriately. The following land uses have been adopted in the MUSIC model:

Large lot residential Standard lot residential Small lot residential Medium density / integrated residential housing Open space Sealed Roads

Sealed roads were modelled with 100% imperviousness; the adopted level of imperviousness for the other land uses are presented below.

#### Table 22 – Determination of % Imperviousness used in MUSIC

| Surface | Large Lot Residential |  | Standard Lot Residential |  | Small Lot Residential |  |
|---|---|---|---|---|---|---|
|  | Area (m2) | Directly Connected Area (m2) | Area (m2) | Directly Connected Area (m2) | Area (m2) | Directly Connected Area (m2) |
| Roof | 300 | 240 | 300 | 240 | 300 | 240 |
| Driveway/patio | 100 | 30 | 90 | 50 | 60 | 60 |
| Garage | 120 | 20 | 60 | 60 | 40 | 40 |
| Shed | 80 | 0 | 30 | 0 | 0 | 0 |
| Total Area | 1000 |  | 800 |  | 500 |  |
| Remaining Area | 400 |  | 320 |  | 100 |  |
| Total Imp Area | 600 | 290 | 480 | 350 | 400 | 340 |
| % Imperviousness | 60% | 29% | 60% | 44% | 80% | 68% |
| % Imperviousness non-roof | 7.1% |  | 22% |  | 80% |  |

| Surface | Medium Density / Integrated Residential Housing | Open Space |
|---|---|---|
|  |  | 17000189-IWCA-05 |

![Picture on page 41](images/integrated-water-cycle-assessment-page-41-1.gif)

> [Picture on page 41: a map, saved as a picture (images/integrated-water-cycle-assessment-page-41-1.gif, 150 dpi); the street names and other small labels are on the picture.]
> Words printed on the picture (title and legend, copied from the PDF):
> Connected Area Area Area
> (m2) (m2) (m2)
> Total Area 300
> Remaining Area 0
> Total Imp Area 300
> 240 25% 0%
> % Imperviousness 100% 80% 500

The table below summarises the adopted stormflow concentration parameters for the various land uses.

#### Table 23 - Storm flow concentration calibrations used in MUSIC

|  | TSS mean (log mean) | TSS std dev (log std dev) | TP mean (log mean) | TP std dev (log std dev) | TN mean (log mean) | TN std dev (log std dev) |
|---|---|---|---|---|---|---|
| Residential land | 141 (2.15) | 2.1 (0.32) | 0.25 (-0.60) | 1.8 (0.25) | 2 (0.30) | 1.55 (0.19) |
| Sealed road | 269 (2.43) | 2.1 (0.32) | 0.5 (-0.30) | 1.8 (0.25) | 2.19 (0.34) | 1.55 (0.19) |
| Roof | 20 (1.30) | 2.1 (0.32) | 0.13 (-0.89) | 1.8 (0.25) | 2 (0.3) | 1.55 (0.19) |

The pervious area characteristics have been selected based on the soil characteristics (loam

– sandy/loam) of the site and are in Table 24. They are based on the method described in Section 3.6.4 of CMA (2010).

#### Table 24 - Pervious area calibrations used in MUSIC

| Parameter | Residential | Roof | Sealed Roads |
|---|---|---|---|
| Rainfall Threshold (mm) | 1.0 | 0.3 | 1.5 |
| Soil storage capacity (mm) | 100 | N/A | N/A |

| Initial storage (% of capacity) | 30 | N/A | N/A |
|---|---|---|---|
| Field capacity (mm) | 87 | N/A | N/A |
| Infiltration capacity coefficient (mm/d) | 250 | N/A | N/A |
| Infiltration capacity exponent | 1.3 | N/A | N/A |
| Groundwater initial depth (mm) | 10 | N/A | N/A |
| Daily recharge rate (%) | 60 | N/A | N/A |
| Daily base flow rate (%) | 453 | N/A | N/A |
| Daily deep seepage rate (%) | 0 | N/A | N/A |

### 7.4 Other Assumptions

For the purpose of modelling we have assumed:

Each new lot will be developed with a house having a roof area of 300 m2 At least 80% of the roof would drain to its associated rainwater tank The remaining land on each lot has an impervious area sufficient to ensure that the total level of imperviousness equals the DCP requirement as per Table 20. Each new home would have a 4 kL rainwater tank with 2 kL of that dedicated to domestic use. The anticipated demands on that 2 kL are:

- Indoor use at 470 L/day per house (based on a four-bedroom home – toilet and laundry use -  SCA, 2012)

- Outdoor use at 55 kL/year (SCA, 2012) The bio-filtration filter media will be 700mm deep (excluding the drainage layer), have a hydraulic conductivity of 200mm/hr, and an extended detention depth of 0.3m. Vegetated swales are to be used in open spaces and large lots where possible and have a minimum base width of 1m, side slopes no steeper than 1 in 4, a depth of at least 500mm deep, and vegetation height of around 250mm. They are to have longitudinal grades between 0.5% and 4%. The wetland will include an upstream sediment basin with a minimum volume of 1,200m3.

3 Baseflow is specified as at least part of the site drains to the wetland and baseflow would enter it (CMA, 2010)

The wetland will have a notional detention time of 72 hours to drain the extended detention water volume. The bio-filtration basins should include a coarse sediment forebay to cater for an expected sediment load of approximately 0.6m3/ha/year. It is anticipated that the volume of the forebay would be sufficient so that maintenance is restricted to a quarterly basis.

### 7.5 Modelling Results

The MUSIC model was run to estimate annual pollutant loads and expected reductions for the key stormwater pollutants; the results are given in Table 25.

#### Table 25 - MUSIC Results4

![Picture on page 43](images/integrated-water-cycle-assessment-page-43-11.gif)

> [Picture on page 43: a picture, saved as a picture (images/integrated-water-cycle-assessment-page-43-11.gif, 150 dpi).]

The required target pollutant removals of 85% for Total Suspended Solids, 65% for Total Phosphorus and 45% for Total Nitrogen have all been met.

Cumulative graphs for Total Suspended Solids, Total Phosphorus and Total Nitrogen are provided in Figures, 11, 12 and 13.

4 SEEC internal reference = 17000189-Run 3

![Picture on page 44](images/integrated-water-cycle-assessment-page-44-1.gif)

> [Picture on page 44: a picture, saved as a picture (images/integrated-water-cycle-assessment-page-44-1.gif, 150 dpi).]

#### Figure 11 - Cumulative Graph of Total Suspended Solids


#### Figure 12 - Cumulative Graph of Total Phosphorus

![Picture on page 45](images/integrated-water-cycle-assessment-page-45-1.gif)

> [Picture on page 45: a picture, saved as a picture (images/integrated-water-cycle-assessment-page-45-1.gif, 150 dpi).]

#### Figure 13 - Cumulative Graph of Total Nitrogen
