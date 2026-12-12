---
permalink: /notes/addition-and-sigma-part-1/
layout: post
title:  "Addition and the Sum of Divisors, Part I: A Simple Question"
date:   2026-12-12 12:55:00 -0500
categories: logic number_theory
katex: True
---
## Introduction
This is the first of six posts.
Together they work through one result, in full, starting from a simple question.

These posts are notes, not a paper.
A paper states a step and trusts the reader to check it with pencil and paper.
Here every step is worked out on the page, so that you can read in bed and follow completely.
Anything beyond high-school mathematics gets a worked justification, either where it is used or in the **Appendix** at the end of the post.
There is one exception, and I will flag it when we reach it: a famous theorem from 1970 whose proof would fill a book of its own.

The results carry the names they have in the article this series is based on [Jon26], so Lemma 4.1 here is Lemma 4.1 there.
Results that appear only in these notes are named S1.1, S1.2, … in the main text of Part I, and A1.1, A1.2, … in its Appendix (S2.1 and A2.1 in Part II, and so on).
Results due to others are credited where they appear, with a key like [Mat70] that points to the **References** at the end of the post.

<br>
## Motivation
We start with a simple question.

> ***<font color="purple">Simple Question</font>***: *<font color="black">If I give you an equation, can you always tell whether it has a solution?</font>*

We work with whole numbers $\N=\{0,1,2,3,\dots\}$ throughout, and a solution means values of the unknowns that make the equation true.

For polynomial equations, built from unknowns and integers using addition, subtraction and multiplication, this is the tenth of the problems David Hilbert posed in 1900 [Hil00].
He asked for a method, which today means a computer program, that takes any such equation, always stops, and correctly answers "yes, there is a solution" or "no, there is none".

The answer is **no**.
Martin Davis, Hilary Putnam and Julia Robinson proved in 1961 that no such program exists for the larger class of *exponential* equations, in which unknowns may also appear as exponents [DPR61].
Yuri Matiyasevich completed the proof in 1970 by showing that exponentiation can itself be expressed by polynomial equations [Mat70].
Davis wrote a complete exposition in 1973 [Davis73].
The result is called the DPRM theorem, after the four of them; its precise statement is ***<font color="purple">Theorem 2.1 (DPRM)</font>*** in the **Appendix**.
This is the one deep theorem the series uses without proof.
(Its proof has been checked by computer; Part VI gives the details and the credits.)

"No program exists" does not mean that nobody has found one yet.
It means it has been *proved* that no program can ever do the job for every equation.
**Lemma A1.2** in the Appendix shows how such a thing can be proved, with the classic example, the halting problem, which goes back to Alan Turing [Tur36].

<br>
## Addition Alone
But what made those equations hard?
Take multiplication away, keep only addition, and the answer changes: Mojżesz Presburger showed in 1929 that there is a program deciding every statement about whole numbers built from addition alone [Pres29].
We will not need his theorem, only the picture it gives.

* With addition alone, equations are decidable [Pres29].
* With addition and multiplication, they are not [DPR61, Mat70].

Somewhere between addition and multiplication the answer flips.
Much work since Presburger has asked where, by adding to addition some weak form of multiplication and asking whether decidability survives; Alexis Bès's survey describes that work [Bes02].
So we ask a second question.

> ***<font color="purple">Simple Question 2</font>***: *<font color="black">How little must we add to addition before equations become undecidable?</font>*

<br>
## A Function Between: $\sigma$
Our candidate is the sum-of-divisors function.

A **divisor** of a whole number $n\geq1$ is a whole number $d\geq1$ such that $n=d\cdot e$ for some whole number $e$.
For example, the divisors of $6$ are $1,2,3,6$, and the divisors of $9$ are $1,3,9$.
The **sum-of-divisors function** $\sigma$ adds them up:

$$\sigma(n)=\sum_{d\mid n}d \qquad (n\geq1),$$

where $d\mid n$ means "$d$ is a divisor of $n$".
We also set $\sigma(0)=0$, so that $\sigma$ is defined on all of $\N$.
A few values:

