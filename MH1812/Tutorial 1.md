Tutorial outline

### Chapter 1.1

- Recognise different types of numbers (natural, integer,  
real, rational, irrational, prime, even, modulo n).  

- Use Euclidean division to find the remainder.  

- Determine which integers are congruent modulo a  
positive integer.  

- Decide whether particular sets of numbers are closed  
under a given operator

### Chapter 2.1

Let’s recap…  
• We have covered:  
– Proposition (Compound Propositions)  
– Paradox  
– Contradiction  
– Tautology  
– Equivalent Expressions  
• Basic logical operators (and De Morgan’s laws):  
– Negation  
– Conjunction  
– Disjunction


### Tutorial notes

- **Rational numbers** (symbol Q), real numbers that can be represented in the form p/q (where p and q are integers)
- **Irrational numbers** (no symbol lmao), real num that cannot be represented as above

Example: Prove $\sqrt6$ is irrational

Suppose $\sqrt6=\frac{p}{q}$ for integers p, q such that gcd(p,q) = 1 (Simplified fraction)
Then $6q^2=p^2$
Since LHS is even, RHS must be even i.e. $p^2$ is even
This implies that p is even as p = 2r for some integer r

Then $6q^2=\left(2r\right)^2$
$3q^2=2r^2$
Since RHS is even, LHS is even, which implies that $q^2$ is even, so q is even

This contradicts the assumption that the gcd(p,q) = 1

Therefore $\sqrt6$ cannot be written in the form of p/q i.e. it is irrational


#### Modulo stuff

a ≡ b (mod n) <-> a = qn + b <-> n | (a-b)

> Think of (mod n) not attached to the RHS but instead referencing the whole congurence eqn

##### e.g. 17 (mod 5) ≡ 12 (mod 5) ≡ -3 (mod 5) ...

a mod n denotes the smallest b >= 0 such that a ≡ b(mod n) A.K,A the remainder of a/n

Addition: 11 mod 5 + (-3 mod 5) ≡ 8(mod 5)
Multiplication: 11 mod 5 * (-3 mod 5) ≡ -33(mod 5) ≡ fill in later

> **Notation**
> a ≡ b(mod n) <- take note of the bracket, important for congurence, shows relationship not equivalence
> or
> a mod n = b <- This is a math operation, returns a number

17 mod 5 = 7 X
17 mod 5 ≡ 7 (mod 5) ✔
17 mod 5 ≡ 7 mod 5 X


##### Example, Compute $3^{2025}$ mod 5

3 ≡ 3 (mod 5)
$3^2$ ≡ 4 (mod 5)
$3^3$ ≡ ($3^2$ \* 3) ≡ 4 * 3 ≡ 2 (mod 5)
$3^4$ ≡ ($3^3$ \* 3) ≡ 2 * 3 ≡ 1 (mod 5)

$3^{2025}$ = $3^4$ \* $3^4$ \* $3^4$ \* ... \* $3^4$ \* 3 
&nbsp &nbsp &nbsp &nbsp &nbsp ≡ 1 \* 1 \* ... \* 1 \* 3 ≡ 3 (mod 5)

Therefore, $3^{2025}$ mod 5 = 3

OR

$3^2$ ≡ -1 (mod 5)

$3^{2025}$ ≡ $3^{2*1012}$ \* 3
&nbsp &nbsp &nbsp &nbsp &nbsp ≡ $-1^{1012}$ \* 3
&nbsp &nbsp &nbsp &nbsp &nbsp ≡ 3 (mod 5)

#### Operator closure

Example:
Let S1 = {2,3,5}, S2 = {0,3}, Δ = "addition mod 6". Is S1 closed under Δ? Is S2 closed under Δ?

 | 
--|--
2 Δ 2 = 4 ∉ S1<br>2 Δ 5 = 1 ∉ S1 | 0 Δ 0 = 0 <br>0 Δ 0 = 0 <br>0 Δ 3 = 3 <br>3 Δ 0 = 3 <br>3 Δ 3 = 3<br>All are ∈ S2