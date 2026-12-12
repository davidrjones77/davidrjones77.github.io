---
layout: post
title:  "Addition and the Sum of Divisors, Part I: The Question"
categories: logic number_theory
katex: True
---
## What This Series Is

This is the first of six posts. Together they prove one result, in full:

> ***<font color="purple">The result, informally</font>***: *<font color="black">No computer program can decide, for every equation built from addition and the sum-of-divisors function, whether that equation has a solution in whole numbers.</font>*

These posts are notes, not a paper.
A paper states a step and trusts the reader to check it with pencil and paper.
Here every step is worked out on the page, so you can read in bed and follow completely.
Anything beyond high-school mathematics gets a worked justification, either where it is used or in the **Appendix** at the end of the post.
There is one exception, and I will flag it clearly when we reach it: a famous theorem from the 1970s whose proof would fill a book of its own.

The results carry the names they have in the article this series is based on, *Equations in addition and the sum-of-divisors function are undecidable* [Jon26]. So Lemma 4.1 here is Lemma 4.1 there.

The series builds on other people's work, and I want to be clear about whose.
Every result due to someone else is credited where it is used, with a key like [Mat70] that points to the **References** at the end of the post.
The section **What Was Known Before** below says which parts of the story are new and which are not.
Results that appear only in these notes are named S1.1, S1.2, … in the main text of Part I, and A1.1, A1.2, … in its Appendix (S2.1 and A2.1 in Part II, and so on).

<br>
## Whole Numbers, Divisors and $\sigma$

We write $\N=\{0,1,2,3,\dots\}$ for the whole numbers, starting at $0$.

A **divisor** of a whole number $n\geq1$ is a whole number $d\geq1$ such that $n=d\cdot e$ for some whole number $e$.
For example, the divisors of $6$ are $1,2,3,6$, and the divisors of $9$ are $1,3,9$.

The **sum-of-divisors function** $\sigma$ adds up the divisors:

$$\sigma(n)=\sum_{d\mid n}d \qquad (n\geq1),$$

where $d\mid n$ means "$d$ is a divisor of $n$".
We also set $\sigma(0)=0$, so that $\sigma$ is defined on all of $\N$.

A few values:

<center>$$\begin{aligned}
\sigma(1)&=1, & \sigma(6)&=1+2+3+6=12, \\
\sigma(7)&=1+7=8, & \sigma(9)&=1+3+9=13, \\
\sigma(220)&=504, & \sigma(284)&=504.
\end{aligned}$$</center>

The last two are famous.
The proper divisors of $220$ (all divisors except $220$ itself) add up to $504-220=284$, and those of $284$ add up to $504-284=220$.
A pair of numbers that sum each other's proper divisors like this is called an **amicable pair**; this one has been known since antiquity.
We will meet this pair again in Part V.

Notice also that $\sigma(7)=7+1$.
A prime $p$ has only the divisors $1$ and $p$, so $\sigma(p)=p+1$.
In Part II we will prove the converse as well: $\sigma(n)=n+1$ happens *only* when $n$ is prime.
That is the first of two places where $\sigma$ does real work in Theorem A.

<br>
## Equations in $+$ and $\sigma$

A **$(+,\sigma)$-term** is anything you can build from variables $x,y,z,\dots$ and constants $0,1,2,\dots$ using addition and $\sigma$, nested as deeply as you like.
For example

$$x, \qquad 7, \qquad x+y+3, \qquad \sigma(x+1), \qquad \sigma(\sigma(x))+2x.$$

Here $2x$ is shorthand for $x+x$; multiplying by a *constant* is just repeated addition.

A **$(+,\sigma)$-equation** is an equation $s=t$ between two such terms, and a **system** is a finite list of equations that must hold at the same time.
A **solution** in $\N$ assigns a whole number to each variable so that every equation holds.

Some examples, so that we know what these equations can say:

* $\sigma(x)=x+1$ has exactly the primes as solutions (proved in Part II).
* $\sigma(x)=x+x$ has the **perfect numbers** as solutions: $6$, since $\sigma(6)=12$, then $28$, $496$, and so on. It also has the solution $x=0$, because $\sigma(0)=0$.
* The system $\sigma(m)=m+n,\ \sigma(n)=m+n$ is solved by $(m,n)=(220,284)$, since $\sigma(220)=\sigma(284)=504=220+284$.