<center>$$\begin{aligned}
\sigma(1)&=1, & \sigma(6)&=1+2+3+6=12, \\
\sigma(7)&=1+7=8, & \sigma(9)&=1+3+9=13.
\end{aligned}$$</center>

Multiplication hides inside $\sigma$, because divisors are defined by products.
But an equation in $+$ and $\sigma$ never multiplies two unknowns: there is no way to write $x\cdot y$.
So $\sigma$ sits somewhere between addition and multiplication, which makes it a natural test case for ***<font color="purple">Simple Question 2</font>***.

Here is exactly what such equations are.
A **$(+,\sigma)$-term** is built from unknowns $x,y,z,\dots$ and constants $0,1,2,\dots$ using addition and $\sigma$, nested as deeply as we like:

$$x, \qquad 7, \qquad x+y+3, \qquad \sigma(x+1), \qquad \sigma(\sigma(x))+2x.$$

Here $2x$ is shorthand for $x+x$; multiplying by a *constant* is just repeated addition.
A **$(+,\sigma)$-equation** is an equation $s=t$ between two such terms, and a **system** is a finite list of equations that must all hold at once.
A **solution** in $\N$ assigns a whole number to each unknown so that every equation holds.

<br>
## What Can Equations Say?
To answer our question we need to know how much such equations can *say*.

Look at $\sigma(7)=7+1$.
A prime $p$ has only the divisors $1$ and $p$, so $\sigma(p)=p+1$.
In Part II we prove the converse (Lemma 3.1): $\sigma(x)=x+1$ *only* when $x$ is prime.
So the one equation $\sigma(x)=x+1$ says "$x$ is prime".

Other relations need extra unknowns.
The number $x$ is even exactly when there is a $y$ with $x=y+y$.
The order $u\leq v$ works the same way.

> ***<font color="purple">Lemma S1.1</font>***
> <font color="black">For $u,v\in\N$, $u\leq v$ if and only if there is $k\in\N$ with $u+k=v$. Likewise, $u<v$ if and only if there is $k\in\N$ with $u+k+1=v$.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">If $u\leq v$, take $k=v-u$, which is a whole number; then $u+k=v$. Conversely, if $u+k=v$ with $k\geq0$, then $v-u=k\geq0$, so $u\leq v$. For the strict version, $u<v$ means $u+1\leq v$, and we apply the first part to $u+1$ and $v$.</font>

So we may use $\leq$ and $<$ freely in our systems; each use costs one extra unknown.
The extra unknowns are *witnesses*: the relation holds exactly when witnesses exist.
This is the notion the article uses (Section 2).

> ***<font color="purple">Definition (existentially definable)</font>***
> <font color="black">A relation $R\subseteq\N^k$ is *existentially definable* in $\langle\N;+,\sigma,0,1\rangle$ if there is a system of $(+,\sigma)$-equations in unknowns $x_1,\dots,x_k,y_1,\dots,y_m$ such that a tuple $(x_1,\dots,x_k)$ lies in $R$ exactly when there are values of $y_1,\dots,y_m$ that make every equation of the system true.</font>

"Existential" refers to the "there exist $y_1,\dots,y_m$".
The notation $\langle\N;+,\sigma,0,1\rangle$ lists what we may use: whole numbers, addition, $\sigma$, and constants.
Deciding the **existential theory** of $\langle\N;+,\sigma,0,1\rangle$ means having a program that decides, for every system of $(+,\sigma)$-equations, whether it has a solution.

Primality, evenness and order are existentially definable.
What about multiplication?
If the relation $z=x\cdot y$ were existentially definable, then every polynomial equation could be rewritten as a system of $(+,\sigma)$-equations with the same solutions, and by DPRM no program could decide such systems.
This is the remark after Theorem 2.1 in the article; **Lemmas A1.1 and A1.3** of the Appendix work it out in full.
So everything hinges on one question.

> ***<font color="purple">Simple Question 3</font>***: *<font color="black">Can equations in $+$ and $\sigma$ say "$z=x\cdot y$"?</font>*

