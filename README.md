# Reaction Data Analysis and Material-Efficient Reaction Screening

## Overview

This project examines experimental reaction data using yield alongside material consumption.

The analysis uses records from the **Open Reaction Database (ORD)**, focusing mainly on N-arylation and Buchwald-Hartwig reactions. The workflow cleans and structures the records, summarizes experimental conditions, normalizes material usage, and identifies reactions balancing yield with resource consumption.

The project focuses on **data analysis and reaction optimization**. Pareto efficiency and material intensity help identify reactions that are synthetically effective while using comparatively fewer resources.


## Research question

A high reaction yield does not necessarily mean that an experiment is efficient.

For example, two reactions may both give around 80% yield, while one uses considerably more catalyst and solvent than the other. Looking only at yield would make them appear equally successful.

The analysis considers several factors together:

- Reaction yield
- Reaction temperature
- Reactant, reagent and catalyst quantities
- Solvent volume
- Reaction type
- Normalized material usage
- Estimated product mass
- Material intensity
- Pareto efficiency

The central question is:

> **Which reactions provide a good combination of high yield and relatively low material consumption?**


## Dataset

The analysis was performed on a subset of ORD reaction records containing **750 reactions**.

The reaction records were stored using the ORD schema and protobuf format. The data were converted into a tabular representation for analysis.

### Basic dataset statistics

| Property | Result |
|---|---:|
| Total reactions | 750 |
| Reactions with yield | 750 |
| Reactions with product SMILES | 750 |
| Reactions with temperature | 746 |
| Total input records | 4,489 |
| Inputs with reported moles | 3,748 |
| Input SMILES successfully parsed | 4,489 |
| Reaction classification coverage | 100% |
| Reactions with solvent information | 741 |

The input structures had a **100% SMILES parsing success rate**, which made it possible to perform molecular-level calculations on the recorded compounds.

## Data cleaning and validation

Reaction records were checked for completeness before analysis.

The ORD schema contains more information than a simple reaction table. Each record can include multiple inputs, reaction roles, amounts, identifiers, products, and measurements.

Relevant fields were extracted into a pandas DataFrame and checked for:

- Missing temperatures
- Missing yields
- Missing product structures
- Missing input information
- Reaction roles
- Reported amounts
- SMILES validity
- Product molecular weights
- Solvent volumes

Inputs were grouped by their reported roles.

### Reaction roles

The most common roles in the dataset were:

| Role | Records |
|---|---:|
| Reactant | 1,500 |
| Catalyst | 1,498 |
| Reagent | 750 |
| Solvent | 741 |

Other ORD roles can also occur, but these were the main categories encountered in this dataset.


## Reaction classification

Reaction types were taken from the ORD records.

There were **9 distinct reaction types** in the dataset.

The largest groups were:

- Chloro Buchwald-Hartwig amination: **290**
- Bromo Buchwald-Hartwig amination: **262**
- Unassigned / unrecognized: **92**
- Iodo Buchwald-Hartwig amination: **76**

The remaining reaction types were much smaller.

The class imbalance matters when interpreting results. Statistics for reaction classes with few examples are descriptive and should not be treated as representative of the entire class.


## Yield and temperature

The reported yield had the following distribution:

| Statistic | Yield (%) |
|---|---:|
| Mean | 38.81 |
| Median | 39.93 |
| Standard deviation | 29.40 |
| Minimum | 0.00 |
| Maximum | 102.97 |

There were **6 reactions with reported yields above 100%**.

These values were retained during the exploratory analysis because they are part of the original experimental records, but they should be treated carefully. A reported yield above 100% is generally more likely to reflect experimental or data-recording effects than a physically meaningful yield.

Temperature was available for 746 reactions.

| Statistic | Temperature (°C) |
|---|---:|
| Mean | 107.92 |
| Median | 100 |
| Minimum | 20 |
| Maximum | 200 |

Temperature alone showed little association with yield.

The Spearman correlation between temperature and yield was:

**-0.099**

This weak relationship indicates that temperature alone does not explain yield variation across the dataset.


## Normalizing reaction quantities

Raw mass values are difficult to compare between reactions because the scale of an experiment can vary considerably.

Quantities were normalized to the number of moles of aryl halide.

The following quantities were calculated:

- Reactant mass per mol of aryl halide
- Reagent mass per mol of aryl halide
- Catalyst mass per mol of aryl halide
- Solvent volume per mol of aryl halide

This provides a consistent basis for comparing reactions.

The median normalized values were approximately:

| Quantity | Median |
|---|---:|
| Reactant mass | 441.07 g/mol aryl |
| Reagent mass | 209.68 g/mol aryl |
| Catalyst mass | 73.58 g/mol aryl |
| Solvent volume | 4.69 L/mol aryl |

Correlations between the normalized quantities and yield were also weak:

- Reactant mass per mol aryl: **Spearman = 0.12**
- Reagent mass per mol aryl: **Spearman = -0.021**
- Catalyst mass per mol aryl: **Spearman = 0.014**
- Solvent volume per mol aryl: **Spearman = 0.001**

No single experimental quantity appears to explain reaction performance across the full dataset.

## Pareto analysis

Reactions were evaluated with a Pareto-based approach rather than ranked by yield alone.

A reaction was considered Pareto-efficient when there was no other reaction that performed better across the selected objectives without being worse in the remaining ones.

The analysis identified:

**116 Pareto-efficient reactions**

which represents approximately:

**16.2% of the analytical dataset**

The Pareto frontier preserves trade-offs between yield and resource use instead of forcing every reaction into one ranking.

The share of Pareto-efficient reactions varied across reaction types:

| Reaction type | Reactions | Pareto-efficient | Percentage |
|---|---:|---:|---:|
| Bromo N-arylation | 15 | 7 | 46.67% |
| Iodo Buchwald-Hartwig | 3 | 1 | 33.33% |
| Chloro N-arylation | 9 | 2 | 22.22% |
| Bromo Buchwald-Hartwig | 242 | 47 | 19.42% |
| Chloro Buchwald-Hartwig | 283 | 34 | 12.01% |
| Iodo Buchwald-Hartwig | 76 | 6 | 7.89% |

The small sample sizes for some reaction types mean these percentages should be interpreted as observations rather than general chemical rules.


## Identifying promising reactions

For a practical shortlist, stricter conditions were applied.

Each selected reaction met these criteria:

- Yield above **70%**
- Relatively low normalized solvent usage
- Relatively low normalized catalyst usage

The resulting threshold values were based on the dataset:

```text
Yield threshold:              70%
Median normalized solvent:    4.68 L/mol aryl
Median normalized catalyst:   73.58 g/mol aryl
Median temperature:            100 °C
```
