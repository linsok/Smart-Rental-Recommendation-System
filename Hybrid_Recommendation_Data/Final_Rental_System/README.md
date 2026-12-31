# Final Rental Recommendation System

## Project Overview

An academic rental recommendation prototype developed
entirely within Google Colab using Content-Based Filtering,
Collaborative Filtering, Hybrid Recommendation, and
preference-based cold-start recommendation.

## Dataset and User Profiles

- Rental properties: 99,403
- Simulated historical users: 5,000
- Training interactions: 200,000
- Testing interactions: 50,000
- CF-supported properties: 19,894
- Eligible ranking evaluation users: 4,801
- Training/testing interaction overlap: 0

## Recommendation Architecture

Existing users can receive CBF, CF, Hybrid, or explicit
preference-based recommendations.

New users receive preference-based recommendations without
requiring historical interaction data.

The base Hybrid model combines normalized CBF and CF
scores using equal weights. Unsupported CF properties
receive a neutral-imputed score rather than a fabricated
rating prediction.

## Functional Validation

- Selected previous test suites: 15
- Recorded previous test scenarios: 332
- Passed previous scenarios: 332
- Final end-to-end user journeys: 12
- Final individual journey checks: 204
- Passed final journey checks: 204

Functional scenarios may overlap and do not represent
independent recommendation accuracy experiments.

## Research Evaluation

The corrected research experiment is retained as the
primary recommendation accuracy evaluation.

Consult the Research_Evaluation directory for actual
Matrix Factorization metrics, Top-K recommendation
metrics, hit-rate summaries, and original-versus-corrected
experiment comparisons.

The Hybrid model demonstrated stronger comparative
ranking performance in the corrected experiment.
However, absolute ranking accuracy remains limited.

## Research Limitations

Historical rental listings do not establish current
property availability. User interaction data was simulated.

The corrected experiment was designed after inspecting
the original evaluation and is not an independent,
untouched final test.

Cold-start scoring and optional keyword re-ranking have
not been independently validated using real-user
satisfaction data.

## Reproducibility

Original trained models and source datasets remain in
Hybrid_Recommendation_Data.

The original_model_file_inventory.csv file records
source file locations and SHA-256 fingerprints.

The runtime_environment.json file records package versions.

Run notebooks 01 through 05 in their documented order
when reproducing the complete research workflow.

The saved result artifacts do not replace the source
notebooks or trained models.

## Final Status

Functional system readiness: True

Artifact creation time (UTC): 2026-11-28T19:53:21.329671+00:00