Notice that we only ever say "there exist".
If we may also say "for every" and "not", the question is old.
Putnam showed in 1957 that multiplication can be defined from addition and the set of squares in that richer language [Put57]; and since an odd number $x$ is a square exactly when $\sigma(x)$ is odd (Lemma 3.2, proved in Part II), multiplication can be defined from $+$ and $\sigma$ there too, as recorded in Ivan Korec's list of structures that define $+$ and $\times$ [Kor01, items 3.8 and 3.9 of Section 2].
Those definitions use "for every", and an equation cannot say "for every": a solution can exhibit numbers, but it cannot certify that some number is absent.
So ***<font color="purple">Simple Question 3</font>*** asks for something new.

<br>
## One Equation or Many?
There is one more wrinkle.
Hilbert asked about a *single* equation, while ***<font color="purple">Simple Question 3</font>*** is about *systems*.
For polynomial equations the two questions coincide.

> ***<font color="purple">Lemma S1.2</font>***
> <font color="black">Let $P_1,\dots,P_k$ be integers. Then $P_1=P_2=\dots=P_k=0$ if and only if $P_1^2+P_2^2+\dots+P_k^2=0$.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">If every $P_i=0$, the sum of squares is $0$. Conversely, every square is at least $0$. So if some $P_j\neq0$, then $P_j^2\geq1$, and the sum is at least $P_j^2\geq1$, so it is not $0$.</font>

So a system of polynomial equations can be packed into one equation.
But the trick squares, and squaring is multiplication.
With only $+$ and $\sigma$ it is not available, which leaves a last question.

> ***<font color="purple">Simple Question 4</font>***: *<font color="black">Can a system of $(+,\sigma)$-equations be packed into a single $(+,\sigma)$-equation?</font>*

<br>
## A Surprising Answer
Both answers are yes.
Here are the three main results, as the article states them.

> ***<font color="purple">Theorem A</font>***
> <font color="black">Multiplication is existentially definable in $\langle\N;+,\sigma,0,1\rangle$. Consequently the existential theory of this structure is undecidable: there is no algorithm which decides, for every finite system of $(+,\sigma)$-equations, whether it has a solution in $\N$. The same holds for solutions in the positive integers, and no algorithm decides whether such a system has only finitely many solutions.</font>

The last clause, about *finitely many* solutions, follows from the first by a one-line argument in Part IV, as for polynomial equations (compare Davis [Dav72]).

> ***<font color="purple">Theorem B</font>***
> <font color="black">Every finite system of $(+,\sigma)$-equations can be transformed effectively into a single $(+,\sigma)$-equation, with one additional variable for each equation of the system, such that an assignment satisfies the system if and only if it extends to a solution of the single equation. Consequently there is no algorithm which decides whether a single $(+,\sigma)$-equation has a solution in $\N$, or in the positive integers. This remains true for equations in which $\sigma$ is nested at most twice.</font>

"Effectively" means that a program can carry out the transformation.
"Nested at most twice" means a term like $\sigma(\sigma(x)+x)$ may appear, but $\sigma(\sigma(\sigma(x)))$ is never needed.

So the answer to ***<font color="purple">Simple Question 2</font>*** is: very little.
Adding $\sigma$ to addition already makes single equations undecidable.

The proof of Theorem A uses $\sigma$ for exactly two things: to recognize primes ($\sigma(n)=n+1$) and to recognize odd squares (for odd $n$, $\sigma(n)$ is odd exactly when $n$ is a square).
Everything else uses only addition.
So the same proof works wherever primes and odd squares can be recognized.

> ***<font color="purple">Theorem C</font>***
> <font color="black">The existential theories of the structures $\langle\N;+,\mathrm{P},\mathrm{Sq},0,1\rangle$, $\langle\N;+,\tau,0,1\rangle$ and $\langle\Z;+,\mathrm{P},\mathrm{Sq},0,1\rangle$ are undecidable, and multiplication is existentially definable in the first two. More generally, in any expansion of $\langle\N;+,0,1\rangle$ by finitely many unary or binary relations in which the primes and the odd squares are existentially definable, multiplication is existentially definable.</font>

