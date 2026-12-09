# St. Petersburg Paradox

The **St. Petersburg Paradox** is a classic problem in probability and decision theory—posed by Nicolas Bernoulli in 1713 and analyzed by Daniel Bernoulli in 1738—showing why **expected monetary value alone** can fail as a guide for rational decisions.

![[st_petersburg_paradox.svg]]

## 1. The game

A fair coin ($p = \frac{1}{2}$, with [[Independence|independent]] tosses) is tossed repeatedly until the **first Heads** appears:
- If Heads appears on toss $1$, you win $₹2$.
- Every extra Tails doubles the payout, and the game ends as soon as Heads lands.

Let $X$ be the number of tosses until the first Heads ($X \sim \operatorname{Geometric}(0.5)$), with [[Probability Mass Function (PMF)|PMF]] $P(X = n) = \left(\frac{1}{2}\right)^n$ and monetary payoff $g(X) = 2^X$:

| Outcome | $X$ (tosses) | Probability $P(X=n)$ | Payout $g(n) = ₹2^n$ | Contribution $g(n)P(X=n)$ |
| :--- | :---: | :---: | :---: | :---: |
| $\text{H}$ | $1$ | $1/2$ | $₹2$ | $₹1$ |
| $\text{TH}$ | $2$ | $1/4$ | $₹4$ | $₹1$ |
| $\text{TTH}$ | $3$ | $1/8$ | $₹8$ | $₹1$ |
| $\text{TTTH}$ | $4$ | $1/16$ | $₹16$ | $₹1$ |
| $\text{TTTTH}$ | $5$ | $1/32$ | $₹32$ | $₹1$ |
| First H on toss $n$ | $n$ | $1/2^n$ | $₹2^n$ | $₹1$ |

**How much would you pay to play this game once?**

---

## 2. Expected payoff via LOTUS

Using the **[[Law of the Unconscious Statistician (LOTUS)]]** with $g(X) = 2^X$:

$$
\mathbb{E}[g(X)] = \sum_{n=1}^{\infty} g(n)\,P(X = n) = \sum_{n=1}^{\infty} 2^n \cdot \frac{1}{2^n} = \sum_{n=1}^{\infty} 1 = 1 + 1 + 1 + \cdots
$$

Therefore:

$$
\boxed{\mathbb{E}[2^X] = \infty}
$$

Every possible outcome contributes **exactly $₹1$** to the [[Expected value|expected value]], no matter how tiny its probability. If you truncate the game to the first $K$ tosses, the partial expectation is simply $\sum_{n=1}^{K} 2^n \cdot 2^{-n} = K$ rupees.

---

## 3. Where is the paradox?

By pure expected-value reasoning, for **any** finite entry fee $C$:

$$
\mathbb{E}[\text{Net profit}] = \infty - C = \infty
$$

So mathematically you should pay $₹100$, $₹1\text{ lakh}$, or even $₹100\text{ crore}$ to play once! Yet almost nobody would pay even $₹25$. Look at the actual tail probabilities:

| Minimum payout | Probability $P(g(X) \ge \text{amount})$ |
| :---: | :---: |
| $₹2$ | $100\%$ |
| $₹4$ | $50\%$ |
| $₹8$ | $25\%$ |
| $₹16$ | $12.5\%$ |
| $₹32$ | $6.25\%$ |
| $₹128$ | $1.563\%$ |
| $₹1{,}024$ | $0.195\%$ |

There is a **$93.75\%$ chance** you win **$₹16$ or less**. The infinite mean is driven entirely by astronomically rare tail outcomes (e.g., $30$ Tails in a row happens with probability $2^{-31} \approx 1$ in $2.15\text{ billion}$, pays $\approx ₹215\text{ crore}$, and contributes $₹1$ to the sum).

---

## 4. How the paradox is resolved

### A. Diminishing marginal utility (Daniel Bernoulli, 1738)

People maximize expected **utility** rather than raw rupees. Receiving $₹10{,}000$ when you have $₹1{,}000$ transforms your life far more than receiving $₹10{,}000$ when you already have $₹10\text{ crore}$. Bernoulli modeled this with logarithmic utility $U(w) = \ln(w)$, which is strictly increasing and concave (risk-averse):

$$
U'(w) = \frac{1}{w} > 0, \qquad U''(w) = -\frac{1}{w^2} < 0
$$

Under $\ln(\cdot)$, exponential payouts $2^x$ become **linear** ($x \ln 2$), allowing the decaying probabilities $2^{-x}$ to dominate:

```desmos-graph
left=0; right=8;
top=32; bottom=-1;
---
y=2^x|ORANGE|
y=\ln(2^x)|GREEN|
y=2^{-x}|BLUE|
```

Applying [[Law of the Unconscious Statistician (LOTUS)|LOTUS]] to utility of payout directly:

$$
\mathbb{E}[U(g(X))] = \sum_{n=1}^{\infty} \frac{\ln(2^n)}{2^n} = (\ln 2)\sum_{n=1}^{\infty} \frac{n}{2^n}
$$

Using the derivative identity $\sum_{n=1}^{\infty} n r^n = \frac{r}{(1-r)^2}$ (for $|r| < 1$, derived from a [[Geometric series]]) at $r = \frac{1}{2}$ gives $\sum_{n=1}^{\infty} \frac{n}{2^n} = \frac{1/2}{(1/2)^2} = 2$, so:

