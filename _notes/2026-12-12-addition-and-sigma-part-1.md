---
permalink: /notes/addition-and-sigma-part-1/
layout: post
title:  "Addition and the Sum of Divisors, Part I: A Simple Question"
date:   2026-12-12 12:55:00 -0500
categories: logic number_theory
katex: True
---
## The Question
Here is a function you may not have met: $\sigma(n)$ adds up all the divisors of $n$.
For example, the divisors of $6$ are $1,2,3$ and $6$, so

$$\sigma(6)=1+2+3+6=12.$$

Now build equations out of whole numbers, unknowns, addition and $\sigma$, nested however you like, such as

$$\sigma(x)=x+1 \qquad\text{or}\qquad \sigma(\sigma(x)+y)=x+y+7.$$

Does a given equation like this have a solution in whole numbers?
Could a computer always tell you?

> ***<font color="purple">Brain Teaser</font>***: *<font color="black">Is there a computer program that can look at any equation built from addition and $\sigma$, and always tell you whether it has a solution?</font>*

Where does a question like this come from?
We start with a much simpler one.

<br>
## Motivation
> ***<font color="purple">Simple Question</font>***: *<font color="black">If I give you an equation, can you always tell whether it has a solution?</font>*

Throughout, we work with the whole numbers $\N=\{0,1,2,3,\dots\}$.

One approach is to search: try every possible value of the unknowns, one after another.
If a solution exists, the search finds it eventually.
So far, so good!
But if there is no solution, the search runs forever, and we never get to say "no".

For polynomial equations, built from unknowns and integers using addition, subtraction and multiplication, this is the tenth problem on David Hilbert's famous list of 1900 [Hil00].
Hilbert asked for a method, which today means a computer program, that takes any polynomial equation, always stops, and correctly answers "yes, there is a solution" or "no, there is none".

It took seventy years to settle, and the answer is **no**.
Martin Davis, Hilary Putnam and Julia Robinson proved in 1961 that no such program exists for the bigger class of *exponential* equations, in which unknowns may also appear as exponents [DPR61].
In 1970 Yuri Matiyasevich finished the job by showing that exponentiation can itself be expressed by polynomial equations [Mat70].
Davis wrote the whole story up in 1973 [Davis73].
The result is called the DPRM theorem, after the four of them, and its exact statement is ***<font color="purple">Theorem 2.1 (DPRM)</font>*** in the **Appendix**.
It is the one big theorem we will borrow without proof, because its proof would fill a book.
(It has been checked by computer, too; Part VI gives the details and the credits.)

Hang on, though: how can anyone prove that *no* program exists?
That sounds like a claim about every program anyone could ever write.
**Lemma A1.2** in the Appendix shows how it is done, with the classic example that goes back to Alan Turing [Tur36].

<br>
## Addition Alone
So multiplication makes equations undecidable.
But is it the multiplication that does the damage?

Take multiplication away, keep only addition, and the answer flips: Mojżesz Presburger showed in 1929 that a program *can* decide every statement about whole numbers built from addition alone [Pres29].

* Addition alone: decidable [Pres29].
* Addition and multiplication: undecidable [DPR61, Mat70].

Somewhere between the two, decidability is lost.
For almost a century people have explored that in-between zone, adding to addition some weaker relative of multiplication and asking whether a program can still decide everything; Alexis Bès's survey tells that story [Bes02].

And $\sigma$ lives right in that zone.
Multiplication hides inside it, since divisors are defined by products.
Yet an equation in $+$ and $\sigma$ can never multiply two unknowns together: there is no way to write $x\cdot y$.
That is why our ***<font color="purple">Brain Teaser</font>*** is a real question: which side of the line does $\sigma$ fall on?

<br>
## Equations in $+$ and $\sigma$
To answer it, we first need to be precise about what our equations are.

A **divisor** of a whole number $n\geq1$ is a whole number $d\geq1$ such that $n=d\cdot e$ for some whole number $e$.
For example, the divisors of $9$ are $1,3$ and $9$.
The **sum-of-divisors function** is

$$\sigma(n)=\sum_{d\mid n}d \qquad (n\geq1),$$

where $d\mid n$ means "$d$ is a divisor of $n$".
We also set $\sigma(0)=0$, so that $\sigma$ makes sense on all of $\N$.
A few more values:

<center>$$\begin{aligned}
\sigma(1)&=1, & \sigma(7)&=1+7=8, & \sigma(9)&=1+3+9=13.
\end{aligned}$$</center>

A **$(+,\sigma)$-term** is anything built from unknowns $x,y,z,\dots$ and constants $0,1,2,\dots$ using addition and $\sigma$, nested as deeply as we like:

$$x, \qquad 7, \qquad x+y+3, \qquad \sigma(x+1), \qquad \sigma(\sigma(x))+2x.$$