Here $\mathrm{P}$ is the set of primes, $\mathrm{Sq}$ the set of squares $\{0,1,4,9,\dots\}$, and $\tau(n)$ the *number* of divisors of $n$ (so $\tau(6)=4$ and $\tau(9)=3$).
"Expansion by relations" means that, besides $+$, we may use statements such as "$x$ is prime" or "$x$ is a square" as building blocks of our systems.
The third structure, on all the integers $\Z$, also uses Lagrange's theorem that every whole number is a sum of four squares; Part IV gives the details and the credit.

To my knowledge (literature search of December 2026), Theorems A, B and C have not appeared before.
Two ingredients carry the proof: the *anchoring lemma* (Lemma 5.1, Part III), which recovers squaring on all of $\N$ from the squares of the primes and the odd squares, and the one-sided test $\sigma(2N)\geq2\sigma(N)+1$, with equality exactly at the powers of $2$ (Lemma 8.1, Part V), which packs a system into one equation.

<br>
## The Road Ahead
Questions remain.
How can $\sigma$, which never multiplies two unknowns, produce a product?
The road has four stops.

* **Part II.** $\sigma$ recognizes the **primes** (Lemma 3.1) and the **odd squares** (Lemma 3.2).
* **Part III.** From primes and odd squares we pin down the **squares of primes** (Lemma 4.1, the *prime window*, and Corollary 4.2). The **anchoring lemma** (Lemma 5.1) then turns them into **squaring of every number** (Theorem 5.3).
* **Part IV.** Squaring gives **multiplication**, through $(x+y)^2=x^2+y^2+2xy$ (Theorem 6.1). With DPRM this proves **Theorems A and C**.
* **Part V.** The one-sided test $\sigma(2N)\geq2\sigma(N)+1$ (Lemmas 8.1 and 8.2) packs a system into **one equation**. That proves **Theorem B**.
* **Part VI.** What the Lean formalization checks, and the **open questions** (Questions 10.1–10.4).

The first stop is the subject of Part II: how does $\sigma$ know that a number is prime?

<br>

___

<br>
## Appendix
This appendix is a side quest for the section **What Can Equations Say?**.
It works out the remark after Theorem 2.1 in the article: if $z=x\cdot y$ is existentially definable, then no program decides systems of $(+,\sigma)$-equations.
These steps are standard in the literature on Hilbert's tenth problem (see [Davis73]); they are written out here so that nothing is left for the reader to fill in.

First, a polynomial equation is broken into tiny equations.

> ***<font color="purple">Lemma A1.1 (naming subterms)</font>***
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

> ***<font color="purple">Theorem 2.1 (DPRM) [DPR61, Mat70, Davis73]</font>***
> <font color="black">Every computably enumerable set $S\subseteq\N$ is Diophantine: there are polynomials $P,Q$ with coefficients in $\N$ such that $a\in S$ if and only if $\exists\bar y\in\N^m\ P(a,\bar y)=Q(a,\bar y)$. In particular, solvability of polynomial equations over $\N$ is undecidable.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">Beyond the scope of these notes: Davis, Putnam and Robinson [DPR61] and Matiyasevich [Mat70]; Davis's exposition [Davis73] is self-contained. The "in particular" follows from the first sentence and Lemma A1.2 below, as in the proof of Lemma A1.3.</font>

The "in particular" needs a computably enumerable set that no program can decide.
Here is the classic one.
The argument goes back to Turing [Tur36]; the version below, phrased with programs that stop or run forever, is the standard modern one.

> ***<font color="purple">Lemma A1.2 (the halting problem) [Tur36]</font>***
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

