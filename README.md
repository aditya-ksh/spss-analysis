# Statistical Analysis with SPSS

Statistical analysis from my MSc Business Analytics at the University of Galway, carried out in IBM SPSS Statistics.

The main piece is a report on what relates to stress and life satisfaction, using survey responses from 439 people.

**[Read the report (PDF)](report/perceived-stress-and-life-satisfaction.pdf)**

## Key findings

| Question | Test | Result |
|---|---|---|
| Does age predict perceived stress? | Linear regression | Yes, but only slightly. Older people reported a little less stress (β = -0.127, p = .008), and age explained 1.6% of the variation. |
| Do smokers and non-smokers differ in life satisfaction? | Independent samples t-test | No significant difference (p = .211). |
| Does stress differ by marital status? | One-way ANOVA | Yes, with a small effect (F(7, 425) = 2.749, p = .008, η² = .043). Average stress was highest among separated people and lowest among widowed people. |
| Does life satisfaction differ by age group and sex? | Two-way ANOVA | No significant effect of age group (p = .296), sex (p = .062) or the two combined (p = .681). |
| Is optimism related to life satisfaction? | Pearson correlation | Yes. More optimistic people tended to be more satisfied with life (r = .483, p < .001). |

These results show relationships, not causes.

The full SPSS output is in [assignment-output.spv](outputs/assignment-output.spv).

## Other analyses

These are my SPSS outputs from weekly class exercises.

| Output | Methods |
|---|---|
| [Descriptives and normality](outputs/01-descriptives-and-normality.spv) | Frequencies, descriptive statistics, normality tests |
| [Group comparisons and regression](outputs/02-group-comparisons-and-regression.spv) | Reliability analysis, chi-square, t-tests, one-, two- and three-way ANOVA, logistic regression |
| [Non-parametric tests](outputs/03-non-parametric-tests.spv) | Chi-square goodness of fit, McNemar, Cochran's Q, Cohen's kappa, Mann-Whitney U, Wilcoxon signed-rank, Friedman |
| [Mixed ANOVA](outputs/04-mixed-anova.spv) | Changes over time compared between two types of class |
| [MANOVA](outputs/05-manova.spv) | Three marketing strategies compared on sales, customer satisfaction and retention |
| [ANCOVA](outputs/06-ancova.spv) | Sales performance by training programme, controlling for prior experience |

## Opening the files

The report opens in any browser. The `.spv` files need IBM SPSS Statistics.

The datasets were provided for class, so they aren't included here.