What these equations do **not** allow is multiplying two variables.
There is no term for $x\cdot y$.
The whole series is about getting multiplication back, using only addition and $\sigma$.

<br>
## Hilbert's Tenth Problem

In 1900 David Hilbert asked for a method that decides, for any polynomial equation with integer coefficients, whether it has a solution in integers [Hil00]; it is the tenth problem on his famous list.
Today we would say *algorithm*: a computer program that takes the equation as input, always stops, and correctly answers "yes, there is a solution" or "no, there is none".

The answer is that **no such program exists**.
Martin Davis, Hilary Putnam and Julia Robinson proved in 1961 that no algorithm exists for the larger class of *exponential* equations, where variables may also appear as exponents [DPR61].
Yuri Matiyasevich completed the proof in 1970 by showing that exponentiation can itself be expressed by polynomial equations [Mat70].
Davis wrote a complete exposition in 1973 [Davis73].
The result is called the DPRM theorem, after the four of them.
Its precise statement is ***<font color="purple">Theorem 2.1 (DPRM)</font>*** in the **Appendix**.
This is the one deep theorem the series uses without proof; its proof is far beyond our scope.
It has been checked by computer several times: complete formal proofs were given in the proof assistants Coq [LWF19], Isabelle [AFP-DPRM] and Lean 4 [Freer26].
The formalization in Lean 4 [Lean4] that accompanies the article (Part VI) contains its own proof of DPRM, built on Mario Carneiro's Lean proof of Matiyasevich's step [Car18] and on Lean's mathematics library Mathlib [Mathlib20].

"Undecidable" is a strong word.
It does not mean that nobody has found a program yet.
It means it has been *proved* that no program can ever do the job for every equation.
**Lemma A1.3** in the Appendix gives the classic example of such a proof: the halting problem, which goes back to Alan Turing [Tur36].
The DPRM theorem transfers that impossibility to polynomial equations.

Our question is the same as Hilbert's, with the toolbox changed.
Instead of $+$ and $\times$ we have $+$ and $\sigma$.

<br>
## Existential Definability

The key idea is a way of *expressing* one relation using others.
Here is the definition from the article (Section 2), followed by examples.

> ***<font color="purple">Definition (existentially definable)</font>***
> <font color="black">A relation $R\subseteq\N^k$ is *existentially definable* in $\langle\N;+,\sigma,0,1\rangle$ if there is a system of $(+,\sigma)$-equations in variables $x_1,\dots,x_k,y_1,\dots,y_m$ such that a tuple $(x_1,\dots,x_k)$ lies in $R$ exactly when there are values of $y_1,\dots,y_m$ that make every equation of the system true.</font>

The extra variables $y_1,\dots,y_m$ are "witnesses".
The definition says: $\bar x$ is in $R$ if and only if witnesses exist.
"Existential" refers to this "there exist $y_1,\dots,y_m$", written $\exists \bar y$.

Two examples.

* *Even numbers.* The number $x$ is even exactly when $\exists y\ \big(x=y+y\big)$.
* *Order.* The relation $u\leq v$ is existentially definable.

> ***<font color="purple">Lemma S1.1</font>***
> <font color="black">For $u,v\in\N$, $u\leq v$ if and only if there is $k\in\N$ with $u+k=v$. Likewise, $u<v$ if and only if there is $k\in\N$ with $u+k+1=v$.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">If $u\leq v$, take $k=v-u$, which is a whole number; then $u+k=v$. Conversely, if $u+k=v$ with $k\geq0$, then $v-u=k\geq0$, so $u\leq v$. For the strict version, $u<v$ means $u+1\leq v$, and we apply the first part to $u+1$ and $v$.</font>

So from now on we may use $\leq$ and $<$ freely in our systems: each use costs one witness variable.

The **existential theory** of $\langle\N;+,\sigma,0,1\rangle$ is, in plain terms, the question "which systems of $(+,\sigma)$-equations have solutions?".
To *decide* it is to have a program that answers this question for every system.

