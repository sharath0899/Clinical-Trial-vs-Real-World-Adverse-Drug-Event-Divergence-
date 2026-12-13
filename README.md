# Semaglutide | Descriptive analysis of selected FAERS reaction terms

**Correction to the analysis accompanying the [April 2026 preprint](https://doi.org/10.5281/zenodo.19502667).** The original FAERS-minus-trial comparisons, rankings and interpretations of over- or under-reporting should not be used. Trial percentages count participants with an event among participants in an arm. The FAERS calculation divides a reaction count by the sum of nine selected counts. A report may include several reactions. Subtracting these quantities cannot estimate a risk difference. The hard-coded trial inputs also lack a traceable study, arm, numerator and denominator for each value.

## Reproduce the descriptive table

Open [the notebook](notebooks/semaglutide.ipynb) in Python 3 from the repository root or notebooks directory and run all cells. It reads only [the archived aggregate counts](notebooks/semaglutide_faers_filtered.csv) and uses the standard library. Nausea accounts for 862 of 3,222 selected counts (26.8%). This fraction depends on the choice of terms. It cannot estimate incidence, patient prevalence, the proportion of all FAERS reports or causality.

## Scope and provenance

The [historical notebook](https://github.com/sharath0899/Clinical-Trial-vs-Real-World-Adverse-Drug-Event-Divergence-/blob/1f5b406f78c3f3424f178f18a0ed8e2b5b8fcdcf/notebooks/semaglutide.ipynb) requested the top 100 exact reaction terms from openFDA drug/event for patient.drug.medicinalproduct:"SEMAGLUTIDE". It lowercased terms and filtered against a 12-term list before a later synonym replacement. Nine terms remained. Complete synonym coverage cannot be assumed. There was no date or suspect-role restriction in that query. The extraction date and unique case count cannot be recovered from this CSV. A live query may change.

The files semaglutide_rct_data.csv and semaglutide_phase3_divergence_results.csv are retained for historical traceability only. They are excluded from the corrected analysis. Future trial summaries should give individual study, population, dose, observation window, event definition, table and arm-specific n/N separately.
