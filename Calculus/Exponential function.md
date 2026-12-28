# Exponential function

An exponential function multiplies by the same factor over equal steps in its input.
For example, if a population doubles every hour, its size grows as $1,2,4,8,16,\ldots$ times its initial size.

## Example

Let $f(x)=2^x$.

| $x$ | $f(x)$ |
| --- | --- |
| 0 | 1 |
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |

Each increase of $1$ in $x$ doubles the output.

## General form

An exponential function has the form $f(x)=A b^x$, where $b>0$ and $b\ne1$.
For $A>0$, $b>1$ gives growth and $0<b<1$ gives decay. $A=f(0)$ is the initial value.

Another common form is $f(x)=Ae^{kx}$, where $e\approx2.718$.
For $A>0$, positive $k$ gives growth and negative $k$ gives decay.

```desmos-graph
left=0; right=4;
top=9; bottom=-0.5;
---
y=2^x|BLUE|
y=\left(\frac{1}{2}\right)^x|ORANGE|
```

## Common mistakes

- Confusing $2^x$ with $x^2$. In the exponential function the variable is in the exponent.
- Expecting a fixed amount of change. Exponential growth has a fixed multiplication factor per equal step.

## Related notes

- [[Taylor series]] — shows how $e^x$ can be expanded around a point.
- [[Exponential distribution]] — uses exponential decay to describe waiting times.
