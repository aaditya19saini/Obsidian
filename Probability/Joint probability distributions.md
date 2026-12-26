# Joint probability distributions

A joint distribution tells us how probability is shared across **two or more random variables together**.

## Start with a table

Let $X$ and $Y$ each take values 0 or 1. Suppose their joint probabilities are

| | $Y=0$ | $Y=1$ | Total |
|---|---:|---:|---:|
| $X=0$ | 0.1 | 0.2 | 0.3 |
| $X=1$ | 0.3 | 0.4 | 0.7 |
| Total | 0.4 | 0.6 | 1 |

The cell 0.4 means $P(X=1,Y=1)=0.4$.

The row total 0.7 means $P(X=1)=0.7$, whatever $Y$ is.

## Joint PMF

For discrete variables,

$$
\boxed{p_{X,Y}(x,y)=P(X=x,Y=y)}
$$

Each cell is nonnegative, and all cells sum to 1.

To get a marginal PMF, sum over the other variable.

$$
p_X(x)=\sum_y p_{X,Y}(x,y)
$$

For the table,

$$
P(X=1)=0.3+0.4=0.7
$$

## Conditional probability

Once we know $X=1$, only the second row matters.

$$
P(Y=1\mid X=1)=\frac{0.4}{0.7}=\frac47
$$

In general, when $p_X(x)>0$,

$$
p_{Y\mid X}(y\mid x)=\frac{p_{X,Y}(x,y)}{p_X(x)}
$$

## Independence

If $X$ and $Y$ are independent, then

$$
p_{X,Y}(x,y)=p_X(x)p_Y(y)
$$

In the table, $P(X=1)P(Y=1)=0.7(0.6)=0.42$.

The joint probability is 0.4, so these variables are dependent.

## Continuous variables

For a joint density $f_{X,Y}(x,y)$, probability comes from integrating over a region $A$.

$$
P((X,Y)\in A)=\iint_A f_{X,Y}(x,y)\,dx\,dy
$$

Integrating out one variable gives the marginal density.

$$
f_X(x)=\int_{-\infty}^{\infty}f_{X,Y}(x,y)\,dy
$$

## Worked density example

Suppose $f_{X,Y}(x,y)=2$ on $0<y<x<1$ and zero elsewhere.

The triangle has area $1/2$, so the total probability is $2(1/2)=1$.

For fixed $x$ between 0 and 1, $y$ runs from 0 to $x$.

$$
f_X(x)=\int_0^x 2\,dy=2x
$$

For fixed $y$ between 0 and 1, $x$ runs from $y$ to 1.

$$
f_Y(y)=\int_y^1 2\,dx=2(1-y)
$$

For example,

$$
P(X<0.5)=\int_0^{0.5}2x\,dx=0.25
$$

The conditional density of $Y$ given $X=x$ is $f_{Y\mid X}(y\mid x)=1/x$ for $0<y<x$.

## Joint CDF

For either type of variable,

$$
F_{X,Y}(x,y)=P(X\le x,Y\le y)
$$

It accumulates probability to the left of $x$ and below $y$.

## Common mistakes

- A joint density at a point is not the probability of that point.
- When finding marginals, sum or integrate over the full allowed range of the other variable.
- Check independence across the joint distribution, not just one cell.

## Related notes

- [[Probability Mass Function (PMF)]] gives the discrete one-variable version.
- [[Probability Density Function (PDF)]] explains probability as area under a density.
- [[Conditional probability]] explains the change of reference group.
- [[Independence]] gives the factorization rule.
- [[Variance and Covariance]] measures linear dependence using the joint distribution.