> ***<font color="purple">Lemma A1.3 (from multiplication to undecidability)</font>***
> <font color="black">Suppose the relation $z=x\cdot y$ is existentially definable in $\langle\N;+,\sigma,0,1\rangle$. Then every computably enumerable set is existentially definable in this structure, and there is no algorithm which decides whether a finite system of $(+,\sigma)$-equations has a solution in $\N$.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">Let $S$ be computably enumerable. By Theorem 2.1 there are polynomials $P,Q$ with coefficients in $\N$ such that $a\in S$ exactly when $P(a,\bar y)=Q(a,\bar y)$ has a solution $\bar y$.</font><br><br>
> <font color="blue"><i>Step 1 (atomize).</i></font> <font color="black">By Lemma A1.1, the equation $P(a,\bar y)=Q(a,\bar y)$ becomes a system of equations of the forms $x+y=z$, $x\cdot y=z$ and $x=c$, with new unknowns, solvable exactly when the original equation is. The unknown $a$ stays an unknown of the system.</font><br><br>
> <font color="blue"><i>Step 2 (replace each product).</i></font> <font color="black">By assumption there is a system $M(x,y,z,\bar w)$ of $(+,\sigma)$-equations such that $z=x\cdot y$ exactly when witnesses $\bar w$ exist. Replace each equation $x\cdot y=z$ of Step 1 by a copy of $M(x,y,z,\bar w)$ with fresh witness unknowns. The other two forms are already $(+,\sigma)$-equations. The result is a system $\Sigma(a,\dots)$ of $(+,\sigma)$-equations, solvable for a given value of $a$ exactly when $P(a,\bar y)=Q(a,\bar y)$ is solvable, that is, exactly when $a\in S$. So $S$ is existentially definable.</font><br><br>
> <font color="blue"><i>Step 3 (undecidability).</i></font> <font color="black">Take $S=K$ from Lemma A1.2, and let $\Sigma(a,\dots)$ be its system from Step 2. For a number $n$, let $\Sigma_n$ be $\Sigma$ with the one extra equation $a=n$. Writing down $\Sigma_n$ from $n$ is a simple mechanical task. If a program decided solvability of all finite systems of $(+,\sigma)$-equations, then running it on $\Sigma_n$ would decide whether $n\in K$, which Lemma A1.2 forbids. So there is no such program.</font><br><br>
> <font color="black">The same three steps, with $(+,\sigma)$ replaced by plain polynomials and Step 2 skipped, prove the "in particular" of Theorem 2.1.</font>

<br>

___

<br>
## References

* **[Bes02]** A. Bès, *A survey of arithmetical definability*, in: A Tribute to Maurice Boffa, Soc. Math. Belgique (2002), 1–54.
* **[Dav72]** M. Davis, *On the number of solutions of Diophantine equations*, Proc. Amer. Math. Soc. **35** (1972), 552–554.
* **[Davis73]** M. Davis, *Hilbert's tenth problem is unsolvable*, Amer. Math. Monthly **80** (1973), 233–269.
* **[DPR61]** M. Davis, H. Putnam and J. Robinson, *The decision problem for exponential Diophantine equations*, Ann. of Math. (2) **74** (1961), 425–436.
* **[Hil00]** D. Hilbert, *Mathematische Probleme*, Nachr. Ges. Wiss. Göttingen, Math.-Phys. Kl. (1900), 253–297; English translation: *Mathematical problems*, Bull. Amer. Math. Soc. **8** (1902), 437–479.
* **[Jon26]** D. R. Jones, *Equations in addition and the sum-of-divisors function are undecidable*, manuscript (December 2026). Lean formalization: <https://github.com/davidrjones77/plus-sigma-undecidable>.
* **[Kor01]** I. Korec, *A list of arithmetical structures complete with respect to the first-order definability*, Theoret. Comput. Sci. **257** (2001), 115–151.
* **[Mat70]** Yu. V. Matiyasevich, *Enumerable sets are Diophantine*, Soviet Math. Dokl. **11** (1970), 354–358.
* **[Pres29]** M. Presburger, *Über die Vollständigkeit eines gewissen Systems der Arithmetik ganzer Zahlen, in welchem die Addition als einzige Operation hervortritt*, in: Comptes Rendus du I Congrès de Mathématiciens des Pays Slaves, Warsaw (1929), 92–101.
* **[Put57]** H. Putnam, *Decidability and essential undecidability*, J. Symbolic Logic **22** (1957), 39–54.
* **[Tur36]** A. M. Turing, *On computable numbers, with an application to the Entscheidungsproblem*, Proc. London Math. Soc. (2) **42** (1936–37), 230–265.