Here $2x$ is shorthand for $x+x$; multiplying by a *constant* is just repeated addition.
A **$(+,\sigma)$-equation** is an equation $s=t$ between two such terms, and a **system** is a finite list of equations that must all hold at once.
A **solution** in $\N$ gives each unknown a whole number so that every equation holds.

<br>
## What Can Equations Say?
Before we can tell whether equations can be decided, we need to know what they can *say*.

Look at $\sigma(7)=7+1$.
A prime $p$ has only the divisors $1$ and $p$, so $\sigma(p)=p+1$.
In Part II we prove the converse (Lemma 3.1): $\sigma(x)=x+1$ happens *only* when $x$ is prime.
So the single equation $\sigma(x)=x+1$ is a prime detector!

Other statements need a helper unknown.
The number $x$ is even exactly when there is a $y$ with $x=y+y$.
And "less than or equal to" works the same way.

> ***<font color="purple">Lemma S1.1</font>***
> <font color="black">For $u,v\in\N$, $u\leq v$ if and only if there is $k\in\N$ with $u+k=v$. Likewise, $u<v$ if and only if there is $k\in\N$ with $u+k+1=v$.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">If $u\leq v$, take $k=v-u$, which is a whole number; then $u+k=v$. Conversely, if $u+k=v$ with $k\geq0$, then $v-u=k\geq0$, so $u\leq v$. For the strict version, $u<v$ means $u+1\leq v$, and we apply the first part to $u+1$ and $v$.</font>

So we may use $\leq$ and $<$ freely in our systems: each one costs a single helper unknown.
The helpers are *witnesses*: the statement is true exactly when witnesses exist.
That is the idea behind the key definition of the article [Jon26, Section 2].

> ***<font color="purple">Definition (existentially definable)</font>***
> <font color="black">A relation $R\subseteq\N^k$ is *existentially definable* in $\langle\N;+,\sigma,0,1\rangle$ if there is a system of $(+,\sigma)$-equations in unknowns $x_1,\dots,x_k,y_1,\dots,y_m$ such that a tuple $(x_1,\dots,x_k)$ lies in $R$ exactly when there are values of $y_1,\dots,y_m$ that make every equation of the system true.</font>

"Existential" refers to the "there exist $y_1,\dots,y_m$".
The notation $\langle\N;+,\sigma,0,1\rangle$ is just a list of what we are allowed to use: whole numbers, addition, $\sigma$, and constants.
In this language our ***<font color="purple">Brain Teaser</font>*** asks whether the **existential theory** of $\langle\N;+,\sigma,0,1\rangle$ is decidable: is there a program that decides, for every system of $(+,\sigma)$-equations, whether it has a solution?

So equations in $+$ and $\sigma$ can say "is prime", "is even" and "is at most".
Here is the natural next thing to ask.

> ***<font color="purple">Simple Question 2</font>***: *<font color="black">Can equations in $+$ and $\sigma$ say "$z=x\cdot y$"?</font>*

If they can, the ***<font color="purple">Brain Teaser</font>*** is settled.
Every polynomial equation could then be rewritten as a system of $(+,\sigma)$-equations with the same solutions, and a program deciding those systems would decide polynomial equations too, which DPRM says is impossible.
This is the remark after Theorem 2.1 in the article, and **Lemmas A1.1 and A1.3** in the Appendix work it out step by step.

One detail matters here: our equations only ever say "there exist".
If we may also say "for every" and "not", this question was answered long ago.
Putnam showed in 1957 that, in that richer language, multiplication can be defined from addition and the set of squares [Put57].
Since an odd number $x$ is a square exactly when $\sigma(x)$ is odd (Lemma 3.2, coming in Part II), multiplication can then be defined from $+$ and $\sigma$ too; both appear in Ivan Korec's list of structures that can define $+$ and $\times$ [Kor01, items 3.8 and 3.9 of Section 2].
But those definitions need "for every", and an equation can't say "for every": a solution can point at numbers that exist, but it can't promise that some number doesn't.
So ***<font color="purple">Simple Question 2</font>*** is a genuinely new question.

<br>
## One Equation or Many?
There is one more wrinkle.
Our ***<font color="purple">Brain Teaser</font>*** is about a single equation, while ***<font color="purple">Simple Question 2</font>*** produces *systems* of equations.
Hilbert also asked about single equations, and for polynomials the difference doesn't matter, thanks to a neat trick.

> ***<font color="purple">Lemma S1.2</font>***
> <font color="black">Let $P_1,\dots,P_k$ be integers. Then $P_1=P_2=\dots=P_k=0$ if and only if $P_1^2+P_2^2+\dots+P_k^2=0$.</font>
>
> ***<font color="purple">Proof</font>***
> <font color="black">If every $P_i=0$, the sum of squares is $0$. Conversely, every square is at least $0$. So if some $P_j\neq0$, then $P_j^2\geq1$, and the sum is at least $P_j^2\geq1$, so it is not $0$.</font>

So any system of polynomial equations squeezes into one equation.
But the trick squares things, and squaring is multiplication, which is exactly what we don't have.

