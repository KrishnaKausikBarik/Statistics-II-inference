# Statistics: Concepts, Descriptions & Formulas

Quick revision notes covering **Sampling, Confidence Intervals,
Hypothesis Testing, t-tests, Chi-square tests, Correlation and
Causation**.

------------------------------------------------------------------------

## 1. Sampling

**Sampling** is the process of selecting a smaller group (sample) from a
larger group (population) to learn about the population.

### Key terms

-   **Population:** The complete group being studied.
-   **Sample:** A subset selected from the population.
-   **Sampling error:** The difference between a sample result and the
    true population value due to using a sample.

### Sampling methods

  -----------------------------------------------------------------------
  Method                              Description
  ----------------------------------- -----------------------------------
  Simple random sampling              Every member of the population has
                                      an equal chance of being selected.

  Systematic sampling                 Select every (k)-th member after
                                      choosing a starting point.

  Stratified sampling                 Divide the population into
                                      subgroups (strata), then randomly
                                      sample from each subgroup.

  Cluster sampling                    Divide the population into
                                      clusters, randomly select clusters,
                                      and study the members of selected
                                      clusters.

  Convenience sampling                Select participants who are easiest
                                      to access.
  -----------------------------------------------------------------------

**Systematic sampling interval:**

\[ k = `\frac{N}{n}`{=tex} \]

Where: - (N) = population size - (n) = required sample size - (k) =
sampling interval

------------------------------------------------------------------------

## 2. Confidence Intervals

A **confidence interval (CI)** is a range of values used to estimate an
unknown population parameter, such as the population mean.

### Standard error of the mean

\[ SE = `\frac{s}{\sqrt{n}}`{=tex} \]

Where: - (SE) = standard error - (s) = sample standard deviation - (n) =
sample size

**Description:** Standard error measures how much the sample mean is
expected to vary from sample to sample. A larger sample generally gives
a smaller standard error.

### Confidence interval for a population mean

General form:

\[ CI = `\bar`{=tex}{x} `\pm `{=tex}(`\text{critical value}`{=tex}
`\times `{=tex}SE) \]

When population standard deviation is unknown, use the t-distribution:

\[ CI = `\bar`{=tex}{x} `\pm `{=tex}t\^\*
`\left`{=tex}(`\frac{s}{\sqrt{n}}`{=tex}`\right`{=tex}) \]

Where: - (`\bar`{=tex}{x}) = sample mean - (t\^\*) = critical t-value
for the chosen confidence level and degrees of freedom - (s) = sample
standard deviation - (n) = sample size - Degrees of freedom: (df = n -
1)

**95% confidence level:** If we repeatedly take samples and calculate
intervals using this method, about 95% of those intervals will contain
the true population mean. It does not mean that the fixed interval from
one sample has a 95% probability of containing the mean.

------------------------------------------------------------------------

## 3. Hypothesis Testing

**Hypothesis testing** uses sample data to evaluate a claim about a
population.

### Types of hypotheses

-   **Null hypothesis ((H_0)):** The default claim, often stating that
    there is no difference or no relationship.
-   **Alternative hypothesis ((H_1)):** States that a difference or
    relationship exists.

### P-value

The **p-value** is the probability, assuming the null hypothesis is
true, of obtaining a result at least as extreme as the observed result.

### Decision rule

Let (`\alpha`{=tex}) be the significance level, commonly (0.05).

\[ `\text{If p-value}`{=tex} \<
`\alpha`{=tex},`\quad `{=tex}`\text{reject }`{=tex} H_0 \]

\[ `\text{If p-value}`{=tex}
`\geq `{=tex}`\alpha`{=tex},`\quad `{=tex}`\text{fail to reject }`{=tex}
H_0 \]

**Important:** A p-value is not the probability that the null hypothesis
is true.

------------------------------------------------------------------------

## 4. t-Tests

A **t-test** is a statistical test used to compare means. It is commonly
used when the population standard deviation is unknown and is estimated
from sample data.

### 4.1 One-sample t-test

**Purpose:** Checks whether one sample mean is significantly different
from a hypothesized population mean.

\[ t = `\frac{\bar{x} - \mu_0}{s/\sqrt{n}}`{=tex} \]

Where: - (`\bar`{=tex}{x}) = sample mean - (`\mu`{=tex}\_0) =
hypothesized population mean - (s) = sample standard deviation - (n) =
sample size

**Example question:** Is the average math score different from 70?

### 4.2 Independent two-sample t-test

**Purpose:** Compares the means of two separate, independent groups.

Welch's t-test (does not assume equal population variances):

\[ t = `\frac{\bar{x}_1-\bar{x}_2}`{=tex}
{`\sqrt{\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}}`{=tex}} \]

Where: - (`\bar`{=tex}{x}\_1,`\bar`{=tex}{x}\_2) = means of the two
groups - (s_1,s_2) = sample standard deviations - (n_1,n_2) = sample
sizes

**Example question:** Is the average math score different between male
and female students?

### 4.3 Paired t-test

**Purpose:** Compares two related measurements, such as two subject
scores from the same students.

