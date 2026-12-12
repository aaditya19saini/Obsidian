# St. Petersburg Paradox

The **St. Petersburg Paradox** (Nicolas Bernoulli, 1713; Daniel Bernoulli, 1738) is a coin-flipping game whose **[[Expected value|expected payout]] is infinite ($\infty$)**, yet almost nobody would pay even $₹25$ to play once.

![[st_petersburg_paradox.svg]]

## 1. The game

I toss a fair coin ($p = \frac{1}{2}$, [[Independence|independent]] tosses) until the **first Heads** appears on toss $X$, paying you $g(X) = ₹2^X$:

| Outcome | $X$ | Probability $P(X=n)$ | Payout $g(n) = ₹2^n$ |
| :--- | :---: | :---: | :---: |
| $\text{H}$ | $1$ | $1/2$ | $₹2$ |
| $\text{TH}$ | $2$ | $1/4$ | $₹4$ |
| $\text{TTH}$ | $3$ | $1/8$ | $₹8$ |
| $\text{TTTH}$ | $4$ | $1/16$ | $₹16$ |
| First H on toss $n$ | $n$ | $1/2^n$ | $₹2^n$ |

**How much would you pay to enter this game?**

---

## 2. Expected payout via [[Law of the Unconscious Statistician (LOTUS)|LOTUS]]

Since $X \sim \operatorname{Geometric}(0.5)$ has [[Probability Mass Function (PMF)|PMF]] $P(X = n) = \frac{1}{2^n}$, LOTUS gives:

$$
\mathbb{E}[2^X] = \sum_{n=1}^{\infty} 2^n \cdot \frac{1}{2^n} = \sum_{n=1}^{\infty} 1 = 1 + 1 + 1 + \cdots \implies \boxed{\mathbb{E}[2^X] = \infty}
$$

Every outcome contributes **$₹1$** to the average. For any finite entry fee $C$, $\mathbb{E}[\text{Net profit}] = \infty - C = \infty$—so pure expected value says you should pay $₹100$, $₹1\text{ lakh}$, or even $₹100\text{ crore}$!

### Why nobody actually pays much

Look at the real probabilities:

| Minimum payout | Probability |
| :---: | :---: |
| $₹2$ | $100\%$ |
| $₹4$ | $50\%$ |
| $₹8$ | $25\%$ |
| $₹16$ | $12.5\%$ |
| $₹1{,}024$ | $0.195\%$ |

There is a **$93.75\%$ chance you win $₹16$ or less**. The infinite mean is dominated by astronomically rare tails.

---

## 3. Daniel Bernoulli's solution: Expected utility

People value money nonlinearly: gaining $₹10{,}000$ when you have $₹1{,}000$ matters far more than when you have $₹10\text{ crore}$. Bernoulli modeled this with concave **logarithmic utility** $U(w) = \ln(w)$:

$$
U'(w) = \frac{1}{w} > 0, \qquad U''(w) = -\frac{1}{w^2} < 0
$$

Under $\ln(\cdot)$, exponential payouts $2^x$ grow only linearly ($x\ln 2$), so decaying probabilities $2^{-x}$ win:

```desmos-graph
left=0; right=8;
top=32; bottom=-1;
---
y=2^x|ORANGE|
y=\ln(2^x)|GREEN|
y=2^{-x}|BLUE|
```

Applying LOTUS directly to utility of payout gives a **finite** expected utility:

$$
\mathbb{E}[\ln(2^X)] = (\ln 2)\sum_{n=1}^{\infty} \frac{n}{2^n} = 2\ln 2 = \ln 4 \implies \boxed{\text{CE} = ₹4}
$$

With existing wealth $W$, the fair ticket price $C$ solves $\mathbb{E}[\ln(W - C + 2^X)] = \ln W$, so $C$ depends on your wealth (not a fixed $₹4$).

> [!proof]- Derivation of $\sum_{n=1}^{\infty}\frac{n}{2^n} = 2$ & Menger's caveat
> **Key strategic move:** Multiply $S = \sum_{n=1}^\infty \frac{n}{2^n}$ by $\frac{1}{2}$ and subtract (just like a [[Geometric series]]):
> $$
> \frac{1}{2}S = \frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \cdots = 1 \implies S = 2
> $$
> **Caveat (Menger, 1934):** Because $\ln w$ is unbounded, a game paying $e^{2^n}$ still gives $\mathbb{E}[\ln(e^{2^X})] = \infty$. Bounded utility or a finite bankroll avoids this completely.

> [!example]- Real-world caps & biased-coin boundary
> - **Finite casino bankroll ($₹2^K$ cap):** $\mathbb{E}[\text{payout}] = \sum_{n=1}^K 1 + 2^K \sum_{n=K+1}^\infty 2^{-n} = K + 1$. Even a $₹10{,}48{,}576$ cap ($K=20$) gives only **$₹21$**.
> - **Biased coin ($P(\text{Heads}) = p$):** $\mathbb{E}[2^X] = 2p\sum_{n=0}^{\infty}\bigl(2(1-p)\bigr)^n$ converges via [[Geometric series]] if and only if $p > \frac{1}{2}$.

---

## 4. Does this contradict the Law of Large Numbers?

No. The Strong Law of Large Numbers ($\bar{Y}_m \xrightarrow{\text{a.s.}} \mathbb{E}[Y]$) requires **integrability**: $\mathbb{E}[|Y|] < \infty$. Because $\mathbb{E}[2^X] = \infty$, the sample mean does not settle to a finite number—it slowly drifts to $\infty$ (roughly $\log_2 m$ after $m$ games).

---

## 5. Common mistakes & core takeaway

- **Confusing $\mathbb{E}[2^X]$ with $2^{\mathbb{E}[X]}$:** Here $\mathbb{E}[X] = 2$, yet $\mathbb{E}[2^X] = \infty \neq 4$.
- **Maximizing expected rupees instead of utility:** Because $U$ is concave,
  $$
  \boxed{\mathbb{E}[U(X)] \neq U(\mathbb{E}[X])}
  $$
  The entire distribution matters, not just its first moment.

## Related notes

- [[Expected value]] — defines expectation and why integrability ($\mathbb{E}[|X|] < \infty$) matters.
- [[Law of the Unconscious Statistician (LOTUS)]] — computes $\mathbb{E}[2^X]$ and $\mathbb{E}[\ln(2^X)]$ directly from $X$'s PMF.
- [[Probability Mass Function (PMF)]] — geometric PMF $P(X = n) = 2^{-n}$ governing the first Heads.
- [[Geometric series]] — derives $\sum n/2^n = 2$, the $K+1$ cap formula, and the $p > \frac{1}{2}$ boundary.
- [[Independence]] — coin tosses are independent across flips.
- [[Variance and Covariance]] — another example of a heavy-tailed game whose variance diverges.
