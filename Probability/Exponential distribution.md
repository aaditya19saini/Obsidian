# Exponential distribution

The exponential distribution models a nonnegative waiting time when events occur at a constant rate in a Poisson process.
The chance of waiting a long time falls exponentially.

Suppose calls arrive at an average rate of one every five minutes in such a process.
The rate is $\lambda=0.2$ calls per minute, and the probability of waiting more than ten minutes is $e^{-0.2\cdot10}=e^{-2}\approx0.135$.

## Definition

If $X\sim\operatorname{Exp}(\lambda)$ with $\lambda>0$, its probability density is

$$
f_X(x)=\begin{cases}
\lambda e^{-\lambda x}, & x\ge0,\\
0, & x<0.
\end{cases}
$$

- $x$ is a possible waiting time.
- $\lambda$ is the event rate per unit time.
- $e^{-\lambda x}$ gives the probability of waiting longer than $x$ for $x\ge0$.

The density is a height. Probabilities come from area under the curve, as in [[Probability Density Function (PDF)]].

```desmos-graph
left=0; right=20;
top=0.25; bottom=-0.02;
---
y=0.2e^{-0.2x}|BLUE|
```

## Probabilities and mean

For $x\ge0$, the cumulative probability and remaining tail are

$$
F_X(x)=P(X\le x)=1-e^{-\lambda x}
$$

$$
\boxed{P(X>x)=e^{-\lambda x}}.
$$

The mean waiting time is $E[X]=1/\lambda$.
At $\lambda=0.2$ per minute, this is $5$ minutes.

## Memorylessness

For $s,t\ge0$,

$$
P(X>s+t\mid X>s)=P(X>t).
$$

If you have already waited five minutes for a call, the probability of waiting another five minutes is the same as it was at the start.
This follows from the ratio $e^{-\lambda(s+t)}/e^{-\lambda s}=e^{-\lambda t}$.

## Common mistakes

- Treating $\lambda$ as the mean. The mean is $1/\lambda$.
- Treating $f_X(x)$ as $P(X=x)$. For this continuous distribution, the probability at a single point is zero.
- Assuming any waiting time is exponential. The model assumes a constant event rate and independent increments for the underlying Poisson process.

## Related notes

- [[Exponential function]] — explains the decay factor $e^{-\lambda x}$.
- [[Probability Density Function (PDF)]] — explains how areas give probabilities.
- [[Conditional probability]] — provides the rule used to show memorylessness.
- [[Expected value]] — defines the mean waiting time.
