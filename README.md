
# Measurement System Analysis — Crossed Gage R&R

## Project Overview

This project presents an end-to-end Measurement System Analysis
(MSA) of a simulated shaft outside diameter measurement process
using Microsoft Excel.

A crossed Gage Repeatability and Reproducibility (Gage R&R)
study was conducted using two-way random-effects ANOVA with
part–operator interaction to evaluate measurement system
performance, identify sources of variation and develop
quantitative improvement recommendations.

## Executive Dashboard

![MSA Executive Dashboard](Images/Executive_Dashboard.png)

[View the complete Executive Report (PDF)](Reports/MSA-001_Executive_Report.pdf)

## Project Objectives

- Quantify repeatability and reproducibility variation.
- Evaluate operator and part–operator interaction effects.
- Assess measurement system suitability against defined criteria.
- Identify and prioritise measurement system improvement opportunities.
- Communicate engineering findings through an executive dashboard.

## Study Design

| Parameter | Specification |
|---|---|
| Study ID | MSA-001 |
| Product | Machined steel shaft |
| Quality characteristic | Outside diameter |
| Nominal dimension | 20.000 mm |
| Upper specification limit | 20.050 mm |
| Lower specification limit | 19.950 mm |
| Measuring instrument | Digital micrometer |
| Instrument resolution | 0.001 mm |
| Number of parts | 10 |
| Number of operators | 3 |
| Repetitions | 3 |
| Total measurements | 90 |
| Study design | Balanced crossed Gage R&R |
| Analysis method | Two-way ANOVA with interaction |
| Data source | Simulated industrial measurements |

## Methodology

The project was structured into nine analytical phases:

1. Study planning and experimental design
2. Data preparation and integrity validation
3. Exploratory data analysis
4. R-chart and X-bar chart analysis
5. ANOVA and statistical hypothesis testing
6. Variance component estimation
7. Measurement system acceptance evaluation
8. Root cause investigation and corrective action planning
9. Executive reporting and dashboard development

All statistical calculations were performed in Microsoft Excel
using worksheet formulas, PivotTables and structured references.

## Key Results

| Performance Indicator | Result | Assessment |
|---|---:|---|
| Total Gage R&R % Contribution | 1.04% | Favourable |
| Total Gage R&R % Study Variation | 10.22% | Conditional |
| Total Gage R&R % Tolerance | 15.82% | Conditional |
| Number of distinct categories (ndc) | 13 | Acceptable |
| R-chart control limit violations | 0 of 30 | Favourable |
| X-bar points outside control limits | 93.33% | Favourable discrimination |
| Overall MSA assessment | Conditional | Improvement recommended |

## ANOVA Results

| Source | F-value | P-value | Decision |
|---|---:|---:|---|
| Part | 943.2599 | 3.42E-22 | Significant |
| Operator | 20.1338 | 2.56E-05 | Significant |
| Part × Operator | 4.9620 | 1.27E-06 | Significant |

All three effects were statistically significant at a
significance level of 0.05.

The part–operator interaction term was therefore retained
in the ANOVA model.

## Measurement System Variance Breakdown

| Source | Contribution to Total GRR Variance |
|---|---:|
| Operator | 57.69% |
| Part–Operator Interaction | 24.08% |
| Repeatability | 18.23% |
| Total | 100.00% |

Reproducibility accounts for 81.77% of measurement system
variance, indicating that operator-related effects represent
the primary improvement opportunity.

## Corrective Action Strategy

The investigation and improvement plan incorporates:

- Pareto analysis
- Ishikawa cause-and-effect analysis
- Root cause investigation matrix
- 5 Whys analysis
- Quantitative variance reduction targets
- Dynamic improvement scenario modelling

The proposed priorities include standardising measurement
techniques, defining measurement locations and strengthening
operator training and competency assessment.

Potential root causes require verification before corrective
actions are implemented.

## Projected Improvement Scenario

A hypothetical scenario was evaluated using an 80% reduction
in operator variance and a 70% reduction in interaction variance,
while maintaining existing repeatability performance.

| Indicator | Baseline | Projected |
|---|---:|---:|
| GRR % Study Variation | 10.22% | 6.24% |
| GRR % Tolerance | 15.82% | 9.62% |
| Distinct categories | 13 | 22 |
| GRR variance reduction | 0% | 63.01% |
| Overall assessment | Conditional | Acceptable |

These projections represent simulated improvement targets
rather than experimentally verified corrective action results.

## Engineering Conclusion

The measurement system demonstrates favourable part
discrimination and no observed R-chart control limit violations.

However, reproducibility variation and statistically significant
operator and part–operator interaction effects indicate
opportunities for improvement.

The measurement system is classified as conditionally acceptable.
Unrestricted production approval is not recommended based on
this study alone.

A follow-up Gage R&R study would be required to verify
corrective action effectiveness.

## Tools and Skills Demonstrated

- Microsoft Excel
- Measurement System Analysis (MSA)
- Gage Repeatability and Reproducibility
- Two-way ANOVA
- Statistical hypothesis testing
- Variance component analysis
- Statistical Process Control (SPC)
- PivotTables and structured references
- Pareto analysis
- Ishikawa diagrams and 5 Whys
- Corrective action planning
- Engineering dashboard development
- Technical and executive reporting

## Repository Structure

| Directory | Contents |
|---|---|
| data/ | Original simulated measurement dataset |
| analysis/ | Complete Excel analysis workbook |
| reports/ | Executive report in PDF format |
| images/ | Executive dashboard preview |

## Project Files

- [Complete Excel Analysis](analysis/MSA-001_Gage_RR_Final.xlsx)
- [Raw Measurement Dataset](data/Gage_RR_Raw_Data.xlsx)
- [Executive Report](reports/MSA-001_Executive_Report.pdf)

## Study Limitations

This project is a simulated industrial case study developed
for professional skills development and portfolio demonstration.

The results do not represent an actual manufacturing process
qualification. Physical root causes, corrective action
effectiveness, measurement bias, linearity and long-term
stability have not been independently verified.
