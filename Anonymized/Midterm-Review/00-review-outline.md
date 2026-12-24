# PSE Midterm Review Outline

Course: STA219 - Probability and Statistics for Engineering (PSE), Fall 2026. Prepared on October 27, 2026.

This outline organizes the material to review before the midterm. The lecture slides define the content, and Assignments 1-4 provide the main practice problems. The four planned study documents at the end will use the same topic structure.

## 1. Exam Format and Scope

| Item | Confirmed requirement |
| --- | --- |
| Date and time | Saturday, October 31, 2026, 10:00 a.m.-12:00 p.m., China Standard Time (UTC+08:00) |
| Location | Teaching Building 1, Rooms 326/327; individual room and seat assignments will be announced the day before the exam |
| True/false | 6 questions, 2 points each, 12 points total |
| Fill in the blank | 6 questions, 3 points each, 18 points total |
| Long-answer problems | 6 questions, 10-15 points each, 70 points total |
| Materials | Closed book; bring your own calculator; borrowing another student's calculator is prohibited |
| Formulas and normal probabilities | No formula sheet will be provided. Necessary standard normal probability values will be provided. |
| Coverage | All of Chapters 1 and 2, followed by Chapter 3 through the slide labeled **Page 58**, inclusive |

The scope and exam format come from the instructor's October 26 announcement and the screenshots supplied in this chat. The formula policy comes from the instructor's October 14 message.

### Exact cutoff in the current lecture file

In the current Chapter 3 file, printed slide **Page 58 is document page 66**. It contains Example 3.14, which applies a normal approximation with continuity correction to a binomial count. Therefore, the central limit theorem (CLT), normal approximation to the binomial distribution, continuity correction, and that example are all included.

Printed Page 59, document page 67, begins the detailed treatment of maximum and minimum distributions. That material, the subsequent multivariate normal distribution section, and Chapter 4 are beyond the announced cutoff. Recognizing a minimum or maximum in a model, such as a piecewise profit function, can still support an earlier method; it does not require studying the later distribution formulas.

## 2. Primary Sources and Reading Order

| Source | Reading range | Main use |
| --- | --- | --- |
| Chapter 1 - Basic Ideas in Probability | Entire file | Events, counting, conditional probability, Bayes' rule, and independence |
| Chapter 2 - Random Variables and Distributions | Entire current file, including Jensen's inequality and its application | Single-variable distributions, moments, and transformations |
| Chapter 3 - Joint Distributions | Through printed Page 58, document page 66, inclusive | Joint distributions, dependence, conditional expectation, sums, and normal approximations |
| Assignment 1 | Questions 1-9 | Probability models and event calculations |
| Assignment 2 | Questions 1-8 | Constructing distributions, moments, and waiting-time models |
| Assignment 3 | Questions 1-10 | Normal probabilities, transformations, and joint distributions |
| Assignment 4 | Questions 1-9 | Dependence, conditional expectation, convolution, and the CLT |

Use the original assignment statements as the problem source. Existing assignment write-ups can help check an attempt, but their derivations and answers should be verified when preparing the review documents. Downloaded repositories and MA212 papers are supplementary sources for gaps or extra practice.

Some Assignment 2 references use older Chapter 2 "Part 1/Part 2" filenames or example numbering. Locate the corresponding topic and example in the current combined Chapter 2 file when following those references.

Assignment references below use **A1-Q4** to mean Assignment 1, Question 4. There are **36 main assignment questions**, plus their subparts.

## 3. Chapter 1: Basic Ideas in Probability

### 3.1 Events and Probability Rules

- Review random experiments, sample points, sample spaces, and events.
- Translate verbal statements into unions, intersections, complements, and differences; use De Morgan's laws.
- Recall the probability axioms, complement rule, monotonicity, addition rule, and inclusion-exclusion principle.
- Compute probabilities of "neither," "at least one," "exactly one," and overlapping events.

Practice anchors: **A1-Q1-Q2**. Slide anchor: Section 1.1.

### 3.2 Counting and Geometric Probability

- Choose a sample space whose outcomes are equally likely under the stated sampling mechanism.
- Use the addition and multiplication principles; distinguish ordered and unordered selections, with and without replacement.
- Count selections subject to pairing or matching constraints, and use complements when they simplify the count.
- Draw a region and calculate an area or length ratio for geometric probability; understand how the meaning of "random" affects the model.

Practice anchors: **A1-Q3-Q6**. Revisit the birthday, matching, meeting-time, and Bertrand examples in Section 1.2.

### 3.3 Conditional Probability and Bayes' Rule

- Use the definition of conditional probability, the multiplication rule, and the chain rule.
- Identify a partition and apply the law of total probability.
- Distinguish prior probabilities, likelihoods, and posterior probabilities in Bayes' rule.
- Model the information-generating process carefully, especially in the two-child and Monty Hall examples.

Practice anchors: **A1-Q2(3), A1-Q7-Q8**. Slide anchor: the conditional probability and Bayes material in Section 1.3.