> ***<font color="purple">Simple Question 3</font>***: *<font color="black">Can a system of $(+,\sigma)$-equations be squeezed into a single $(+,\sigma)$-equation?</font>*

<br>
## The Answer
The answer to both simple questions is yes.
Here are the three main results of the article [Jon26], exactly as stated there.

> ***<font color="purple">Theorem A</font>***
> <font color="black">Multiplication is existentially definable in $\langle\N;+,\sigma,0,1\rangle$. Consequently the existential theory of this structure is undecidable: there is no algorithm which decides, for every finite system of $(+,\sigma)$-equations, whether it has a solution in $\N$. The same holds for solutions in the positive integers, and no algorithm decides whether such a system has only finitely many solutions.</font>

The last clause, about *finitely many* solutions, takes one extra line, given in Part IV (compare Davis [Dav72] for polynomial equations).

> ***<font color="purple">Theorem B</font>***
> <font color="black">Every finite system of $(+,\sigma)$-equations can be transformed effectively into a single $(+,\sigma)$-equation, with one additional variable for each equation of the system, such that an assignment satisfies the system if and only if it extends to a solution of the single equation. Consequently there is no algorithm which decides whether a single $(+,\sigma)$-equation has a solution in $\N$, or in the positive integers. This remains true for equations in which $\sigma$ is nested at most twice.</font>

"Effectively" means a program can carry out the squeezing.
"Nested at most twice" means a term like $\sigma(\sigma(x)+x)$ may appear, but $\sigma(\sigma(\sigma(x)))$ is never needed.

So the answer to our ***<font color="purple">Brain Teaser</font>*** is **no**: no program can decide every equation in $+$ and $\sigma$.
Adding $\sigma$ to addition is already enough to lose decidability.

And our curiosity is rewarded with a bonus.
The proof of Theorem A uses $\sigma$ for exactly two jobs: detecting primes ($\sigma(n)=n+1$) and detecting odd squares (for odd $n$, $\sigma(n)$ is odd exactly when $n$ is a square).
Everything else uses addition alone.
So the same proof works anywhere primes and odd squares can be detected.

> ***<font color="purple">Theorem C</font>***
> <font color="black">The existential theories of the structures $\langle\N;+,\mathrm{P},\mathrm{Sq},0,1\rangle$, $\langle\N;+,\tau,0,1\rangle$ and $\langle\Z;+,\mathrm{P},\mathrm{Sq},0,1\rangle$ are undecidable, and multiplication is existentially definable in the first two. More generally, in any expansion of $\langle\N;+,0,1\rangle$ by finitely many unary or binary relations in which the primes and the odd squares are existentially definable, multiplication is existentially definable.</font>

Here $\mathrm{P}$ is the set of primes, $\mathrm{Sq}$ the set of squares $\{0,1,4,9,\dots\}$, and $\tau(n)$ the *number* of divisors of $n$ (so $\tau(6)=4$ and $\tau(9)=3$).
"Expansion by relations" means that, besides $+$, we may use statements like "$x$ is prime" or "$x$ is a square" as building blocks.
The third structure, on all the integers $\Z$, also uses Lagrange's theorem that every whole number is a sum of four squares; Part IV gives the details and the credit.

To my knowledge (literature search of December 2026), Theorems A, B and C have not appeared before.
Two new ideas carry the proof: the *anchoring lemma* (Lemma 5.1, Part III), which recovers the squaring function on all of $\N$ from the squares of the primes and the odd squares, and the one-sided test $\sigma(2N)\geq2\sigma(N)+1$, with equality exactly at the powers of $2$ (Lemma 8.1, Part V), which does the squeezing.

<br>
## The Road Ahead
Questions remain, the biggest being: how on earth can $\sigma$, which never multiplies two unknowns, manufacture a product?
Each of the next posts answers one natural question on the way.

* **Part II.** *How can an equation tell that a number is prime, or an odd square?* (Lemmas 3.1 and 3.2.)
* **Part III.** *Can we pin down $x^2$, first for primes and then for every $x$?* (Lemma 4.1, the *prime window*; Corollary 4.2; Lemma 5.1, the *anchoring lemma*; Theorem 5.3.)
* **Part IV.** *From squaring, can we get multiplication?* Yes, through $(x+y)^2=x^2+y^2+2xy$ (Theorem 6.1), and that proves Theorems A and C.
* **Part V.** *How do we squeeze a system into one equation?* With the one-sided test $\sigma(2N)\geq2\sigma(N)+1$ (Lemmas 8.1 and 8.2), and that proves Theorem B.
* **Part VI.** *What exactly has the computer checked, and what is still open?* (The Lean formalization, and Questions 10.1–10.4.)

Next time: how does $\sigma$ know that a number is prime?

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
Lemma and theorem numbers follow the article [Jon26]; results numbered S1.x and A1.x are extra results of this post.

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
