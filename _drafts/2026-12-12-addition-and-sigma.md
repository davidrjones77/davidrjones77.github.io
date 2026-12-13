---
layout: post
title:  "No Algorithm for Addition and the Sum of Divisors"
date:   2026-12-12 08:00:00 -0500
categories: number_theory, logic, computability
katex: True
---
## A question from 1900

In 1900 David Hilbert asked for a procedure that, given any polynomial equation with integer coefficients, decides
whether it has a solution in integers. Seventy years later Davis, Putnam, Robinson and Matiyasevich showed that no such
procedure can exist. Equations built from addition and multiplication can encode *any* computation, so deciding them is
as hard as deciding whether a program halts.

That raises a natural follow-up. Multiplication is a powerful operation. What happens if we take it away and put
something else in its place? Addition on its own is tame: Presburger showed in 1929 that every question you can ask
using only $+$ can be settled by an algorithm. So somewhere between "just addition" and "addition and multiplication"
the line between decidable and undecidable gets crossed. Where?

This post is about one answer, for a function number theorists have loved for two thousand years.

## The sum of divisors

Write $\sigma(n)$ for the sum of the positive divisors of $n$. So $\sigma(6) = 1 + 2 + 3 + 6 = 12$ and
$\sigma(7) = 1 + 7 = 8$.

The Greeks called $n$ *perfect* when $\sigma(n) = 2n$: $6$, $28$, $496$, … Every perfect number anyone has ever found
is even, and whether an odd one exists is one of the oldest open problems in mathematics. In the language of this
post, it asks whether one innocent-looking equation,

$$\sigma(2y + 1) = 4y + 2,$$

has a solution.

So here is the question. Allow equations built from variables, ordinary numbers, $+$ and $\sigma$, and nothing else.
No multiplication. Is there an algorithm that decides which of these equations have solutions?

## The answer: no

> ***<font color="purple">Theorem.</font>***
> No algorithm decides whether a single equation $s = t$, where $s$ and $t$ are built from variables, numbers, $+$ and
> $\sigma$, has a solution in the natural numbers. The same holds over the positive integers, and for finite systems of
> equations of the simple forms $x + y = z$, $x = c$ and $\sigma(x) = y$.

The proof is complete and has been checked by a computer, in the Lean proof assistant, with no gaps and no extra
assumptions. The article, the Lean code and a one-page version of the argument are linked at the end.

## Why it is true

The idea is to show that $+$ and $\sigma$, used carefully, can rebuild multiplication. Once multiplication is back,
Hilbert's tenth problem takes over. Here is how the rebuilding goes, in four short steps.

**Step 1: primes.** A number $n \ge 2$ is prime exactly when its only divisors are $1$ and $n$, that is, when
$\sigma(n) = n + 1$. So "$n$ is prime" is just an equation in $+$ and $\sigma$.

**Step 2: odd squares.** This one is more surprising. For an odd number $n$, $\sigma(n)$ is odd exactly when $n$ is a
perfect square. (The divisors of an odd $n$ are all odd, and they pair up as $d$ and $n/d$, except for $\sqrt{n}$ when
$n$ is a square. So the number of divisors, and with it the parity of their sum, gives the game away.) Parity can be
written with addition, since "$m$ is odd" says $m = k + k + 1$ for some $k$. So "$n$ is an odd square" is expressible
too.

**Step 3: anchoring.** Knowing *which* numbers are squares is not the same as knowing *whose* square each one is. To
pin that down, look at the gaps. The gap from the odd square $x^2$ up to the next odd square is

$$(x+2)^2 - x^2 = 4x + 4,$$

and the gaps keep growing as you go up. So suppose $X$ is an odd square, not too small, and $X + 4x + 4$ is also an odd
square, for some not-too-large $x$. A gap of exactly $4x + 4$ can only happen in one place, and that forces $X = x^2$.
This "anchoring lemma" turns *being a square* into *being the square of this particular $x$*. The "not too small"
part needs a reference point, and that is where the primes come in. For a prime $q \ge 7$, a little factoring shows that
$(2q - 1)^2$ is the *only* odd square $y$ for which $y + 8q$ and $y + 16q + 8$ are odd squares too. (The factoring works
because $q$ is prime: $2q$ has very few ways to split as a product.) From $(2q-1)^2$ one reads off $q^2$, so squares of
primes come for free.

**Step 4: from squares to products.** With a prime $r > 4h$, anchoring pins down $(r + 2h)^2$ and $(r + 4h)^2$, and then
an identity you can check by expanding,

$$8h^2 = r^2 + (r + 4h)^2 - 2(r + 2h)^2,$$

gives the square of *any* $h$. Squares give products, because $2ab = (a + b)^2 - a^2 - b^2$. Multiplication is back.

## From many equations to one

Hilbert asked about a *single* equation, not a system, and turning a system into one equation needs a small trick of
its own.

Write $n = 2^k m$ with $m$ odd. Because $\sigma$ is multiplicative, a short calculation gives

$$\sigma(2n) = 2\sigma(n) + \sigma(m).$$

Since $\sigma(m) \ge 1$, we always have $\sigma(2n) \ge 2\sigma(n) + 1$, with equality exactly when $m = 1$, that is,
when $n$ is a power of $2$. So "$n$ is a power of $2$" is a one-sided test, an inequality that is tight only in the case
you want.

Next, two powers of $2$ add up to a power of $2$ only when they are equal. So $a = b$ exactly when some $c$ makes
$a + c + 1$, $b + c + 1$ and their sum all powers of $2$. Each equation of a system becomes a few such tests. Since
every test is an inequality pointing the same way, their *sum* is an equality only when every single test is tight.
One equation, doing the work of many.

## What remains open

There is a catch in that last step. The single equation it produces applies $\sigma$ to expressions that already
contain $\sigma$, like $\sigma(\sigma(x) + y)$. What about equations where $\sigma$ is only ever applied to plain
expressions in the variables, such as

$$a_1 \sigma(L_1) + \cdots + a_k \sigma(L_k) = L_0,$$

with each $L_i$ built from variables and numbers by addition? This class is not settled. It is no small corner: the
odd perfect number equation lives there, and so does an equation whose seventh solution would be a new Fermat prime.
I am exploring it now, and so far it turns out to be tangled up with classic open problems about primes. That is
probably not a coincidence.

## Credit where it is due

Some things here are not new, and it is worth being precise. That multiplication can be defined from $+$ and $\sigma$
using arbitrary logical formulas, including "for all", goes back to Putnam in 1957, via the odd-squares observation
above. The new point is that *existential* statements, "there exist numbers such that these equations hold", already
suffice. That is exactly what matters for equations. Related questions, such as Büchi's problem about addition and
squares alone, remain open, and there are beautiful conditional results by Vojta, and by Pasten and Vidaux.

This work was done with substantial help from the AI system Claude, including the proofs and the Lean formalization.
I checked it and am responsible for its content. The Lean proof is there so that nobody, me included, has to take
anything on trust.

## Read more

- The repository, with the Lean code: [plus-sigma-undecidable](https://github.com/davidrjones77/plus-sigma-undecidable)
- The article, with full proofs and references: [plus-sigma.pdf](https://github.com/davidrjones77/plus-sigma-undecidable/blob/main/paper/plus-sigma.pdf)
- The whole argument on one page: [proof.md](https://github.com/davidrjones77/plus-sigma-undecidable/blob/main/docs/proof.md)
