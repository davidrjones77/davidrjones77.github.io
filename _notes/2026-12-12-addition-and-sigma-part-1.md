---
permalink: /notes/addition-and-sigma-part-1/
layout: post
title:  "Addition and the Sum of Divisors, Part I: What σ Can See"
date:   2026-12-12 12:55:00 -0500
categories: logic number_theory
katex: True
---
Consider the following question.

> ***<font color="purple">Question</font>***: *<font color="black">Is the existential theory of $\langle\N;+,\sigma,0,1\rangle$ decidable?</font>*

What does this mean?
And why would the result be interesting?

Neither may be clear yet, and that's fine.
By the end of this series it will mean something quite concrete, and we'll have proved the answer, working out every step along the way (apart from one famous theorem we'll borrow).

Our story starts with a simple function.
For a whole number $n\geq1$, let $\sigma(n)$ be the sum of the positive divisors of $n$.
For example, the divisors of $12$ are $1,2,3,4,6$ and $12$, so $\sigma(12)=28$, while $7$ has just the divisors $1$ and $7$, so $\sigma(7)=8$.
It's convenient to set $\sigma(0)=0$ as well, so that $\sigma$ is defined on every whole number.

Now for a question.
Suppose we may write equations using unknowns, whole-number constants, addition and $\sigma$, and nothing else, such as

$$\sigma(x)=x+1 \qquad\text{or}\qquad \sigma(\sigma(x)+y)=x+y+7,$$

with $\sigma$ nested as deeply as we like.
Is there an algorithm that takes any such equation and decides whether it has a solution in the whole numbers?

Either answer would be worth knowing.
A "yes" would mean an algorithm waiting to be found.
A "no" would mean a proof that no algorithm can ever exist, which is a strange and wonderful thing to be able to prove.

Let's find out.

<br>
## A Closer Look at $\sigma(x)=x+1$
Before we can decide anything about these equations, we should get to know them.
Let's start with the first one, $\sigma(x)=x+1$, and try some values.

<center>$$\begin{array}{c|cccccccccccc}
x & 1&2&3&4&5&6&7&8&9&10&11&12 \\ \hline
\sigma(x) & 1&\color{red}3&\color{red}4&7&\color{red}6&12&\color{red}8&15&13&18&\color{red}12&28 \\
x+1 & 2&\color{red}3&\color{red}4&5&\color{red}6&7&\color{red}8&9&10&11&\color{red}12&13
\end{array}$$</center>

The two rows agree at $x=2,3,5,7,11$.
Those are the primes!

Part of that is easy to explain.
A prime $p$ has exactly two divisors, $1$ and $p$, so of course $\sigma(p)=1+p$.
The interesting question is the converse: is it *only* the primes?

> ***<font color="purple">Lemma 1</font>***
> <font color="black">For $n\in\N$, $\sigma(n)=n+1$ if and only if $n$ is prime.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="blue"><i>$n=0$ and $n=1$:</i></font> <font color="black">$\sigma(0)=0\neq1$ and $\sigma(1)=1\neq2$, and neither $0$ nor $1$ is prime, so both sides of the claim are false.</font><br><br>
> <font color="blue"><i>$n\geq2$:</i></font> <font color="black">now $1$ and $n$ are two different divisors of $n$, so $\sigma(n)-(n+1)$ is the sum of the divisors of $n$ other than $1$ and $n$. A sum of positive numbers is $0$ exactly when it has no terms. So $\sigma(n)=n+1$ exactly when $n$ has no divisors besides $1$ and $n$, which is what it means for $n$ to be prime.</font>

So with nothing but addition and $\sigma$, we have an equation that says "$x$ is prime".
That's a lot to get out of one line!

<br>
## What Else Can $\sigma$ See?
If $\sigma$ can spot primes, what else can it spot?

The cheapest thing to check is whether $\sigma(n)$ comes out odd or even.
Let's try the odd numbers up to $25$.

<center>$$\begin{array}{c|ccccccccccccc}
n & \color{red}1&3&5&7&\color{red}9&11&13&15&17&19&21&23&\color{red}{25} \\ \hline
\sigma(n) & \color{red}1&4&6&8&\color{red}{13}&12&14&24&18&20&32&24&\color{red}{31}
\end{array}$$</center>

Mostly even, but three odd values pop up, at $n=1$, $9$ and $25$.
Squares!
Further along, the next odd values turn up at $49$ and $81$.
That's hard to write off as a coincidence.

But why would the parity of a sum of divisors care whether $n$ is a square?
The explanation is surprisingly short, and it comes down to two facts: every divisor of an odd number is odd, and divisors come in pairs, $d$ with $n/d$.