Why does multiplication matter so much?
Polynomial equations are built from $+$ and $\times$.
If the relation $z=x\cdot y$ is existentially definable using $+$ and $\sigma$, then every polynomial equation can be rewritten as a system of $(+,\sigma)$-equations with the same solvability.
DPRM then forbids a decision program for those systems.
The rewriting is worked out step by step in **Lemmas A1.1, A1.2 and A1.4** of the Appendix.

<br>
## The Three Theorems

Here are the three main results, as the article states them.

> ***<font color="purple">Theorem A</font>***
> <font color="black">Multiplication is existentially definable in $\langle\N;+,\sigma,0,1\rangle$. Consequently the existential theory of this structure is undecidable: there is no algorithm which decides, for every finite system of $(+,\sigma)$-equations, whether it has a solution in $\N$. The same holds for solutions in the positive integers, and no algorithm decides whether such a system has only finitely many solutions.</font>

Hilbert asked about *one* equation, not a system.
For polynomials the two questions are the same, by a short and standard trick.

> ***<font color="purple">Lemma S1.2</font>***
> <font color="black">Let $P_1,\dots,P_k$ be integers. Then $P_1=P_2=\dots=P_k=0$ if and only if $P_1^2+P_2^2+\dots+P_k^2=0$.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">If every $P_i=0$, the sum of squares is $0$. Conversely, every square is at least $0$. So if some $P_j\neq0$, then $P_j^2\geq1$, and the sum is at least $P_j^2\geq1$, so it is not $0$.</font>

So a system of polynomial equations can be packed into a single one.
The trick multiplies, though: $P_i^2=P_i\cdot P_i$.
With only $+$ and $\sigma$ that is not available, so packing a system into one equation needs a new idea.
Part V supplies it.

> ***<font color="purple">Theorem B</font>***
> <font color="black">Every finite system of $(+,\sigma)$-equations can be transformed effectively into a single $(+,\sigma)$-equation, with one additional variable for each equation of the system, such that an assignment satisfies the system if and only if it extends to a solution of the single equation. Consequently there is no algorithm which decides whether a single $(+,\sigma)$-equation has a solution in $\N$, or in the positive integers. This remains true for equations in which $\sigma$ is nested at most twice.</font>

"Effectively" means that a program can carry out the transformation.
"Nested at most twice" means a term like $\sigma(\sigma(x)+x)$ is allowed, but $\sigma(\sigma(\sigma(x)))$ is never needed.

The proof of Theorem A uses $\sigma$ for exactly two things: to recognize primes ($\sigma(n)=n+1$) and to recognize odd squares (for odd $n$, $\sigma(n)$ is odd exactly when $n$ is a square; Part II).
Everything else uses only addition.
So the same proof works whenever primes and odd squares can be recognized.

> ***<font color="purple">Theorem C</font>***
> <font color="black">The existential theories of the structures $\langle\N;+,\mathrm{P},\mathrm{Sq},0,1\rangle$, $\langle\N;+,\tau,0,1\rangle$ and $\langle\Z;+,\mathrm{P},\mathrm{Sq},0,1\rangle$ are undecidable, and multiplication is existentially definable in the first two. More generally, in any expansion of $\langle\N;+,0,1\rangle$ by finitely many unary or binary relations in which the primes and the odd squares are existentially definable, multiplication is existentially definable.</font>

Here $\mathrm{P}$ is the set of primes, $\mathrm{Sq}$ the set of squares $\{0,1,4,9,\dots\}$, and $\tau(n)$ the *number* of divisors of $n$ (so $\tau(6)=4$ and $\tau(9)=3$).
"Expansion by relations" means we may use, besides $+$, statements such as "$x$ is prime" or "$x$ is a square" as building blocks of our systems.
The third structure, on all integers $\Z$, also uses Lagrange's theorem that every whole number is a sum of four squares; Part IV gives the details and the credit.

One more remark on Theorem A. Its last clause, about deciding whether a system has only *finitely many* solutions, follows from the first by a one-line argument given in Part IV; for polynomial equations the corresponding fact is due to Davis [Dav72].

<br>
## What Was Known Before

Nothing in this section is used later.
It places Theorems A, B and C among earlier work, so that it is clear what is new.

<font color="blue"><i>Addition alone.</i></font>
With addition alone nothing is undecidable.
Mojżesz Presburger proved in 1929 that there is an algorithm deciding the truth of every statement about whole numbers built from $+$, even statements using "for every" and "not" [Pres29].
Much work since then has asked how much of multiplication can be added before decidability is lost; Alexis Bès's survey describes that landscape [Bes02].
Theorem A says that $\sigma$ is enough to lose it, even for plain equations.

