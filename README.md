[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ZvonimirSK/eu-silc-desi-life-satisfaction-analysis/blob/main/life_satisfaction_analysis.ipynb)
# Education, Digital Skills, and Life Satisfaction in Europe (ANCOVA Study, 2023)

> **Editor's note (December 2026).** Re-checking this project, I found that the original model included Eurostat's "All levels" rows (the total across education groups) as a fourth education group. That counted every country twice. This version removes those rows, re-runs the analysis on 26 countries × 3 education groups (78 rows), and adds checks for the fact that digital skills is measured per country. The education finding holds and is slightly stronger. The digital-skills association is still positive but less certain than first reported. The interaction between education and digital skills, reported as non-significant before, is now borderline significant (p = .046). Results, figures and discussion below are updated.

This mini-project investigates how educational attainment (Bourdieu's cultural capital) and digital competence (van Dijk's digital divide framework) jointly relate to life satisfaction across European countries (EU-SILC & DESI 2023).
An Analysis of Covariance (ANCOVA) was used to test whether differences in life satisfaction between education levels remain significant after controlling for national digital skills.

# Theoretical Background

Bourdieu (1986) — Cultural capital in the form of education shapes access to symbolic and material resources, influencing subjective well-being.

van Dijk (2007) — Digital divide theory extends capital logic to digital participation: access, skills, and outcomes produce new social inequalities. Digital capital therefore represents an additional dimension of stratification within Bourdieu's framework.

Wallerstein (1974) — World-systems theory provides the macro-structural lens: countries differ in their integration into the "core–periphery" digital economy.
Future extensions of this analysis will test this spatial hypothesis using NUTS2 regional data.

# Research Questions & Hypotheses

| Research question                                                         | Null hypothesis (H₀)                                 | Alternative hypothesis (H₁)                                                 |
| ------------------------------------------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------- |
| RQ1. Are there differences in life satisfaction between education levels? | No mean differences across ISCED groups.             | Higher education predicts greater life satisfaction.                        |
| RQ2. Is national digital competence related to life satisfaction?         | No association.                                      | Higher *above-basic digital skills* correspond to higher life satisfaction (positive association). |
| RQ3. Does education moderate this relationship?                           | No interaction between education and digital skills. | The positive association between digital skills and life satisfaction is stronger for higher ISCED levels. |

# Methodology & Statistical Approach
Design. Cross-sectional, ecological analysis using 2023 aggregates by country × education level.
Units. 26 EU/EEA countries where both EU-SILC and DESI were available in 2023, each with three education groups (78 rows). Eurostat's "All levels" totals are kept in the saved CSV but excluded from all models.

| Variable                     | Source                    | Type                         | Description                                                    |
| ---------------------------- | ------------------------- | ---------------------------- | -------------------------------------------------------------- |
| `life_satisfaction`          | EU-SILC 2023              | Dependent variable           | Weighted index 1 = Low, 2 = Medium, 3 = High life satisfaction |
| `edu_group`                  | EU-SILC 2023              | Factor (IV)                  | Education levels (ISCED 0–2, 3–4, 5–8)                         |
| `above_basic_digital_skills` | DESI 2023                 | Covariate                    | % of population with above-basic digital skills (one value per country) |


## ANCOVA

An ANCOVA was conducted to test whether educational differences in life satisfaction persist after adjusting for national levels of digital competence.

The model specification was:

LifeSatisfaction = Education + DigitalSkills + (Education * DigitalSkills)

The interaction term was borderline significant (F(2, 72) = 3.21, p = .046), so slopes are not fully homogeneous across education groups. The main-effects model is reported below as the summary, and the within-group slopes are reported separately (see Robustness checks).

---

## Model checks

| Assumption | Test | Result | Interpretation |
|-------------|------|---------|----------------|
| Homogeneity of variance | Levene's Test | p = 0.503 | ✔ Satisfied |
| Normality of residuals | Shapiro–Wilk (main-effects model) | p = 0.007 | ⚠ Some deviation (ANCOVA fairly robust at n = 78) |
| Homogeneity of regression slopes | Interaction term | p = 0.046 | ⚠ Borderline violated: slopes differ by education group |
| Independence | Design | - | ⚠ Not fully met: the three rows of each country share one digital-skills value, so robustness checks account for country clustering |

---

## Figures

**Figure 1.** Adjusted mean life satisfaction by education (controlled for digital skills, 95% confidence intervals)
![Adjusted means by education](figures/adjusted_means_edu.png)

**Figure 2.** Digital competence and life satisfaction by education group (lines = within-group OLS fits). The slope is steepest for ISCED 0–2 and close to flat for ISCED 5–8.
![Digital skills by education](figures/digital_skills_by_edu.png)

---

# Results

Main-effects ANCOVA, n = 78 (26 countries × 3 education groups):

