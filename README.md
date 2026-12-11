# Deriving the Quadratic Formula

Every second-degree equation in one unknown $x$ can be written in the form

```math
ax^{2} + bx + c = 0, \qquad a \neq 0
```

where $a$, $b$ and $c$ are real numbers. The condition $a \neq 0$ is essential: with $a = 0$ the term $x^{2}$ disappears and the equation is no longer of second degree. Our goal is to find its solutions, i.e. the values of $x$ that make it true.

## Step 1: Dividing by a

First we move $c$ to the right-hand side:

```math
ax^{2} + bx = -c
```

Since $a \neq 0$, we can divide both sides by $a$, so that $x^{2}$ has coefficient $1$:

```math
x^{2} + \frac{b}{a}x = -\frac{c}{a}
```

## Step 2: Completing the Square

The real obstacle is that $x$ appears twice, once in $x^{2}$ and once in $\frac{b}{a}x$, so we cannot isolate it directly. The trick is to see the left-hand side as **part of the expansion of a squared binomial**, add the missing part, and add the same quantity to the right-hand side to keep the equation balanced. This idea is not obvious at first, but it lets us gather both occurrences of $x$ into a single square.

For any number $k$, the square of a binomial expands as

```math
(x + k)^{2} = (x + k)(x + k) = x^{2} + kx + kx + k^{2} = x^{2} + 2kx + k^{2}
```

Our left-hand side, $x^{2} + \frac{b}{a}x$, matches the first two terms $x^{2} + 2kx$ if $2k = \frac{b}{a}$, i.e. $k = \frac{b}{2a}$. The only missing piece is $k^{2} = \left(\frac{b}{2a}\right)^{2}$, so we add it to both sides:

```math
x^{2} + \frac{b}{a}x + \left(\frac{b}{2a}\right)^{2} = -\frac{c}{a} + \left(\frac{b}{2a}\right)^{2}
```

The left-hand side is now exactly $(x + k)^{2}$ with $k = \frac{b}{2a}$:

```math
\left(x + \frac{b}{2a}\right)^{2} = -\frac{c}{a} + \frac{b^{2}}{4a^{2}}
```

Finally, we bring the right-hand side to the common denominator $4a^{2}$, writing $-\frac{c}{a} = -\frac{4ac}{4a^{2}}$:

```math
\left(x + \frac{b}{2a}\right)^{2} = \frac{b^{2} - 4ac}{4a^{2}}
```

Now $x$ appears only once, inside the square. The quantity $b^{2} - 4ac$ will play a key role, so we give it a name, the **discriminant**:

```math
\Delta = b^{2} - 4ac
```

## Step 3: Taking the Square Root

To get rid of the square we need a few facts about square roots. Recall that, for $v \geq 0$, the square root $\sqrt{v}$ is **the non-negative number whose square is $`v`$**.

> **Solving an equation of the form $u^{2} = v$.** The square of a real number is never negative, so:
>
> - if $v > 0$, there are exactly two solutions, $u = \sqrt{v}$ and $u = -\sqrt{v}$, written together as $u = \pm\sqrt{v}$ (both have square $v$, and no other number does);
> - if $v = 0$, the only solution is $u = 0$;
> - if $v < 0$, there are no real solutions.
>
> **Square root of a quotient.** For $p \geq 0$ and $q > 0$, $\sqrt{\frac{p}{q}} = \frac{\sqrt{p}}{\sqrt{q}}$. Indeed, $\frac{\sqrt{p}}{\sqrt{q}}$ is non-negative and its square is $\frac{(\sqrt{p})^{2}}{(\sqrt{q})^{2}} = \frac{p}{q}$, so by definition it is the square root of $\frac{p}{q}$.
>
> **Square root of a square.** For any real $w$, $\sqrt{w^{2}} = |w|$, not $w$. Indeed, $|w|$ is non-negative and its square is $w^{2}$. For example, $\sqrt{(-3)^{2}} = \sqrt{9} = 3 = |-3|$.

We apply these facts with $u = x + \frac{b}{2a}$ and $v = \frac{\Delta}{4a^{2}}$. Since $4a^{2} > 0$, the sign of $v$ is the sign of $\Delta$. If $\Delta \geq 0$,

```math
x + \frac{b}{2a} = \pm\sqrt{\frac{\Delta}{4a^{2}}} = \pm\frac{\sqrt{\Delta}}{\sqrt{4a^{2}}} = \pm\frac{\sqrt{\Delta}}{|2a|}
```

The absolute value can be dropped: $|2a|$ is either $2a$ or $-2a$, and changing the sign of the denominator only swaps the two signs of $\pm$, which already includes both. So

```math
x + \frac{b}{2a} = \pm\frac{\sqrt{\Delta}}{2a}
```

## Step 4: Solving for x

Subtracting $\frac{b}{2a}$ from both sides and writing everything over $2a$:

```math
x = -\frac{b}{2a} \pm \frac{\sqrt{b^{2} - 4ac}}{2a} = \frac{-b \pm \sqrt{b^{2} - 4ac}}{2a}
```

This is the **quadratic formula**. Its two signs give the two solutions

```math
x_{1} = \frac{-b + \sqrt{b^{2} - 4ac}}{2a}, \qquad x_{2} = \frac{-b - \sqrt{b^{2} - 4ac}}{2a}
```

<p align="right">□</p>

## The Role of the Discriminant

Step 3 shows that the number of real solutions depends only on the sign of $\Delta = b^{2} - 4ac$:

- if $\Delta > 0$, there are **two distinct** real solutions, $x_{1} \neq x_{2}$;
- if $\Delta = 0$, the two solutions coincide: there is **one** real solution, $x_{1} = x_{2} = -\frac{b}{2a}$;
- if $\Delta < 0$, the right-hand side of Step 2 is negative while the left-hand side is a square, so there are **no** real solutions (there are two solutions among the complex numbers, but that is another story).

## Example

Consider $x^{2} - 5x + 6 = 0$, i.e. $a = 1$, $b = -5$, $c = 6$. The discriminant is

```math
\Delta = (-5)^{2} - 4 \cdot 1 \cdot 6 = 25 - 24 = 1 > 0
```

so there are two distinct real solutions:

```math
x = \frac{5 \pm \sqrt{1}}{2} = \frac{5 \pm 1}{2}, \qquad x_{1} = 3, \qquad x_{2} = 2
```

Indeed, $3^{2} - 5 \cdot 3 + 6 = 0$ and $2^{2} - 5 \cdot 2 + 6 = 0$.