### 3.4 Independence and Reliability

- Distinguish independence from mutual exclusivity, and pairwise independence from mutual independence.
- Check independence using the appropriate probability equalities, including events involving complements.
- Understand conditional independence and the role it plays in the slides' naive Bayes example.
- Translate a component diagram into a system-working event; use conditioning when a shared component makes a direct decomposition difficult.

Practice anchor: **A1-Q9**. Use the slide examples for pairwise independence and conditional independence as additional conceptual checks.

## 4. Chapter 2: Random Variables and Distributions

### 4.1 Describing a Random Variable and Its Moments

- Define a random variable and its support. Distinguish a probability mass function (PMF), probability density function (PDF), and cumulative distribution function (CDF).
- Check nonnegativity and normalization; convert between a distribution description and event probabilities.
- Review CDF limits, monotonicity, right-continuity, jumps, and interval endpoints.
- Calculate expectations, second moments, variances, and standard deviations; apply linearity of expectation and the rules for affine transformations.
- Construct a distribution from a stopping rule, including its final or truncated case, before calculating a moment.

Practice anchors: **A2-Q1-Q4**. Slide anchor: Section 2.1.

### 4.2 Common Discrete Distributions and Waiting Times

- For Bernoulli, binomial, geometric, and Poisson distributions, review the model, support, parameters, PMF, expectation, and variance.
- Distinguish a count in a fixed number of trials from the number of trials until the first success; keep the geometric support convention explicit.
- Derive or reproduce the assigned arguments for the Poisson mode, including the possible tie when its parameter is an integer.
- Apply the Poisson approximation to a binomial count, translating the original profit or count condition into the correct integer event first.
- Connect Poisson arrival counts, exponential waiting times, and geometric waiting counts; track time units and parameter conversions.

Practice anchors: **A2-Q1-Q3, A2-Q5-Q8**. Slide anchors: Section 2.2 and the exponential distribution material in Section 2.3.

### 4.3 Common Continuous Distributions and Normal Calculations

- For uniform, exponential, and normal distributions, review the support, density, distribution function, parameters, expectation, and variance.
- Understand the memoryless property of exponential and geometric waiting times.
- Standardize a normal variable, use normal symmetry and tail probabilities, and solve backward for a cutoff or an unknown parameter.
- Distinguish a variance parameter from a standard deviation, and convert a verbal condition into an event before using normal probabilities.

Practice anchors: **A2-Q7-Q8, A3-Q1-Q3**. Slide anchor: Section 2.3.

### 4.4 Transformations, Expectations of Functions, and Jensen's Inequality

- Derive a transformed PMF by collecting all original values with the same image.
- For continuous transformations, find the new support first; use a CDF argument or a monotone change-of-variable formula with the absolute derivative.
- Handle decreasing and nonmonotone transformations, including absolute values and squares, with all relevant branches.
- Calculate an expectation of a function directly from the original distribution, including area or profit functions.
- Review the probability integral transform and the inverse-CDF identity introduced in Chapter 2, including their continuity and invertibility conditions.
- Recognize convexity and concavity, apply Jensen's inequality in the correct direction, and follow its use in proving nonnegativity of Kullback-Leibler (KL) divergence in the slides.

Practice anchors: **A3-Q4-Q7**. Slide anchor: Section 2.4. The inverse-CDF identity is included here even though the separate simulation chapter is beyond the exam scope.

## 5. Chapter 3: Joint Distributions Through Printed Page 58

### 5.1 Joint, Marginal, and Conditional Distributions

- Review the definitions and properties of a joint CDF, joint PMF, and joint PDF.
- Normalize a joint distribution and obtain marginals by summing or integrating over the other variable.
- Draw the support and intersect it with an event region before choosing integration limits; write piecewise results when the limits change.
- Obtain conditional distributions from a joint distribution and a marginal, or reconstruct a joint distribution from a conditional and a marginal.
- Calculate rectangle probabilities from a joint CDF and probabilities over nonrectangular regions from a joint density.

Practice anchors: **A3-Q8-Q10**. Slide anchor: Section 3.1, printed Pages 1-19.

### 5.2 Independence, Covariance, and Correlation

- Test independence using factorization over the full support, rather than at a few selected points.
- Calculate expectations of functions of two variables, including the product needed for covariance.
- Use covariance identities to calculate variances and covariances of linear combinations.
- Interpret the correlation coefficient, its range, its sign, and the distinction between independence and zero covariance.
- Follow the best linear prediction argument in the slides: minimize mean squared error (MSE) and relate the remaining error to correlation.

Practice anchors: **A4-Q1-Q4**. Slide anchor: the independence, covariance, correlation, and linear prediction material in Section 3.2, printed Pages 20-38.

### 5.3 Conditional Expectation and Total Expectation

- Calculate a conditional expectation from a conditional distribution.
- Distinguish a conditional expectation at a fixed conditioning value from the conditional expectation viewed as a random variable.
- Apply the law of total expectation, including a recursive setup when the experiment can restart.
- Build a piecewise payoff function and average first over one variable, then over the other.

