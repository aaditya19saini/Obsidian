# Probability Mass Function (PMF)

A **Probability Mass Function (PMF)** describes the probability distribution of a **discrete** random variable $X$—a random variable whose possible values can be listed (finite or countably infinite, like $0, 1, 2, \dots$). It assigns an actual probability ("mass") to each individual value $x$.

![[pmf_vs_pdf.svg]]

## Intuition: weights on a number line

Imagine placing physical weights along a number line at isolated spots $x_1, x_2, x_3, \dots$ so that the total weight equals $1\text{ kg}$:
- The weight sitting right at spot $x$ is $p_X(x) = P(X = x)$.
- Between two spots (where there are no weights), the probability is $0$.
- To find the probability of an event like $X \in \{1, 2, 3\}$, you simply **add up** the weights at those points.

This is why discrete distributions do **not** need a [[Jacobian transformation]] when relabeling outcomes: each point carries its own probability mass directly. (For continuous variables where single points have probability $0$, see [[Probability Density Function (PDF)]].)

---

## Definition and valid PMF conditions

For a discrete random variable $X$, its PMF is the function $p_X : \mathbb{R} \to [0, 1]$ defined by:

$$
p_X(x) = P(X = x)
$$

The set of values with positive probability is called the **support** of $X$:

$$
\operatorname{supp}(X) = \{x \in \mathbb{R} : p_X(x) > 0\}
$$

Any function $p(x)$ is a valid PMF if and only if it satisfies two conditions:

1. **Non-negativity (and boundedness):**
   $$
   0 \le p_X(x) \le 1 \qquad \text{for all } x \in \mathbb{R}
   $$
2. **Normalization (total probability equals $1$):**
   $$
   \sum_{x \in \operatorname{supp}(X)} p_X(x) = 1
   $$

*(Note: unlike a [[Probability Density Function (PDF)|PDF]], a PMF value $p_X(x)$ can **never** exceed $1$, because $p_X(x)$ is literally a probability.)*

---

## Computing probabilities, CDF, and expectations

- **Probability of any event $A$:**
  $$
  P(X \in A) = \sum_{x \in A \cap \operatorname{supp}(X)} p_X(x)
  $$
- **Cumulative Distribution Function (CDF):**
  $$
  F_X(x) = P(X \le x) = \sum_{t \le x} p_X(t)
  $$
  For a discrete random variable, $F_X(x)$ is a **step (staircase) function** that stays flat between support points and jumps upward by $p_X(x_i)$ at each $x_i \in \operatorname{supp}(X)$.
- **[[Expected value|Expected value]] and [[Law of the Unconscious Statistician (LOTUS)|LOTUS]]:**
  $$
  E[X] = \sum_{x} x\,p_X(x), \qquad E[g(X)] = \sum_{x} g(x)\,p_X(x)
  $$
- **[[Variance and Covariance|Variance]]:**
  $$
  \operatorname{Var}(X) = E[X^2] - (E[X])^2 = \left(\sum_x x^2 p_X(x)\right) - \left(\sum_x x\,p_X(x)\right)^2
  $$

---

## Joint, marginal, and conditional PMFs

When working with two discrete random variables $X$ and $Y$:

- **Joint PMF:** $p_{X,Y}(x, y) = P(X = x,\; Y = y)$, satisfying $p_{X,Y}(x, y) \ge 0$ and $\sum_x \sum_y p_{X,Y}(x, y) = 1$.
- **Marginal PMFs (summing out the other variable):**
  $$
  p_X(x) = \sum_{y} p_{X,Y}(x, y), \qquad p_Y(y) = \sum_{x} p_{X,Y}(x, y)
  $$
- **Conditional PMF (see [[Conditional probability]]):** For any $y$ with $p_Y(y) > 0$:
  $$
  p_{X \mid Y}(x \mid y) = P(X = x \mid Y = y) = \frac{p_{X,Y}(x, y)}{p_Y(y)}
  $$
- **[[Independence]]:** $X$ and $Y$ are independent if and only if the joint PMF factors into the product of marginals for all $(x, y)$:
  $$
  p_{X,Y}(x, y) = p_X(x)\,p_Y(y)
  $$

---

## Worked examples

### Example 1: Finite support ([[Binomial probability]])

Flip a fair coin $4$ times and let $X \sim \operatorname{Binomial}(4, 0.5)$ count the heads. Its PMF on $\{0, 1, 2, 3, 4\}$ is:

$$
p_X(k) = \binom{4}{k}(0.5)^4 = \frac{\binom{4}{k}}{16}
$$

- **Values:** $p_X(0)=\frac{1}{16},\; p_X(1)=\frac{4}{16},\; p_X(2)=\frac{6}{16},\; p_X(3)=\frac{4}{16},\; p_X(4)=\frac{1}{16}$ (and $0$ everywhere else).
- **Check total mass:** $\frac{1 + 4 + 6 + 4 + 1}{16} = \frac{16}{16} = 1$.
- **Event probability:** $P(X \ge 2) = p_X(2) + p_X(3) + p_X(4) = \frac{6 + 4 + 1}{16} = \frac{11}{16}$.

### Example 2: Countably infinite support (Geometric distribution)

Repeat independent Bernoulli trials with success probability $p \in (0, 1)$ until the first success, and let $X \in \{1, 2, 3, \dots\}$ be the trial number of that first success. Its PMF is:

$$
p_X(k) = (1 - p)^{k-1} p, \qquad k = 1, 2, 3, \dots
$$

Using the [[Geometric series]] formula $\sum_{n=0}^{\infty} r^n = \frac{1}{1-r}$ for $|r| < 1$:

$$
\sum_{k=1}^{\infty} p_X(k) = p \sum_{k=1}^{\infty} (1 - p)^{k-1} = \frac{p}{1 - (1 - p)} = 1
$$

*(Similarly, the Poisson PMF $p_X(k) = e^{-\lambda}\frac{\lambda^k}{k!}$ for $k=0,1,2,\dots$ sums to $1$ because of the $e^\lambda$ [[Taylor series]].)*

### Example 3: Finding a normalizing constant

Suppose $p_X(k) = c\,k$ for $k \in \{1, 2, 3, 4\}$ and $0$ otherwise. Find $c$ and $P(X \text{ is even})$.

1. Enforce $\sum_k p_X(k) = 1$:
   $$
   c(1 + 2 + 3 + 4) = 10c = 1 \implies c = \frac{1}{10}
   $$
2. Check $p_X(k) \ge 0$ (satisfied since $c > 0$ and $k > 0$).
3. Compute the event:
   $$
   P(X \text{ is even}) = p_X(2) + p_X(4) = \frac{2}{10} + \frac{4}{10} = \frac{6}{10} = 0.6
   $$

---

## Common mistakes

- **Confusing strict vs. inclusive inequalities:** For discrete variables, $P(X < k)$ and $P(X \le k)$ are **not** equal whenever $p_X(k) > 0$; they differ by $p_X(k)$. (By contrast, endpoints do not matter for a continuous [[Probability Density Function (PDF)|PDF]].)
- **Writing $p_X(x)$ without specifying the support:** Always state which values of $x$ have the formula (and that $p_X(x) = 0$ elsewhere).
- **Allowing $p_X(x) > 1$ or negative values:** If your normalizing constant makes any $p_X(x) < 0$ or $> 1$, the function is not a valid PMF.
- **Confusing a PMF with a CDF:** The PMF gives $P(X = x)$ (individual spike heights); the CDF gives $P(X \le x)$ (running cumulative sum).

---

## Summary

- A **PMF** $p_X(x) = P(X = x)$ applies to **discrete** random variables and outputs actual probabilities directly.
- Valid PMFs require $0 \le p_X(x) \le 1$ and $\sum_{x} p_X(x) = 1$.
- Event probabilities and expectations are computed by **summing** over the support.

---

## Related notes

- [[Probability Density Function (PDF)]] — the continuous counterpart where probability is area (integral) rather than point height.
- [[Binomial probability]] — classic finite-support PMF.
- [[Geometric series]] — proves normalization and expectations for geometric PMFs.
- [[Taylor series]] — proves normalization ($e^\lambda = \sum \lambda^k / k!$) for Poisson PMFs.
- [[Expected value]] — defines $E[X] = \sum x\,p_X(x)$.
- [[Law of the Unconscious Statistician (LOTUS)]] — computes $E[g(X)] = \sum g(x)\,p_X(x)$ directly from the PMF.
- [[Conditional probability]] & [[Independence]] — govern conditional and joint PMFs.
- [[Variance and Covariance]] — second-moment summaries built from PMFs.
- [[St. Petersburg Paradox]] — uses the geometric PMF $P(N=n) = 2^{-n}$ to produce an infinite expected payout.