First calculate the difference for each pair. Then:

\[ t = `\frac{\bar{d}}{s_d/\sqrt{n}}`{=tex} \]

Where: - (`\bar`{=tex}{d}) = mean of the paired differences - (s_d) =
standard deviation of the paired differences - (n) = number of pairs

**Example question:** Do the same students have different average math
and reading scores?

### Common t-test assumptions

-   Observations are independent (except that paired observations are
    deliberately matched).
-   The outcome is numerical.
-   For small samples, the data or paired differences should be
    approximately normally distributed.
-   Welch's independent t-test does not require equal group variances.

------------------------------------------------------------------------

## 5. Chi-Square Tests

Chi-square tests are used with **categorical data**, usually counts in
categories.

### 5.1 Chi-square goodness-of-fit test

**Purpose:** Checks whether observed category counts differ from counts
expected under a specified distribution.

\[ `\chi`{=tex}\^2 = `\sum `{=tex}`\frac{(O_i-E_i)^2}{E_i}`{=tex} \]

Where: - (O_i) = observed frequency in category (i) - (E_i) = expected
frequency in category (i) - (`\sum`{=tex}) = add the contributions
across all categories

### 5.2 Chi-square test of independence

**Purpose:** Checks whether two categorical variables are associated or
independent.

\[ `\chi`{=tex}\^2 = `\sum`{=tex}\_i `\sum`{=tex}\_j
`\frac{(O_{ij}-E_{ij})^2}{E_{ij}}`{=tex} \]

Expected frequency for each cell:

\[ E\_{ij} = `\frac{(\text{row total})(\text{column total})}`{=tex}
{`\text{grand total}`{=tex}} \]

Degrees of freedom:

\[ df = (r-1)(c-1) \]

Where: - (r) = number of rows - (c) = number of columns - (O\_{ij}) =
observed count in a cell - (E\_{ij}) = expected count in that cell

**Example question:** Is gender associated with whether a student
completed a test preparation course?

**Interpretation:** A small p-value provides evidence against the null
hypothesis of independence. Expected cell counts should generally be
sufficiently large; a common guideline is that expected counts are at
least 5.

------------------------------------------------------------------------

## 6. Correlation vs Causation

### Correlation

**Correlation** measures the direction and strength of the relationship
between two numerical variables. It does not show that one variable
causes the other.

### Pearson correlation coefficient

\[ r = `\frac{\sum (x_i-\bar{x})(y_i-\bar{y})}`{=tex}
{`\sqrt{\sum (x_i-\bar{x})^2 \sum (y_i-\bar{y})^2}`{=tex}} \]

The correlation coefficient (r) ranges from (-1) to (+1).

  Value        Interpretation
  ------------ -------------------------------------
  (r=+1)       Perfect positive linear correlation
  (0\<r\<1)    Positive linear correlation
  (r=0)        No linear correlation
  (-1\<r\<0)   Negative linear correlation
  (r=-1)       Perfect negative linear correlation

-   **Positive correlation:** Both variables tend to increase or
    decrease together.
-   **Negative correlation:** As one variable increases, the other tends
    to decrease.
-   **Zero correlation:** No linear relationship is detected. A
    non-linear relationship may still exist.

### Causation

**Causation** means that a change in one variable produces a change in
another variable.

A randomized controlled experiment can provide strong evidence of
causation: 1. Randomly assign participants to treatment and control
groups. 2. Apply the treatment to the treatment group. 3. Measure the
outcome in both groups. 4. Compare the outcomes.

Random assignment helps reduce the influence of confounding variables.

**Important principle: Correlation does not imply causation.** Two
variables may move together because of a third variable, coincidence, or
another explanation.

------------------------------------------------------------------------

## 7. Quick Revision Table

  -----------------------------------------------------------------------
  Question                            Statistical method
  ----------------------------------- -----------------------------------
  How should a sample be selected?    Sampling method

  What range may contain the          Confidence interval
  population mean?                    

  Does one sample mean differ from a  One-sample t-test
  reference value?                    

  Do two independent group means      Independent t-test
  differ?                             

  Do two related measurements differ? Paired t-test

  Do observed category counts fit an  Chi-square goodness-of-fit
  expected distribution?              

  Are two categorical variables       Chi-square test of independence
  associated?                         

  How strongly do two numerical       Correlation
  variables move together?            

  Does one variable cause a change in Causal experiment or suitable study
  another?                            design
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Key Reminders

-   **Sample mean** ((`\bar`{=tex}{x})) is calculated from sample data.
-   **Population mean** ((`\mu`{=tex})) is the true mean of the entire
    population; (`\mu`{=tex}\_0) is a hypothesized value used in a
    one-sample test.
-   **Standard deviation** describes the spread of individual
    observations.
-   **Standard error** describes the variability of a sample statistic,
    such as the sample mean.
-   **t-tests** compare means.
-   **Chi-square tests** work with categorical frequency counts.
-   **Correlation** measures association; it does not establish
    causation.
-   **Statistical significance** does not automatically mean practical
    importance.