> ***<font color="purple">Lemma 2</font>***
> <font color="black">For odd $n$, $\sigma(n)$ is odd if and only if $n$ is a square. Hence the set of odd squares is defined by</font>
> <font color="black">$$\mathrm{OddSq}(n)\ :\Longleftrightarrow\ \exists j\,\exists k\ \bigl[\,n=2j+1\ \wedge\ \sigma(n)=2k+1\,\bigr].$$</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">Let $n$ be odd, and write $\tau(n)$ for the number of divisors of $n$.</font><br><br>
> <font color="blue"><i>Only the count matters:</i></font> <font color="black">every divisor $d$ of $n$ is odd, since if $d$ were even then $n=d\cdot(n/d)$ would be even. A sum of odd numbers is odd exactly when it has an odd number of terms, because each odd number is an even number plus $1$. So $\sigma(n)$ is odd exactly when $\tau(n)$ is odd.</font><br><br>
> <font color="blue"><i>Pairing:</i></font> <font color="black">if $d$ is a divisor of $n$, so is $n/d$, and the partner of $n/d$ is $d$ again. A divisor is its own partner exactly when $d=n/d$, that is, $d^2=n$. If $n$ is not a square, no divisor is its own partner, so the divisors split into pairs and $\tau(n)$ is even. If $n=m^2$, then $m$ is the only divisor that is its own partner (the only positive solution of $d^2=m^2$ is $d=m$), and the remaining divisors split into pairs, so $\tau(n)$ is odd.</font><br><br>
> <font color="blue"><i>The definition:</i></font> <font color="black">$n$ is odd exactly when $n=2j+1$ for some $j\in\N$, and $\sigma(n)$ is odd exactly when $\sigma(n)=2k+1$ for some $k\in\N$. By the two steps above, both hold exactly when $n$ is an odd square.</font>

To see the pairing in action, the divisors of $45$ pair off as $1\cdot45$, $3\cdot15$ and $5\cdot9$, and sure enough $\sigma(45)=78$ is even.
The divisors of $49$ are $1\cdot49$ and $7$ on its own, and $\sigma(49)=57$ is odd.

So $\sigma$ can see odd squares, too.

<br>
## Saying Things with Equations
It's worth looking again at how Lemma 2 says "$n$ is an odd square".
It uses two extra unknowns, $j$ and $k$, that aren't part of the statement at all.
They're witnesses: they're there to vouch that $n$ is odd and that $\sigma(n)$ is odd, and the statement is true exactly when such witnesses can be found.
The same trick handles order: $u\leq v$ exactly when $u+k=v$ for some $k$ (take $k=v-u$), and $u<v$ exactly when $u+k+1=v$ for some $k$.

The trick is important enough to deserve a name, and the paper [Jon26, Section 2] gives it one.

> ***<font color="purple">Definition (existentially definable)</font>***
> <font color="black">A relation $R\subseteq\N^k$ is *existentially definable* in $\langle\N;+,\sigma,0,1\rangle$ if there is a system of $(+,\sigma)$-equations in unknowns $x_1,\dots,x_k,y_1,\dots,y_m$ such that a tuple $(x_1,\dots,x_k)$ lies in $R$ exactly when there are values of $y_1,\dots,y_m$ that make every equation of the system true.</font>

A $(+,\sigma)$-equation is just an equation like the ones in our opening question, a system is a finite list of them that must all hold at once, and $\langle\N;+,\sigma,0,1\rangle$ is shorthand for the toolkit we're allowed.

This also decodes the ***<font color="purple">Question</font>*** at the top of the post.
The existential theory of $\langle\N;+,\sigma,0,1\rangle$ is the collection of true statements of the form "there exist values of the unknowns satisfying this system of $(+,\sigma)$-equations", and deciding it amounts to deciding which systems of $(+,\sigma)$-equations have solutions.

Let's take stock.
We can say "is prime", "is an odd square" and "is at most".
So what *can't* we say?

Products.
Multiplying by a constant is fine, since $3x$ is just $x+x+x$, but there's no way to write $x\cdot y$ for two unknowns.
As it turns out, that gap is the whole story.

<br>
## Why Products Matter
Suppose for a moment that we *were* allowed multiplication.
Then our opening question would be one of the most famous problems in mathematics.