<font color="blue"><i>"For every" versus "there exist".</i></font>
Our definitions allow only "there exist".
A **first-order** definition may also use "for every", "not" and "or".
That is a much more expressive language: a "for every" statement cannot be confirmed by exhibiting witnesses.
For first-order definitions, the question for $+$ and $\sigma$ was settled long ago.
Putnam showed in 1957 that multiplication can be first-order defined from addition and the set of squares [Put57].
Since an odd number $x$ is a square exactly when $\sigma(x)$ is odd (Lemma 3.2, proved in Part II), it follows that multiplication is first-order definable from $+$ and $\sigma$, and likewise from $+$ and $\tau$.
Both structures appear in Ivan Korec's list of structures that define $+$ and $\times$ [Kor01, items 3.8 and 3.9 of Section 2], and by classical results of logic, which first-order statements are true in them cannot be decided by any algorithm.
But definitions obtained in this way use "for every", so they say nothing about *equations*.
The new point of Theorem A is that "there exist" alone suffices.

<font color="blue"><i>The closest earlier theorem.</i></font>
Closest in form is a theorem of Patrick Cégielski, Denis Richard and Maxim Vsemirnov [CRV06].
For every function $f$ in a certain class they define, multiplication is existentially definable from $+$, $1$ and the function $x\mapsto x\,f(x)$, so equations in those symbols are undecidable.

<font color="blue"><i>Squares instead of $\sigma$: Büchi's problem.</i></font>
The best-known question of this kind for "there exist" alone is Büchi's problem [Lip90, PPV10].
A positive answer would make multiplication existentially definable from addition and the set of squares on the integers $\Z$, and so make equations in $+$ and "is a square" undecidable.
Paul Vojta showed that a positive answer follows from a famous conjecture in geometry, the Bombieri–Lang conjecture [Voj00].
More generally, Hector Pasten and Xavier Vidaux showed that a conjecture of Caporaso, Harris and Mazur would make multiplication on $\Z$ definable, using "there exist", "and" and "or" but no "not", from addition and the set of values of any integer-valued polynomial of degree at least $2$ [PV16].
Stanley Yao Xiao has announced a proof of Büchi's problem [Xiao24], and Bacik, Nieuwveld, Ouaknine, Vahanwala, Venkatesh and Wieser derive further undecidability results from it [Bac26].
The third structure of Theorem C, $\langle\Z;+,\mathrm{P},\mathrm{Sq},0,1\rangle$, uses the primes as well as the squares, and **nothing in this series depends on Büchi's problem**.

<font color="blue"><i>Primes, and $\sigma$ with order.</i></font>
For first-order statements in $+$ and the primes, undecidability was proved by Nieuwveld [Nie26]; earlier results of Bateman, Jockusch and Woods depended on an unproved conjecture of Dickson about primes [BJW93].
Karimov, Nieuwveld and Ouaknine recently proved that the first-order theory of $\langle\N;0,1,<,\sigma\rangle$, which has $\sigma$ and order but no addition, is undecidable [KNO26].
Whether "there exist" alone suffices there is Question 10.3, in Part VI.
In the other direction, Karimov, Luca, Nieuwveld, Ouaknine and Worrell showed that if one adds to addition the sets of powers $\{\alpha^k\}$ and $\{\beta^k\}$ of two integers $\alpha,\beta>1$, the "there exist" statements remain decidable [KLNOW25].

<font color="blue"><i>What is new.</i></font>
To my knowledge (literature search of December 2026), Theorems A, B and C have not appeared before.
The new ingredients are the *anchoring lemma* (Lemma 5.1, Part III), which recovers squaring on all of $\N$ from the squares of primes and the odd squares, and the *equality gadget* built on $\sigma(2N)\geq2\sigma(N)+1$ (Lemmas 8.1 and 8.2, Part V), which packs a system into one equation.
Everything else is either classical, and credited where it appears, or a short new argument.

<br>
## The Plan

The proof is a chain, and each post adds links.