| Effect | F | p | partial η² | Interpretation |
|---------|---|---|-------------|----------------|
| **Education (ISCED)** | F(2, 74) = 22.42 | < 0.001 | 0.377 | Large effect – education strongly predicts life satisfaction |
| **Above-basic digital skills** | F(1, 74) = 13.79 | < 0.001 | 0.157 | Medium–large effect in OLS – but see robustness checks |
| **Model R²** | — | — | **0.44** | 44% of variance in life satisfaction explained (adjusted R² = 0.42) |

Adjusted means at the average digital-skills level (28.6%): ISCED 0–2 = 1.96, ISCED 3–4 = 2.06, ISCED 5–8 = 2.19.

## Robustness checks

Because digital skills is measured once per country, the 78 rows are not 78 independent observations. Two models account for this:

| Model | Education (ISCED 5–8 vs 0–2) | Digital skills (per percentage point) |
|---|---|---|
| OLS, country-clustered standard errors | +0.23, p < .001 | +0.005, **p = .136** |
| Mixed model, random intercept per country | +0.23, p < .001 | +0.005, **p = .017** |

Within-group slopes of digital skills: ISCED 0–2 = 0.0088 (p < .001), ISCED 3–4 = 0.0046 (p = .035), ISCED 5–8 = 0.0010 (p = .649).

---

# Discussion

H₁ (RQ1: Education differences) — Supported.
After controlling for national digital competence, mean life satisfaction differed significantly across ISCED levels (F(2, 74) = 22.42, p < .001; partial η² = .377, large). The effect holds in every robustness model. This aligns with Bourdieu's view that higher education (cultural capital) confers durable advantages reflected in higher subjective well-being.

H₁₂ (RQ2: Digital skills association) — Partly supported.
The share of citizens with above-basic digital skills was positively associated with life satisfaction in OLS (F(1, 74) = 13.79, p < .001; partial η² = .157) and in the mixed model (p = .017), but not once standard errors were clustered by country (p = .136). With only 26 independent values of digital skills, the association is best read as suggestive. In van Dijk's terms, digital competence may function as digital capital, but this data alone cannot establish it firmly.

H₁₃ (RQ3: Moderation by education) — Not supported in the hypothesised direction.
The interaction was borderline significant (p = .046), but in the opposite direction to H₁₃: the association between digital skills and life satisfaction is strongest for ISCED 0–2 and close to zero for ISCED 5–8. One reading is compensatory: in countries where digital skills are widespread, people with lower education report life satisfaction closer to that of the highly educated. Given the borderline p-value and the country-level covariate, this is a pattern to test with individual-level data, not a firm finding.

---

## Limitations and Methodological Notes
**Analytical level:** The analysis is ecological (country × education aggregates). Results describe structural relationships, not individual causation.
**Clustering:** Digital skills is a country-level value repeated across education groups, so the effective sample for that variable is 26 countries.
**Measurement:** Life satisfaction is a pseudo-interval variable (1–3), derived from categorical survey data.
**Model:** Only the *above-basic* DESI indicator was used; other digital subindices (connectivity, human capital) were not included.
**Distributional assumptions:** Normality slightly violated (Shapiro–Wilk p = .007).
**Cross-sectional design:** 2023 only; cannot capture temporal change or causality.
**Omitted variables:** Income, employment, health, and institutional trust may confound observed relationships.

These caveats are explicitly acknowledged to maintain methodological transparency.

---
# Conclusion
## EU Policy Implications

Education shows a strong and stable link with life satisfaction across Europe. The link with digital skills is positive but less certain, and appears strongest among people with lower education.
If that pattern holds in individual-level data, it supports the **EU Digital Decade** emphasis on reducing *second-level* digital divides (skills and outcomes), and suggests that digital-skills programmes may matter most for groups with less formal education.

---

## Future Directions

- Test the moderation pattern with **individual-level microdata** (e.g. EU-SILC or ESS) instead of country aggregates.
- Expand the analysis to **regional (NUTS2)** levels to test **Wallerstein's core–periphery** dynamics within Europe.
- Integrate **Luhmann's systems theory** or **Actor–Network Theory (ANT)** to conceptualise technology as an active agent in social differentiation.
- Extend the model with economic (GDP), institutional (trust), and psychological (health, autonomy) variables for a multidimensional perspective on well-being.

---

# Change log
- **December 2026:** Removed Eurostat's "All levels" aggregate from the model (it double-counted countries); re-ran all tests; added country-clustered and mixed-model robustness checks and within-group slopes; updated figures, results, discussion and conclusion. Corrected the stated R²: the original model (with "All levels") gave R² = 0.40, not 0.44.

---

# Citation
Data: Eurostat (EU-SILC 2023; DESI 2023)
Author & AI Assistance: This analysis and report were authored by Zvonimir Škrinjarić. Drafting, code refactoring, and statistical coaching were supported by an AI assistant (ChatGPT, "GPT-5 Thinking") for tasks such as: code scaffolding (pandas/statsmodels), assumption checks, effect size computation, and editorial polishing. The December 2026 correction and robustness checks were carried out with Claude (Anthropic). All data handling, model choices, interpretation, and final decisions were reviewed and validated by the author.