In 1900 David Hilbert asked for a method to decide whether a polynomial equation has a solution in integers; it was the tenth problem on his celebrated list [Hil00].
It took seventy years, but the answer came back: no algorithm can do it.
Martin Davis, Hilary Putnam and Julia Robinson proved this in 1961 for the larger class of exponential equations, where unknowns may also appear as exponents [DPR61], and Yuri Matiyasevich finished the job in 1970 by showing that exponentiation can be expressed by polynomial equations [Mat70]; Davis wrote up the complete story in 1973 [Davis73].
The exact statement, the DPRM theorem, is ***<font color="purple">Theorem A.2</font>*** in the **Appendix**, and it's the one result in this series we'll borrow without proof.

(How can anyone prove that *no* algorithm exists? The classic example goes back to Alan Turing [Tur36], and it's worked out as **Lemma A.3** in the Appendix.)

Now here's why that detour matters.
Suppose a system of $(+,\sigma)$-equations could somehow say "$z=x\cdot y$".
Then every polynomial equation could be translated into a system of $(+,\sigma)$-equations with exactly the same solutions (the Appendix does this, in Lemmas A.1 and A.4).
An algorithm for our equations would then decide polynomial equations too, and DPRM says that's impossible.

(Strictly speaking, that argument is about systems of equations, while our opening question asked about a single one. Squeezing a whole system into one equation is a trick of its own, and we'll get to it later in the series.)

So everything comes down to one question.

> *<font color="black">Can a system of equations in $+$ and $\sigma$ say "$z=x\cdot y$"?</font>*

<br>
## From Squares to Products
Multiplication sounds like a tall order, but there's a classic shortcut: products can be built out of squares.
Expanding $(x+y)^2=x^2+2xy+y^2$ gives

$$z=x\cdot y \quad\Longleftrightarrow\quad (x+y)^2=x^2+y^2+2z,$$

and $2z$ is just $z+z$.
So squaring is all we need.
If we could say "$H=h^2$", then "$z=x\cdot y$" would hold exactly when there are $a,b,c$ with

$$a=(x+y)^2,\qquad b=x^2,\qquad c=y^2,\qquad a=b+c+z+z.$$

(We'll come back to this identity properly once squaring is in hand.)

And we're already halfway there!
Lemma 2 lets us say "$X$ is an odd square".
What it doesn't tell us is *which* square.
Knowing that $X$ is some odd square is a long way from knowing that $X=25$.

<br>
## Which Square?
If we were allowed to say "for every", this would be easy.
The squares $x^2$ and $(x+1)^2=x^2+2x+1$ are neighbours, so $X=x^2$ exactly when $X$ and $X+2x+1$ are both squares with no square strictly between them.
In fact Putnam showed in 1957 that, once "for every" is allowed, addition and the squares are enough to define multiplication [Put57]; combined with Lemma 2, that gives a definition of multiplication from $+$ and $\sigma$, and both structures appear in Ivan Korec's list of structures that define $+$ and $\times$ [Kor01, items 3.8 and 3.9 of Section 2].

But "no square strictly between" is a claim about every number in a range, and equations can't make claims like that.
A solution can exhibit numbers that exist.
It can't certify that some number doesn't.

So here's the puzzle we're left with: using equations alone, can we pin down *which* square $X$ is?

That's where Part II picks up, and the way in starts, surprisingly, with the squares of primes.

<br>

___

<br>
## Appendix
This appendix is a side quest for the section **Why Products Matter**.
It works out a remark in Section 2 of the paper [Jon26]: if $z=x\cdot y$ is existentially definable, then no program decides systems of $(+,\sigma)$-equations.
These steps are standard in the literature on Hilbert's tenth problem (see [Davis73]); they are written out here so that nothing is left for the reader to fill in.

First, a polynomial equation is broken into tiny equations.

> ***<font color="purple">Lemma A.1 (naming subterms)</font>***
> <font color="black">Let $A=B$ be an equation between expressions built from unknowns and whole-number constants using $+$ and $\times$. Introduce one new unknown for every sub-expression. Then there is a system of equations, each of one of the forms</font>
> <font color="black">$$x+y=z,\qquad x\cdot y=z,\qquad x=c\ \ (c\in\N),$$</font>
> <font color="black">such that an assignment of the original unknowns satisfies $A=B$ if and only if it extends to a solution of the system.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">First an example. The equation $x\cdot y+3=z\cdot z$ has the compound sub-expressions $x\cdot y$, $3$, $x\cdot y+3$ and $z\cdot z$. Name them $u_1,u_2,u$ and $u$ again: the two whole sides $x\cdot y+3$ and $z\cdot z$ get the *same* name $u$, because the equation says they are equal. The system is</font>
> <font color="black">$$x\cdot y=u_1,\qquad u_2=3,\qquad u_1+u_2=u,\qquad z\cdot z=u.$$</font>
> <font color="black">For instance $x=1,\ y=6,\ z=3$ solves the original equation ($1\cdot6+3=9=3\cdot3$), and $u_1=6,\ u_2=3,\ u=9$ completes it to a solution of the system. In general:</font><br><br>
> <font color="blue"><i>Building the system:</i></font> <font color="black">for each sub-expression $E$ choose an unknown $v_E$. If $E$ is an original unknown $x$, let $v_E$ be $x$ itself. If $E$ is a constant $c$, add $v_E=c$. If $E=E_1+E_2$, add $v_{E_1}+v_{E_2}=v_E$. If $E=E_1\cdot E_2$, add $v_{E_1}\cdot v_{E_2}=v_E$. Finally, use a single unknown for the two whole sides $A$ and $B$ (that is, $v_A$ and $v_B$ are the same unknown).</font><br><br>
> <font color="blue"><i>If $A=B$ holds:</i></font> <font color="black">give each $v_E$ the value of $E$. Every equation of the system holds, because it just records how $E$ is computed from its parts; and the shared unknown for $A$ and $B$ is consistent because $A$ and $B$ have the same value.</font><br><br>
> <font color="blue"><i>If the system has a solution:</i></font> <font color="black">working upwards from the unknowns and constants, each equation forces $v_E$ to equal the value of $E$. Since $v_A$ and $v_B$ are the same unknown, the values of $A$ and $B$ are equal.</font>

The Lean formalization performs exactly this naming for $(+,\sigma)$-terms (the definitions `fl` and `flS`). Part V uses it to turn any system of $(+,\sigma)$-equations into one built from the three atomic forms $x+y=z$, $x=c$ and $\sigma(x)=y$.

Next, the one theorem we use without proof.
It speaks of **computably enumerable** sets: a set $S\subseteq\N$ is computably enumerable if some program, run forever, prints exactly the members of $S$ (in some order, possibly with repetitions).

> ***<font color="purple">Theorem A.2 (DPRM) [DPR61, Mat70, Davis73]</font>***
> <font color="black">Every computably enumerable set $S\subseteq\N$ is Diophantine: there are polynomials $P,Q$ with coefficients in $\N$ such that $a\in S$ if and only if $\exists\bar y\in\N^m\ P(a,\bar y)=Q(a,\bar y)$. In particular, solvability of polynomial equations over $\N$ is undecidable.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">Beyond the scope of these notes: Davis, Putnam and Robinson [DPR61] and Matiyasevich [Mat70]; Davis's exposition [Davis73] is self-contained. The "in particular" follows from the first sentence and Lemma A.3 below, as in the proof of Lemma A.4.</font>

The "in particular" needs a computably enumerable set that no program can decide.
Here is the classic one.
The argument goes back to Turing [Tur36]; the version below, phrased with programs that stop or run forever, is the standard modern one.

> ***<font color="purple">Lemma A.3 (the halting problem) [Tur36]</font>***
> <font color="black">Number all programs that take a whole number as input: $\mathrm{prog}_0,\mathrm{prog}_1,\mathrm{prog}_2,\dots$ (for example, in order of the length of their text, then alphabetically). Let</font>
> <font color="black">$$K=\{\,n\in\N : \mathrm{prog}_n \text{ eventually stops when given the input } n\,\}.$$</font>
> <font color="black">Then $K$ is computably enumerable, but no program decides membership in $K$.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="blue"><i>$K$ is computably enumerable:</i></font> <font color="black">run the following forever. In round $t=1,2,3,\dots$, run each of $\mathrm{prog}_0,\dots,\mathrm{prog}_t$ on its own number for $t$ steps, and print every $n$ whose program has stopped. Every $n\in K$ stops after some number of steps $s$, so it is printed in round $\max(n,s)$. Nothing outside $K$ is ever printed.</font><br><br>
> <font color="blue"><i>No program decides $K$:</i></font> <font color="black">suppose a program $D$ did: given $n$, it always stops, answering "yes" if $n\in K$ and "no" otherwise. Build a new program $E$: given $n$, run $D$ on $n$; if $D$ says "yes", loop forever; if $D$ says "no", stop. Then $E$ is one of our programs, say $E=\mathrm{prog}_e$. Ask whether $e\in K$.</font><br>
> <font color="black">If $e\in K$, then $\mathrm{prog}_e=E$ stops on input $e$. But $E$ stops on $e$ only when $D$ says "no", that is, when $e\notin K$. Contradiction.</font><br>
> <font color="black">If $e\notin K$, then $D$ says "no" on $e$, so $E$ stops on input $e$, which means $e\in K$. Contradiction.</font><br>
> <font color="black">Both cases are impossible, so no such $D$ exists.</font>

Now the last step, in the form proved in Lean (`undecidable_of_mulDef`, `flat_undecidable`).

> ***<font color="purple">Lemma A.4 (from multiplication to undecidability)</font>***
> <font color="black">Suppose the relation $z=x\cdot y$ is existentially definable in $\langle\N;+,\sigma,0,1\rangle$. Then every computably enumerable set is existentially definable in this structure, and there is no algorithm which decides whether a finite system of $(+,\sigma)$-equations has a solution in $\N$.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">Let $S$ be computably enumerable. By Theorem A.2 there are polynomials $P,Q$ with coefficients in $\N$ such that $a\in S$ exactly when $P(a,\bar y)=Q(a,\bar y)$ has a solution $\bar y$.</font><br><br>
> <font color="blue"><i>Step 1 (atomize).</i></font> <font color="black">By Lemma A.1, the equation $P(a,\bar y)=Q(a,\bar y)$ becomes a system of equations of the forms $x+y=z$, $x\cdot y=z$ and $x=c$, with new unknowns, solvable exactly when the original equation is. The unknown $a$ stays an unknown of the system.</font><br><br>
> <font color="blue"><i>Step 2 (replace each product).</i></font> <font color="black">By assumption there is a system $M(x,y,z,\bar w)$ of $(+,\sigma)$-equations such that $z=x\cdot y$ exactly when witnesses $\bar w$ exist. Replace each equation $x\cdot y=z$ of Step 1 by a copy of $M(x,y,z,\bar w)$ with fresh witness unknowns. The other two forms are already $(+,\sigma)$-equations. The result is a system $\Sigma(a,\dots)$ of $(+,\sigma)$-equations, solvable for a given value of $a$ exactly when $P(a,\bar y)=Q(a,\bar y)$ is solvable, that is, exactly when $a\in S$. So $S$ is existentially definable.</font><br><br>
> <font color="blue"><i>Step 3 (undecidability).</i></font> <font color="black">Take $S=K$ from Lemma A.3, and let $\Sigma(a,\dots)$ be its system from Step 2. For a number $n$, let $\Sigma_n$ be $\Sigma$ with the one extra equation $a=n$. Writing down $\Sigma_n$ from $n$ is a simple mechanical task. If a program decided solvability of all finite systems of $(+,\sigma)$-equations, then running it on $\Sigma_n$ would decide whether $n\in K$, which Lemma A.3 forbids. So there is no such program.</font><br><br>
> <font color="black">The same three steps, with $(+,\sigma)$ replaced by plain polynomials and Step 2 skipped, prove the "in particular" of Theorem A.2.</font>

<br>

___

<br>
## References
For readers following along in the paper [Jon26]: Lemmas 1 and 2 here are its Lemmas 3.1 and 3.2, and Theorem A.2 is its Theorem 2.1.

* **[Davis73]** M. Davis, *Hilbert's tenth problem is unsolvable*, Amer. Math. Monthly **80** (1973), 233–269.
* **[DPR61]** M. Davis, H. Putnam and J. Robinson, *The decision problem for exponential Diophantine equations*, Ann. of Math. (2) **74** (1961), 425–436.
* **[Hil00]** D. Hilbert, *Mathematische Probleme*, Nachr. Ges. Wiss. Göttingen, Math.-Phys. Kl. (1900), 253–297; English translation: *Mathematical problems*, Bull. Amer. Math. Soc. **8** (1902), 437–479.
* **[Jon26]** D. R. Jones, *Equations in addition and the sum-of-divisors function are undecidable*, manuscript (December 2026). Lean formalization: <https://github.com/davidrjones77/plus-sigma-undecidable>.
* **[Kor01]** I. Korec, *A list of arithmetical structures complete with respect to the first-order definability*, Theoret. Comput. Sci. **257** (2001), 115–151.
* **[Mat70]** Yu. V. Matiyasevich, *Enumerable sets are Diophantine*, Soviet Math. Dokl. **11** (1970), 354–358.
* **[Put57]** H. Putnam, *Decidability and essential undecidability*, J. Symbolic Logic **22** (1957), 39–54.
* **[Tur36]** A. M. Turing, *On computable numbers, with an application to the Entscheidungsproblem*, Proc. London Math. Soc. (2) **42** (1936–37), 230–265.