* **Part II.** From $\sigma$ we recognize the **primes** (Lemma 3.1) and the **odd squares** (Lemma 3.2).
* **Part III.** From primes and odd squares we get the **squares of primes** (Lemma 4.1, the *prime window*, and Corollary 4.2). The **anchoring lemma** (Lemma 5.1) then turns squares of primes into **squaring of every number** (Theorem 5.3).
* **Part IV.** Squaring gives **multiplication**, through $(x+y)^2=x^2+y^2+2xy$ (Theorem 6.1). With DPRM this proves **Theorems A and C**.
* **Part V.** A one-sided inequality, $\sigma(2N)\geq 2\sigma(N)+1$ with equality exactly at the powers of $2$ (Lemma 8.1), packs a whole system into **one equation**. That proves **Theorem B**.
* **Part VI.** What the Lean formalization checks, and the **open questions** (Questions 10.1–10.4), among them: what happens when $\sigma$ is never nested at all, and what happens when $\sigma$ is replaced by Euler's function $\varphi$?

<br>

___

<br>
## Appendix

This appendix shows how "multiplication is existentially definable" turns into "undecidable".
It has three steps:

* every polynomial equation can be rewritten using only $+$, $\times$ and natural-number constants (Lemma A1.1);
* such an equation can be broken into tiny equations of the forms $x+y=z$, $x\cdot y=z$ and $x=c$ (Lemma A1.2);
* if $x\cdot y=z$ can be expressed with $+$ and $\sigma$, DPRM finishes the job (Lemma A1.4).

Along the way we state DPRM precisely (Theorem 2.1) and prove the halting problem undecidable (Lemma A1.3).
None of this appendix is new: these steps are the standard route from definable multiplication to undecidability in the literature on Hilbert's tenth problem (see [Davis73]), and in the article they are the remark after Theorem 2.1.
They are written out here so that nothing is left for the reader to fill in.
The same steps are formalized in Lean (Part VI), and Lemma A1.1 is the Lean proof `poly_split` written out.

A **polynomial expression** is anything built from variables and integer constants using $+$, $-$ and $\times$.
For example $3x^2y-7z+1$, which is $3\cdot x\cdot x\cdot y+(-7)\cdot z+1$.

> ***<font color="purple">Lemma A1.1 (splitting a polynomial)</font>***
> <font color="black">For every polynomial expression $P$ there are expressions $A$ and $B$, built from variables and natural-number constants using only $+$ and $\times$, such that $P=A-B$ for every assignment of whole numbers to the variables. In particular, $P=0$ exactly when $A=B$.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">We follow the way $P$ is built, one operation at a time, and give $A$ and $B$ at each step.</font><br><br>
> <font color="blue"><i>A variable $x$:</i></font> <font color="black">take $A=x$ and $B=0$. Then $A-B=x$.</font><br><br>
> <font color="blue"><i>An integer constant $n$:</i></font> <font color="black">if $n\geq0$ take $A=n$, $B=0$; if $n<0$ take $A=0$, $B=-n$ (a natural number). Either way $A-B=n$.</font><br><br>
> <font color="blue"><i>A sum or difference:</i></font> <font color="black">suppose $P_1=A_1-B_1$ and $P_2=A_2-B_2$ have been split. Then</font>
> <font color="black"><center>$$\begin{aligned}
> P_1+P_2&=(A_1-B_1)+(A_2-B_2)=(A_1+A_2)-(B_1+B_2), \\ \\
> P_1-P_2&=(A_1-B_1)-(A_2-B_2)=(A_1+B_2)-(B_1+A_2),
> \end{aligned}$$</center></font>
> <font color="black">and the new $A$ and $B$ use only $+$.</font><br><br>
> <font color="blue"><i>A product:</i></font> <font color="black">with the same $P_1$ and $P_2$, expand:</font>
> <font color="black"><center>$$\begin{aligned}
> P_1\cdot P_2&=(A_1-B_1)(A_2-B_2) \\ \\
> &=A_1A_2-A_1B_2-B_1A_2+B_1B_2 \\ \\
> &=(A_1A_2+B_1B_2)-(A_1B_2+B_1A_2),
> \end{aligned}$$</center></font>
> <font color="black">and the new $A$ and $B$ use only $+$ and $\times$.</font><br><br>
> <font color="black">At every step $A$ and $B$ contain no negative numbers and no subtraction, as required. Finally, $P=0$ if and only if $A-B=0$, if and only if $A=B$.</font>

