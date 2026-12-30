# Green reaction analytics

Two reactions can give the same yield while using very different amounts of solvent and catalyst. I wanted to see which experiments still looked promising once I accounted for material use and temperature alongside yield.

I analysed 750 reactions from the Open Reaction Database and shortlisted **25 reactions** with yields of at least 70% and relatively low resource use. Their median non-solvent material intensity was **55.57% lower** than that of the other reactions with enough data for comparison.

[View the analysis notebook](EnvEff.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/eevx/Green-Reaction-Analysis/blob/main/EnvEff.ipynb)

## Making experiments comparable

The dataset contains 4,489 input records across nine reaction categories, mostly Buchwald-Hartwig aminations and other N-arylations. A larger experiment can consume more material simply because it runs at a larger scale. To compare experiments on a common basis, I divided reactant, reagent and catalyst masses and solvent volume by the number of moles of aryl halide.

The number of usable records varied by question.

| Analysis | Reactions | Inclusion rule |
| --- | ---: | --- |
| Yield distribution | 750 | Reported yield |
| Temperature and yield | 746 | Recorded temperature and yield |
| Pareto analysis and shortlist | 716 | Complete values for all six comparison criteria |
| Material intensity | 616 | Positive estimated product mass and calculable material intensity |

The median reported yield was 39.93%. Six records exceeded 100% yield. I retained them in the exploratory analysis and would check the original measurements before drawing conclusions from those cases.

## Which reactions made the shortlist?

Temperature had a weak association with yield across the sample (Spearman's ρ = -0.099). Normalised solvent volume showed almost no association (ρ = 0.001). To find individual experiments worth reviewing, I needed to consider the conditions together.

I used two approaches to compare the reactions.

**Comparing trade-offs.** I looked for reactions where improving one criterion would mean giving up ground on another. The six criteria were yield, normalised reactant mass, reagent mass, catalyst mass, solvent volume and temperature. Of the 716 complete records, **116 (16.2%)** were Pareto-efficient. No other reaction in the comparison matched or improved on all six criteria while doing strictly better on at least one.

**Applying a screening rule.** For a shorter list, I went back to all 716 complete records and selected reactions with a yield of at least 70%. Solvent volume, catalyst mass and temperature each had to be at or below the sample median. The thresholds were approximately 4.68 L and 73.58 g per mole of aryl halide for solvent and catalyst respectively, and 100 °C for temperature.

That left 25 reactions. The two approaches answer different questions. The Pareto analysis highlights trade-offs, while the screening rule sets explicit limits on the conditions I'd accept for the shortlist.

## How much material went into the product?

For each reaction with a usable product mass estimate, I divided the combined mass of reactants, reagents and catalysts by the estimated product mass. I tracked solvent volume separately.

| Group | Reactions | Median grams of non-solvent inputs per gram of estimated product |
| --- | ---: | ---: |
| Shortlisted reactions | 25 | 2.44 |
| Other reactions with calculable intensity | 591 | 5.49 |

The **55.57% difference** describes these two groups. Yield affects estimated product mass and was also part of the selection rule, so the comparison partly reflects how I chose the shortlist. It doesn't establish how much material a lab would save by changing an existing process.

For a follow-up, I'd compare reactions within the same reaction family and repeat the analysis after excluding yields above 100%. Some families have very few examples, and the current measure leaves out solvent mass, energy use and toxicity.

## Running the notebook

Open the notebook in Colab and run the cells in order. It downloads the source data from Hugging Face, extracts reaction and input records, and generates the summary tables and plots. The notebook uses Python, pandas, NumPy, Matplotlib, RDKit, `ord-schema`, `requests` and `huggingface_hub`.

## Data source

[Open Reaction Database](https://github.com/open-reaction-database/ord-data) · [Source Parquet file on Hugging Face](https://huggingface.co/datasets/open-reaction-database/ord-data/blob/main/data/00/ord_dataset-00005539a1e04c809a9a78647bea649c.parquet)