Practice anchor: **A4-Q6**. Slide anchor: Section 3.2, printed Pages 39-42, including the trapped-miner example. A4-Q6 uses these methods; its similar store example later in Chapter 3 does not extend the reading cutoff.

### 5.4 Sums and Exact Distribution Results

- Derive the distribution of a sum using a CDF argument, continuous convolution, or discrete convolution, with limits determined by the support.
- Derive the triangular density for a sum of independent uniform variables.
- Review sums of independent exponential waiting times and the integer-shape Gamma distribution derived in the slides.
- Use the exact distribution of a linear combination of independent normal variables; add means and correctly weighted variances.
- Review the sum of independent Poisson variables and distinguish this result from an arbitrary weighted sum.

Practice anchors: **A4-Q5, A4-Q7**. Slide anchor: Section 3.3, printed Pages 43-50.

### 5.5 Central Limit Theorem and Normal Approximation

- State the CLT for independent and identically distributed (i.i.d.) variables with finite mean and finite positive variance.
- Standardize a sum or sample mean using the appropriate mean and standard deviation; distinguish an exact normal result from an approximation.
- Use the CLT for a total lifetime, load, size, or demand, and work backward from a probability requirement to a capacity.
- Compare binomial, Poisson, and normal models for a count; use the lecture guidance on when an approximation is suitable.
- Apply continuity correction after translating strict or inclusive inequalities into the correct integer event.
- Treat sample-size rules of thumb as guidance and state the assumptions needed for the approximation.

Practice anchors: **A4-Q8-Q9**. Slide anchors: printed Pages 51-58, especially the disk-space example and Example 3.14. When an assignment leaves independence implicit, state the assumption required before using variance addition or the i.i.d. CLT.

## 6. Practice Coverage Beyond the Assignment Questions

The assignments provide the main computational practice. Supplement them with short questions from the slides on probability axioms, CDF properties, density versus probability, kinds of independence, Jensen's inequality, correlation, conditional expectation, and the assumptions behind exact and approximate normal results.

Keep the in-scope lecture derivations in the complete review, including distribution moments, transformation rules, convolution, sums of exponentials, Jensen's inequality and KL divergence, and the interpretation of correlation through linear prediction. Hypergeometric, negative binomial, and beta distributions receive only the recognition-level treatment given in the slides; the Gamma waiting-time result receives the fuller treatment explicitly derived in Chapter 3.

For true/false practice, justify a true statement with its conditions and reject a false statement with a reason or counterexample. For fill-in-the-blank practice, emphasize support, parameters, moments, endpoints, and standardization. For long answers, practice the complete chain from model and assumptions to setup, calculation, and interpretation.

## 7. Planned Markdown Documents

All four documents will be written in **en-US**, saved in this `Midterm-Review` directory, and aligned with this scope. The filenames below describe the planned deliverables.

| Planned file | Purpose and contents |
| --- | --- |
| `01-core-concepts.md` | A concise memory aid containing essential definitions, formulas, conditions, distribution summaries, method choices, and common mistakes. It is for preparation before the closed-book exam. |
| `02-complete-review.md` | A complete explanation of the outlined material, with intuition, relevant derivations, worked examples, slide references, and connections between topics. |
| `03-core-practice.md` | A compact selection of representative assignment questions or subparts, plus a small number of slide-based conceptual checks for coverage gaps. Questions come first, followed by concise answers and references to fuller solutions. |
| `04-complete-practice.md` | All 36 main questions from Assignments 1-4, with their subparts, stable source IDs, and verified worked solutions. Add clearly labeled slide-based questions where the assignments leave a gap, plus a mixed timed set matching the announced question counts and point totals. |

Use shared topic headings across the documents and preserve assignment IDs such as `A3-Q6(2)`. Keep any added or adapted question clearly distinguished from an original assignment question. Reproduce a system diagram accurately when it is needed to define a problem.

## 8. Suggested Review Sequence and Readiness Checks

1. Review Chapter 1 and redo the event, counting, conditioning, and reliability problems.
2. Review Chapter 2, reconstruct the main distribution formulas from memory, and redo the moments, normal, and transformation problems.
3. Review joint distributions, support regions, independence, covariance, correlation, and conditional expectation.
4. Review convolution, exact sums, the CLT, and continuity correction; finish the corresponding Assignment 4 problems.
5. Complete mixed conceptual and computational practice under closed-book conditions, using the allowed calculator and only the normal probability values needed for the questions.

Before the exam, check that you can choose a method without seeing the topic label, state its assumptions, write the support or event correctly, carry out the calculation, and check the result. Pay particular attention to conditioning mechanisms, missing transformation branches, independence assumptions, variance versus standard deviation, exact versus approximate normality, and integer endpoints in continuity correction.

Long-answer problems account for 70% of the points. Build fluency in complete solutions while retaining short, precise definitions and counterexamples for the remaining 30%.