> ***<font color="purple">Lemma A1.2 (naming subterms)</font>***
> <font color="black">Let $A=B$ be an equation between expressions built from variables and natural-number constants using $+$ and $\times$. Introduce one new variable for every sub-expression. Then there is a system of equations, each of one of the forms</font>
> <font color="black">$$x+y=z,\qquad x\cdot y=z,\qquad x=c\ \ (c\in\N),$$</font>
> <font color="black">such that an assignment of the original variables satisfies $A=B$ if and only if it extends to a solution of the system.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">First an example. The equation $x\cdot y+3=z\cdot z$ has the compound sub-expressions $x\cdot y$, $3$, $x\cdot y+3$ and $z\cdot z$. Name them $u_1,u_2,u$ and $u$ again: the two whole sides $x\cdot y+3$ and $z\cdot z$ get the *same* name $u$, because the equation says they are equal. The system is</font>
> <font color="black">$$x\cdot y=u_1,\qquad u_2=3,\qquad u_1+u_2=u,\qquad z\cdot z=u.$$</font>
> <font color="black">For instance $x=1,\ y=6,\ z=3$ solves the original equation ($1\cdot6+3=9=3\cdot3$), and $u_1=6,\ u_2=3,\ u=9$ completes it to a solution of the system. In general:</font><br><br>
> <font color="blue"><i>Building the system:</i></font> <font color="black">for each sub-expression $E$ choose a variable $v_E$. If $E$ is an original variable $x$, let $v_E$ be $x$ itself. If $E$ is a constant $c$, add $v_E=c$. If $E=E_1+E_2$, add $v_{E_1}+v_{E_2}=v_E$. If $E=E_1\cdot E_2$, add $v_{E_1}\cdot v_{E_2}=v_E$. Finally, use a single variable for the two whole sides $A$ and $B$ (that is, $v_A$ and $v_B$ are the same variable).</font><br><br>
> <font color="blue"><i>If $A=B$ holds:</i></font> <font color="black">give each $v_E$ the value of $E$. Every equation of the system holds, because it just records how $E$ is computed from its parts; and the shared variable for $A$ and $B$ is consistent because $A$ and $B$ have the same value.</font><br><br>
> <font color="blue"><i>If the system has a solution:</i></font> <font color="black">working upwards from the variables and constants, each equation forces $v_E$ to equal the value of $E$. Since $v_A$ and $v_B$ are the same variable, the values of $A$ and $B$ are equal.</font>

The Lean formalization performs exactly this naming for $(+,\sigma)$-terms (the definitions `fl` and `flS`). It is also how we will turn any system of $(+,\sigma)$-equations into one built from the three atomic forms $x+y=z$, $x=c$ and $\sigma(x)=y$ (Part V).

Next, the one theorem we use without proof.
A set $S\subseteq\N$ is **computably enumerable** if some program, run forever, prints exactly the members of $S$ (in some order, possibly with repetitions).

> ***<font color="purple">Theorem 2.1 (DPRM) [DPR61, Mat70, Davis73]</font>***
> <font color="black">Every computably enumerable set $S\subseteq\N$ is Diophantine: there are polynomials $P,Q$ with coefficients in $\N$ such that $a\in S$ if and only if $\exists\bar y\in\N^m\ P(a,\bar y)=Q(a,\bar y)$. In particular, solvability of polynomial equations over $\N$ is undecidable.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">Beyond the scope of these notes: Davis, Putnam and Robinson [DPR61] and Matiyasevich [Mat70]; Davis's exposition [Davis73] is self-contained. The "in particular" follows from the first sentence and Lemma A1.3 below; see Lemma A1.4.</font>

The "in particular" needs a computably enumerable set that no program can decide.
Here is the classic one.
The argument goes back to Turing [Tur36]; the version below, phrased with programs that stop or run forever, is the standard modern one, told informally but completely.

> ***<font color="purple">Lemma A1.3 (the halting problem) [Tur36]</font>***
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

Now the last step: from definable multiplication to undecidability.
This is the remark after Theorem 2.1 in the article, in the form proved in Lean (`undecidable_of_mulDef`, `flat_undecidable`).

