---
parent: PrairieLearn
layout: default
title: "final-exam"
description:  "Study Guide"
---

## 5b-f26 final exam study guide: Practice Exam 02 (final)

This guide is for students taking [**Practice Exam 02 (final)**](https://us.prairielearn.com/pl/course_instance/233626/assessment/2755871) in CMPSC 5B
(Fall 2026), the practice exam for the final. For each question on it, the
guide tells you which part of the labs, and which sections of the textbook,
teach the material you need. If a question gives you trouble, go back to that
lab section and reread the textbook section, then try the question again (you
get a fresh random version each time).

The textbook is *Computational and Inferential Thinking: The Foundations of
Data Science*, 2nd edition, free online at <https://inferentialthinking.com/>.

The practice exam covers lab06 through lab10; see the starter code repos here:

| lab | STARTER code |
|-|-|
| lab06 | <https://github.com/ucsb-cs5b-f26/STARTER-lab06> |
| lab07 | <https://github.com/ucsb-cs5b-f26/STARTER-lab07> |
| lab08 | <https://github.com/ucsb-cs5b-f26/STARTER-lab08> |
| lab09 | <https://github.com/ucsb-cs5b-f26/STARTER-lab09> |
| lab10 | <https://github.com/ucsb-cs5b-f26/STARTER-lab10> |


### How the practice exam is organized

* It has 22 questions worth 100 points in all, grouped by lab, in lab order.
* 12 questions are answered right on the PrairieLearn page (multiple choice,
  checkboxes, a number, or blocks to drag into order). They are worth 3 or 4
  points each.
* 10 questions open a Jupyter notebook in a separate tab. They take longer
  and are worth 3 to 7 points each, depending on how many parts they have.
  In the tables below they are marked **notebook**.
* Slot 9 holds two closely related questions. The exam gives you **one** of
  them, and a classmate may get the other. The table lists both.
* The practice exam does not count for a grade, and there is no time limit; however, you are *strongly encouraged* to practice with it multiple times, and time yourself to ensure that you can complete it within the alloted time of 2.5 hours (adjusted for DSP, if appropriate).

Question titles are listed as they appear on PrairieLearn, without the
"(randomized)" at the end of each one.

### Lab 6: testing a model with simulation

| # | Pts | Question | Lab and section | Textbook sections |
|---|---|---|---|---|
| 1 | 4 | lab06a: the null model and the alternative model | **Lab 6**, Section 1 *What is the Therapeutic Touch*, the part on *Emily's Experiment* (Questions 1.1 and 1.2) | [11.1 Assessing a Model](https://inferentialthinking.com/chapters/11/1/assessing-a-model), [11.3 Decisions and Uncertainty](https://inferentialthinking.com/chapters/11/3/decisions-and-uncertainty) |
| 2 | 4 | lab06b: choosing a test statistic | **Lab 6**, Section 1 (Questions 1.3 and 1.4) | [11.1 Assessing a Model](https://inferentialthinking.com/chapters/11/1/assessing-a-model), [11.3 Decisions and Uncertainty](https://inferentialthinking.com/chapters/11/3/decisions-and-uncertainty) |
| 3 | 5 | lab06c: a function for the test statistic and its observed value (**notebook**) | **Lab 6**, Section 1 (Questions 1.2, 1.5 and 1.6); **Lab 4**, Section 1 *Defining functions* for `def` and `return` | [11.1 Assessing a Model](https://inferentialthinking.com/chapters/11/1/assessing-a-model), [8 Functions and Tables](https://inferentialthinking.com/chapters/08/functions-and-tables), [3.3 Call Expressions](https://inferentialthinking.com/chapters/03/3/calls) |
| 4 | 7 | lab06e: simulating the statistic under the model and comparing with the observed value (**notebook**) | **Lab 6**, Section 1: the part on `sample_proportions` (Question 1.7), Questions 1.8 and 1.9, and the closing paragraph about comparing with 0.05 | [11.1 Assessing a Model](https://inferentialthinking.com/chapters/11/1/assessing-a-model), [11.3 Decisions and Uncertainty](https://inferentialthinking.com/chapters/11/3/decisions-and-uncertainty), [10.4 Random Sampling in Python](https://inferentialthinking.com/chapters/10/4/random-sampling-in-python), [9.2 Iteration](https://inferentialthinking.com/chapters/09/2/iteration), [9.3 Simulation](https://inferentialthinking.com/chapters/09/3/simulation) |
| 5 | 4 | lab06f: from simulated statistics to a conclusion | **Lab 6**, Section 1: the histogram after Question 1.8, Question 1.9, and the closing paragraph about comparing with 0.05 | [11.1 Assessing a Model](https://inferentialthinking.com/chapters/11/1/assessing-a-model), [11.3 Decisions and Uncertainty](https://inferentialthinking.com/chapters/11/3/decisions-and-uncertainty) |

### Lab 7: A/B testing

| # | Pts | Question | Lab and section | Textbook sections |
|---|---|---|---|---|
| 6 | 3 | lab07a: the steps of an A/B test, in order | **Lab 7**, Section 1 *A/B Testing* (Question 1.1) | [12.1 A/B Testing](https://inferentialthinking.com/chapters/12/1/ab-testing), [12 Comparing Two Samples](https://inferentialthinking.com/chapters/12/comparing-two-samples), [11.3 Decisions and Uncertainty](https://inferentialthinking.com/chapters/11/3/decisions-and-uncertainty) |
| 7 | 5 | lab07b: group means, overlaid histograms and the observed statistic (**notebook**) | **Lab 7**, Section 2 *The Great British Bake Off* (Questions 2.3, 2.4 and 2.6) | [12.1 A/B Testing](https://inferentialthinking.com/chapters/12/1/ab-testing), [8.2 Classifying by One Variable](https://inferentialthinking.com/chapters/08/2/classifying-by-one-variable), [7.2 Visualizing Numerical Distributions](https://inferentialthinking.com/chapters/07/2/visualizing-numerical-distributions), [11.3 Decisions and Uncertainty](https://inferentialthinking.com/chapters/11/3/decisions-and-uncertainty) |
| 8 | 7 | lab07c: simulating an A/B test and finding the p-value (**notebook**) | **Lab 7**, Section 2 *The Great British Bake Off* (Questions 2.7, 2.8, 2.9 and 2.10) | [12.1 A/B Testing](https://inferentialthinking.com/chapters/12/1/ab-testing), [11.3 Decisions and Uncertainty](https://inferentialthinking.com/chapters/11/3/decisions-and-uncertainty), [9.2 Iteration](https://inferentialthinking.com/chapters/09/2/iteration), [9.3 Simulation](https://inferentialthinking.com/chapters/09/3/simulation), [8.2 Classifying by One Variable](https://inferentialthinking.com/chapters/08/2/classifying-by-one-variable) |

### Lab 8: mean, SD and the Central Limit Theorem

| # | Pts | Question | Lab and section | Textbook sections |
|---|---|---|---|---|
| 9 | 5 | one of: lab08a: histogram, mean, SD and median of a skewed variable (**notebook**) | **Lab 8**, Section 1 *Normal Distributions* (Questions 1.1, 1.2 and 1.3) | [14.1 Properties of the Mean](https://inferentialthinking.com/chapters/14/1/properties-of-the-mean), [14.2 Variability](https://inferentialthinking.com/chapters/14/2/variability), [7.2 Visualizing Numerical Distributions](https://inferentialthinking.com/chapters/07/2/visualizing-numerical-distributions), [6 Tables](https://inferentialthinking.com/chapters/06/tables) |
|   |   | lab08b: mean, SD and histogram of a roughly normal variable (**notebook**) | **Lab 8**, Section 1 *Normal Distributions* (Question 1.4) | [14.3 The SD and the Normal Curve](https://inferentialthinking.com/chapters/14/3/sd-and-the-normal-curve), [14.2 Variability](https://inferentialthinking.com/chapters/14/2/variability), [7.2 Visualizing Numerical Distributions](https://inferentialthinking.com/chapters/07/2/visualizing-numerical-distributions), [5.1 Arrays](https://inferentialthinking.com/chapters/05/1/arrays) |
| 10 | 6 | lab08c: simulating the distribution of the sample mean (**notebook**) | **Lab 8**, Section 2 *Variability of the Sample Mean* (Questions 2.1, 2.2 and 2.3) | [14.5 The Variability of the Sample Mean](https://inferentialthinking.com/chapters/14/5/variability-of-the-sample-mean), [14.4 The Central Limit Theorem](https://inferentialthinking.com/chapters/14/4/central-limit-theorem), [10.3 Empirical Distribution of a Statistic](https://inferentialthinking.com/chapters/10/3/empirical-distribution-of-a-statistic), [10.4 Random Sampling in Python](https://inferentialthinking.com/chapters/10/4/random-sampling-in-python), [9.2 Iteration](https://inferentialthinking.com/chapters/09/2/iteration) |
| 11 | 3 | lab08d: the Central Limit Theorem in a simulation | **Lab 8**, Section 2 *Variability of the Sample Mean* (Question 2.4) | [14.4 The Central Limit Theorem](https://inferentialthinking.com/chapters/14/4/central-limit-theorem), [14.5 The Variability of the Sample Mean](https://inferentialthinking.com/chapters/14/5/variability-of-the-sample-mean), [10.2 Sampling from a Population](https://inferentialthinking.com/chapters/10/2/sampling-from-a-population) |
| 12 | 3 | lab08e: center and spread of two distributions of sample means | **Lab 8**, Section 2 *Variability of the Sample Mean* (Question 2.5) | [14.5 The Variability of the Sample Mean](https://inferentialthinking.com/chapters/14/5/variability-of-the-sample-mean), [14.4 The Central Limit Theorem](https://inferentialthinking.com/chapters/14/4/central-limit-theorem), [10.3 Empirical Distribution of a Statistic](https://inferentialthinking.com/chapters/10/3/empirical-distribution-of-a-statistic) |
| 13 | 3 | lab08f: more resamples at a fixed sample size | **Lab 8**, Section 2 *Variability of the Sample Mean* (Question 2.6) | [14.5 The Variability of the Sample Mean](https://inferentialthinking.com/chapters/14/5/variability-of-the-sample-mean), [10.3 Empirical Distribution of a Statistic](https://inferentialthinking.com/chapters/10/3/empirical-distribution-of-a-statistic) |
| 14 | 3 | lab08g: sample SD, population SD and SD of sample means | **Lab 8**, Section 2 *Variability of the Sample Mean* (Question 2.7) | [14.5 The Variability of the Sample Mean](https://inferentialthinking.com/chapters/14/5/variability-of-the-sample-mean), [14.2 Variability](https://inferentialthinking.com/chapters/14/2/variability), [10.2 Sampling from a Population](https://inferentialthinking.com/chapters/10/2/sampling-from-a-population) |
| 15 | 4 | lab08h: SD of sample means and the square root of the sample size | **Lab 8**, Section 2 *Variability of the Sample Mean* (Question 2.8) | [14.5 The Variability of the Sample Mean](https://inferentialthinking.com/chapters/14/5/variability-of-the-sample-mean), [14.4 The Central Limit Theorem](https://inferentialthinking.com/chapters/14/4/central-limit-theorem) |

### Lab 9: correlation and regression

| # | Pts | Question | Lab and section | Textbook sections |
|---|---|---|---|---|
| 16 | 3 | lab09a: the steps of a linear regression analysis | **Lab 9**, Question 1.0 | [15.2 The Regression Line](https://inferentialthinking.com/chapters/15/2/regression-line), [15.1 Correlation](https://inferentialthinking.com/chapters/15/1/correlation), [15.3 The Method of Least Squares](https://inferentialthinking.com/chapters/15/3/method-of-least-squares), [15.5 Visual Diagnostics](https://inferentialthinking.com/chapters/15/5/visual-diagnostics) |
| 17 | 7 | lab09b: scatter plots, standard units and the correlation coefficient (**notebook**) | **Lab 9**, Section 1 *How Faithful is Old Faithful?* (Questions 1.1, 1.3, 1.4 and 1.6) | [15.1 Correlation](https://inferentialthinking.com/chapters/15/1/correlation), [14.2 Variability](https://inferentialthinking.com/chapters/14/2/variability), [15 Prediction](https://inferentialthinking.com/chapters/15/prediction), [7 Visualization](https://inferentialthinking.com/chapters/07/visualization) |
| 18 | 7 | lab09c: the regression line, predictions and residuals (**notebook**) | **Lab 9**, Section 2 *The regression line* (Questions 2.1 and 2.2), Section 3 *Investigating the regression line* (Questions 3.1, 3.2 and 3.3) and Section 4 *How accurate are different predictions?* (Question 4.1) | [15.2 The Regression Line](https://inferentialthinking.com/chapters/15/2/regression-line), [15.3 The Method of Least Squares](https://inferentialthinking.com/chapters/15/3/method-of-least-squares), [15.5 Visual Diagnostics](https://inferentialthinking.com/chapters/15/5/visual-diagnostics), [15.6 Numerical Diagnostics](https://inferentialthinking.com/chapters/15/6/numerical-diagnostics), [5.1 Arrays](https://inferentialthinking.com/chapters/05/1/arrays), [6 Tables](https://inferentialthinking.com/chapters/06/tables) |

### Lab 10: probability and conditional probability

| # | Pts | Question | Lab and section | Textbook sections |
|---|---|---|---|---|
| 19 | 4 | lab10a: probabilities from a population of marbles | **Lab 10**, Section 2 *Icon arrays* (Questions 2.0.1 and 2.0.2) | [9.5 Finding Probabilities](https://inferentialthinking.com/chapters/09/5/finding-probabilities), [18 Updating Predictions](https://inferentialthinking.com/chapters/18/updating-predictions), [18.1 A "More Likely Than Not" Binary Classifier](https://inferentialthinking.com/chapters/18/1/more-likely-than-not-binary-classifier) |
| 20 | 4 | lab10b: conditional probabilities from a population of marbles | **Lab 10**, Section 2.1 *Conditional probability* (Questions 2.1.1 and 2.1.2) | [18.1 A "More Likely Than Not" Binary Classifier](https://inferentialthinking.com/chapters/18/1/more-likely-than-not-binary-classifier), [18.2 Making Decisions](https://inferentialthinking.com/chapters/18/2/making-decisions), [9.5 Finding Probabilities](https://inferentialthinking.com/chapters/09/5/finding-probabilities) |
| 21 | 6 | lab10c: cancer screening, contingency table and conditional probability (**notebook**) | **Lab 10**, Section 3 *Cancer screening*: 3.1 *Basic cancer statistics* (Questions 3.1.1 and 3.1.2) and 3.2 *Interpreting test results* (Question 3.2.2) | [18.2 Making Decisions](https://inferentialthinking.com/chapters/18/2/making-decisions), [18.1 A "More Likely Than Not" Binary Classifier](https://inferentialthinking.com/chapters/18/1/more-likely-than-not-binary-classifier), [8.3 Cross-Classifying by More than One Variable](https://inferentialthinking.com/chapters/08/3/cross-classifying-by-more-than-one-variable), [8.2 Classifying by One Variable](https://inferentialthinking.com/chapters/08/2/classifying-by-one-variable) |
| 22 | 3 | lab10d: cancer screening with a subjective prior (**notebook**) | **Lab 10**, Section 4 *A Subjective Prior*, 4.2 *Interpretation and Comparison* (Question 4.2.1) | [18.2 Making Decisions, "A Subjective Prior"](https://inferentialthinking.com/chapters/18/2/making-decisions#a-subjective-prior), [18.1 A "More Likely Than Not" Binary Classifier](https://inferentialthinking.com/chapters/18/1/more-likely-than-not-binary-classifier), [8.3 Cross-Classifying by More than One Variable](https://inferentialthinking.com/chapters/08/3/cross-classifying-by-more-than-one-variable) |

### Tips

**Working through the exam**

* The notebook questions take much longer than the others. If you are
  practicing against the clock, plan your time around them.
* For a notebook question, put your answers in the code cells that start
  with `#grade`, save the notebook, then come back to PrairieLearn and click
  **Save and Grade**. Most notebook questions have several `#grade` cells.
  Each is graded separately, so partial credit is possible.
* Later parts of a notebook question usually build on earlier parts, so run
  the cells in order from the top.
* When a question uses a data file, the file is already in the notebook's
  folder. Usually a provided cell loads it. If the question asks you to load
  it yourself, use `Table.read_table`. The data is a random sample, and the
  names of tables and variables change from one version to the next, so
  your numbers will not match the lab's. The method is what matters.
* A notebook question gives you two tries at each version, and the other
  questions give you one. After that you get a new random version, and you
  can keep trying as often as you like.

**Lab 6 and Lab 7: testing hypotheses**

* Be able to say what the null model claims, what the alternative claims,
  and which one you simulate under.
* A good test statistic is one where large values are evidence for the
  alternative. Which statistic that is depends on the direction of the
  alternative, so read how the question states it.
* Check whether a question asks for a proportion (such as 0.44) or a percent
  (such as 44).
* `sample_proportions(n, model_array)` returns an array of proportions that
  add up to 1, not counts.
* To build a distribution of simulated statistics, write a function that
  does one simulation and returns its statistic, then call it in a `for`
  loop and collect the results with `np.append`.
* For an A/B test, shuffle the labels by sampling **without** replacement,
  and compute the statistic from the shuffled table the same way you
  computed the observed statistic, including the order of the subtraction.
* The p-value is the proportion of simulated statistics that are at least as
  far in the direction of the alternative as the observed one. Know what a
  small p-value lets you conclude, and what it does not.

**Lab 8: mean, SD and the Central Limit Theorem**

* `np.mean`, `np.std` and `np.median` work on an array, so use `column` to
  get the array out of a table first.
* Keep three different SDs apart: the SD of the population, the SD of one
  sample, and the SD of the sample means from many samples.
* Be able to say what changes when you increase the **sample size**, and
  what changes when you increase the **number of repetitions** of the
  simulation. They are not the same thing.
* Know what the Central Limit Theorem says about the shape, the center and
  the spread of the distribution of sample means, and what kind of sample it
  needs.

**Lab 9: correlation and regression**

* To convert an array to standard units, subtract its mean and divide by its
  SD.
* The correlation coefficient `r` is the mean of the products of the two
  variables in standard units.
* In original units, the slope of the regression line is `r` times the SD of
  y divided by the SD of x, and the intercept is the mean of y minus the
  slope times the mean of x.
* A residual is the actual value minus the predicted value.
* Think about how far you can trust a prediction for an x value far outside
  the range of the data.

**Lab 10: probability**

* When every individual is equally likely to be chosen, a probability is a
  count divided by a total.
* For a conditional probability, the total is the size of the group you are
  told about, not the whole population. "The probability of A given B" and
  "the probability of B given A" are different questions with different
  totals.
* `pivot` builds a contingency table. Once you have it, each probability is
  one entry or one sum of entries divided by another.
* In the marble questions you may type your answer as a fraction, such as
  `3/13`.