$$
\boxed{\mathbb{E}[\ln(2^X)] = 2\ln 2 = \ln 4}
$$

The certainty equivalent in this simplified model is $\ln(\text{CE}) = \ln 4 \implies \boxed{\text{CE} = ₹4}$.

In the full model with starting wealth $W$, the maximum acceptable entry fee $C$ solves:

$$
\mathbb{E}\bigl[\ln(W - C + 2^X)\bigr] = \ln W
$$

So the fair price depends on your wealth (about $₹4.37$ if $W = ₹100$, and around $₹10.94$ even if $W = ₹10\text{ lakh}$)—$₹4$ is not a universal constant.

> **Caveat (Menger's Super-St. Petersburg Paradox, 1934):** If utility $U(w)$ is *unbounded* (like $\ln w$), a casino could offer $e^{2^n}$ instead of $2^n$, making $\mathbb{E}[\ln(e^{2^X})] = \infty$ again. Utility alone resolves *every* variant only if utility is bounded.

### B. Finite casino bankroll

No real-world house has infinite money. If payouts are capped at $₹2^K$, the tail sums via a [[Geometric series]]:

$$
\mathbb{E}[\text{payout}] = \sum_{n=1}^{K} 2^n \cdot \frac{1}{2^n} + \sum_{n=K+1}^{\infty} 2^K \cdot \frac{1}{2^n} = K + 2^K \cdot \frac{1}{2^K} = K + 1
$$

- Cap $= ₹1{,}024$ ($K = 10$): $\mathbb{E}[\text{payout}] = \mathbf{₹11}$
- Cap $= ₹10{,}48{,}576$ ($K = 20$): $\mathbb{E}[\text{payout}] = \mathbf{₹21}$
- Cap $\approx ₹107\text{ crore}$ ($K = 30$): $\mathbb{E}[\text{payout}] = \mathbf{₹31}$

---

## 5. Does this contradict the Law of Large Numbers?

No. The Strong Law of Large Numbers ($\bar{Y}_m \xrightarrow{\text{a.s.}} \mathbb{E}[Y]$) requires **integrability**:

$$
\mathbb{E}[|Y|] < \infty
$$

Because $\mathbb{E}[2^X] = \infty$ (and $\operatorname{Var}(2^X) = \infty$; see [[Variance and Covariance]]), $Y = 2^X$ violates that hypothesis. In repeated independent plays, the sample mean $\bar{Y}_m \to \infty$ almost surely, but Feller showed it grows only logarithmically in the number of games $m$:

$$
\frac{\bar{Y}_m}{\log_2 m} \xrightarrow{P} 1
$$

Even after $m = 1{,}024$ games, the typical average winning per game is only around $\log_2(1024) = ₹10$.

---

## 6. Biased coin: when does $\mathbb{E}[2^X]$ become finite?

If the coin has $P(\text{Heads}) = p \in (0, 1)$, then $P(X = n) = (1 - p)^{n-1}p$ and:

$$
\mathbb{E}[2^X] = \sum_{n=1}^{\infty} 2^n (1 - p)^{n-1}p = 2p \sum_{n=0}^{\infty} \bigl(2(1 - p)\bigr)^n
$$

By the [[Geometric series]] convergence condition $|r| < 1$, this is finite **if and only if** $2(1 - p) < 1 \iff p > \frac{1}{2}$ (e.g., $p = 0.6 \implies \mathbb{E}[2^X] = \frac{1.2}{1 - 0.8} = ₹6$). The fair coin ($p = \frac{1}{2}$) sits directly on the divergence boundary.

---

## 7. Common mistakes & core takeaway

- **Confusing $\mathbb{E}[2^X]$ with $2^{\mathbb{E}[X]}$:** Since $X \sim \operatorname{Geometric}(0.5)$ has $\mathbb{E}[X] = 2$, it is wrong to guess $\mathbb{E}[2^X] = 2^2 = ₹4$. Because $g$ is nonlinear, $\mathbb{E}[g(X)] = \infty \neq g(\mathbb{E}[X]) = 4$.
- **Confusing $\mathbb{E}[U(X)]$ with $U(\mathbb{E}[X])$:** By concavity (Jensen's inequality), risk aversion makes:
  $$
  \boxed{\mathbb{E}[U(X)] \neq U(\mathbb{E}[X])}
  $$
  The entire probability distribution matters—not just its first moment.

---

## Related notes

- [[Expected value]] — definition of $\mathbb{E}[X]$, infinite expectations, and integrability.
- [[Probability Mass Function (PMF)]] — geometric PMF $P(X = n) = (1-p)^{n-1}p$.
- [[Law of the Unconscious Statistician (LOTUS)]] — computes $\mathbb{E}[2^X]$ and $\mathbb{E}[\ln(2^X)]$ directly from $X$'s PMF.
- [[Geometric series]] — determines convergence ($2(1-p) < 1$), gives $\sum n r^n = \frac{r}{(1-r)^2}$, and yields the capped expectation $K + 1$.
- [[Independence]] — coin tosses are independent across trials.
- [[Variance and Covariance]] — heavy-tailed payoffs where variance also diverges.