> ***<font color="purple">Lemma A1.4 (from multiplication to undecidability)</font>***
> <font color="black">Suppose the relation $z=x\cdot y$ is existentially definable in $\langle\N;+,\sigma,0,1\rangle$. Then every computably enumerable set is existentially definable in this structure, and there is no algorithm which decides whether a finite system of $(+,\sigma)$-equations has a solution in $\N$.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">Let $S$ be computably enumerable. By Theorem 2.1 there are polynomials $P,Q$ with coefficients in $\N$ such that $a\in S$ exactly when $P(a,\bar y)=Q(a,\bar y)$ has a solution $\bar y$.</font><br><br>
> <font color="blue"><i>Step 1 (atomize).</i></font> <font color="black">By Lemma A1.2, the equation $P(a,\bar y)=Q(a,\bar y)$ becomes a system of equations of the forms $x+y=z$, $x\cdot y=z$ and $x=c$, with new variables, solvable exactly when the original equation is. The variable $a$ stays a variable of the system. (Since $P$ and $Q$ already have coefficients in $\N$, Lemma A1.1 is not needed here. It is needed when a polynomial is given with integer coefficients, as in the Lean statement of DPRM.)</font><br><br>
> <font color="blue"><i>Step 2 (replace each product).</i></font> <font color="black">By assumption there is a system $M(x,y,z,\bar w)$ of $(+,\sigma)$-equations such that $z=x\cdot y$ exactly when witnesses $\bar w$ exist. Replace each equation $x\cdot y=z$ of Step 1 by a copy of $M(x,y,z,\bar w)$ with fresh witness variables. The other two forms are already $(+,\sigma)$-equations. The result is a system $\Sigma(a,\dots)$ of $(+,\sigma)$-equations, solvable for a given value of $a$ exactly when $P(a,\bar y)=Q(a,\bar y)$ is solvable, that is, exactly when $a\in S$. So $S$ is existentially definable.</font><br><br>
> <font color="blue"><i>Step 3 (undecidability).</i></font> <font color="black">Take $S=K$ from Lemma A1.3, and let $\Sigma(a,\dots)$ be its system from Step 2. For a number $n$, let $\Sigma_n$ be $\Sigma$ with the one extra equation $a=n$. Writing down $\Sigma_n$ from $n$ is a simple mechanical task. If a program decided solvability of all finite systems of $(+,\sigma)$-equations, then running it on $\Sigma_n$ would decide whether $n\in K$, which Lemma A1.3 forbids. So there is no such program.</font>

Everything in the series now points at one target: proving that $z=x\cdot y$ is existentially definable using $+$ and $\sigma$.
That is Theorem 6.1, and Parts II–IV build it.

<br>

___

<br>
## References

* **[AFP-DPRM]** J. Bayer, M. David, B. Stock, A. Pal, Yu. V. Matiyasevich and D. Schleicher, *Diophantine equations and the DPRM theorem*, Archive of Formal Proofs (2022), <https://isa-afp.org/entries/DPRM_Theorem.html>.
* **[Bac26]** P. Bacik, J. Nieuwveld, J. Ouaknine, M. Vahanwala, M. Venkatesh and E. R. Wieser, *On variable-bounded non-linear expansions of Presburger arithmetic*, in: LICS 2026; arXiv:2605.16985 (2026).
* **[Bes02]** A. Bès, *A survey of arithmetical definability*, in: A Tribute to Maurice Boffa, Soc. Math. Belgique (2002), 1–54.
* **[BJW93]** P. T. Bateman, C. G. Jockusch and A. R. Woods, *Decidability and undecidability of theories with a predicate for the primes*, J. Symbolic Logic **58** (1993), 672–687.
* **[Car18]** M. Carneiro, *A Lean formalization of Matiyasevič's theorem*, arXiv:1802.01795 (2018).
* **[CRV06]** P. Cégielski, D. Richard and M. Vsemirnov, *On the additive theory of prime numbers II*, arXiv:math/0609554 (2006).
* **[Dav72]** M. Davis, *On the number of solutions of Diophantine equations*, Proc. Amer. Math. Soc. **35** (1972), 552–554.
* **[Davis73]** M. Davis, *Hilbert's tenth problem is unsolvable*, Amer. Math. Monthly **80** (1973), 233–269.
* **[DPR61]** M. Davis, H. Putnam and J. Robinson, *The decision problem for exponential Diophantine equations*, Ann. of Math. (2) **74** (1961), 425–436.
* **[Freer26]** C. Freer, *Hilbert's tenth problem in Lean*, software, version 2.4.0 (2026), <https://github.com/cameronfreer/hilbert10>.
* **[Hil00]** D. Hilbert, *Mathematische Probleme*, Nachr. Ges. Wiss. Göttingen, Math.-Phys. Kl. (1900), 253–297; English translation: *Mathematical problems*, Bull. Amer. Math. Soc. **8** (1902), 437–479.
* **[Jon26]** D. R. Jones, *Equations in addition and the sum-of-divisors function are undecidable*, manuscript (December 2026). Lean formalization: <https://github.com/davidrjones77/plus-sigma-undecidable>.
* **[KLNOW25]** T. Karimov, F. Luca, J. Nieuwveld, J. Ouaknine and J. Worrell, *On the decidability of Presburger arithmetic expanded with powers*, arXiv:2407.05191 (2025).
* **[KNO26]** T. Karimov, J. Nieuwveld and J. Ouaknine, *Rich sequences and decidability of arithmetic theories*, arXiv:2609.20415 (2026).
* **[Kor01]** I. Korec, *A list of arithmetical structures complete with respect to the first-order definability*, Theoret. Comput. Sci. **257** (2001), 115–151.
* **[Lean4]** L. de Moura and S. Ullrich, *The Lean 4 theorem prover and programming language*, in: Automated Deduction – CADE 28, Lecture Notes in Comput. Sci. **12699**, Springer (2021), 625–635.
* **[Lip90]** L. Lipshitz, *Quadratic forms, the five square problem, and diophantine equations*, in: The Collected Works of J. Richard Büchi (S. Mac Lane and D. Siefkes, eds.), Springer (1990), 677–680.
* **[LWF19]** D. Larchey-Wendling and Y. Forster, *Hilbert's tenth problem in Coq*, in: 4th International Conference on Formal Structures for Computation and Deduction (FSCD 2019), LIPIcs **131** (2019).
* **[Mat70]** Yu. V. Matiyasevich, *Enumerable sets are Diophantine*, Soviet Math. Dokl. **11** (1970), 354–358.
* **[Mathlib20]** The mathlib Community, *The Lean mathematical library*, in: Proceedings of the 9th ACM SIGPLAN International Conference on Certified Programs and Proofs (CPP 2020), 367–381.
* **[Nie26]** J. Nieuwveld, *On Presburger arithmetic expanded with prime numbers*, arXiv:2611.32977 (2026).
* **[PPV10]** H. Pasten, T. Pheidas and X. Vidaux, *A survey on Büchi's problem: new presentations and open problems*, Zap. Nauchn. Sem. POMI **377** (2010), 111–140; English transl. in J. Math. Sci. (N.Y.) **171** (2010), 765–781.
* **[Pres29]** M. Presburger, *Über die Vollständigkeit eines gewissen Systems der Arithmetik ganzer Zahlen, in welchem die Addition als einzige Operation hervortritt*, in: Comptes Rendus du I Congrès de Mathématiciens des Pays Slaves, Warsaw (1929), 92–101.
* **[Put57]** H. Putnam, *Decidability and essential undecidability*, J. Symbolic Logic **22** (1957), 39–54.
* **[PV16]** H. Pasten and X. Vidaux, *Positive existential definability of multiplication from addition and the range of a polynomial*, Israel J. Math. **216** (2016), 273–306.
* **[Tur36]** A. M. Turing, *On computable numbers, with an application to the Entscheidungsproblem*, Proc. London Math. Soc. (2) **42** (1936–37), 230–265.
* **[Voj00]** P. Vojta, *Diagonal quadratic forms and Hilbert's tenth problem*, in: Hilbert's Tenth Problem: Relations with Arithmetic and Algebraic Geometry (Ghent, 1999), Contemp. Math. **270**, Amer. Math. Soc. (2000), 261–274.
* **[Xiao24]** S. Y. Xiao, *Hilbert's tenth problem for systems of diagonal quadratic forms, and Büchi's problem*, arXiv:2412.16740 (2024).
