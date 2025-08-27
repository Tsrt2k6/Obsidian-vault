## Chapter 2.2: Propositional Logic (II)

#### Connectives

**Negation** (not): ¬ p
**Disjunction** (or): p ∨ q
**Conjunction** (and): p ∧ q
**Conditional** (implies): p → q ≡ ¬ p ∨ q
**Biconditional** (iff): p ↔ q


 |
--|--
 Symbols|≡ → Equivalent to (same truth table, btw this isnt congurence)<br>≜ → Equal by definition (from word to logical expression)
 Axioms|T ≡ Tautology<br>C ≡ Contradiction<br>¬ T ≡ F ≡ C<br>¬ F ≡ T ≡ ¬ C
 Commutativity|p ∧ q ≡ q ∧ p<br>p ∨ q ≡ q ∨ p
 Double Negation:|￢(￢p) ≡ p
 **De Morgan:**|￢(p ∧ q) ≡ ￢p ∨ ￢q (conjunction to disjunction)<br>￢(p ∨ q) ≡ ￢p ∧ ￢q
 **Idempotent:**|p ∧ p ≡ p<br>p ∨ p ≡ p
 **Absorption:**|p ∨ (p ∧ q) ≡ p<br>==p ∧ (p ∨ q) ≡ p==
 **\*\*\*Distributivity:**|p ∧ (q ∨ r) ≡ (p ∧ q) ∨ (p ∧ r)<br>==p ∨ (q ∧ r) ≡ (p ∨ q) ∧ (p ∨ r)==<br>Basically: a \* (b + c) ≡ (a \* b) + (a \* c)
 
#### Conditional Operator

if p then q ≜ p → q

When p is True, return the value of q
Else return True

> Basically only the behaviour when p is True is defined.
> The statement is vacuously true / true by default, thus the statement returns True when p is **NOT** True

Thus the Truth table is as shown:

p|q|p → q
--|--|--
T|T|T
T|F|F
<u>**F**<u/>|T|<u>**F**<u/>
<u>**F**<u/>|F|<u>**T**<u/>

#### Converse, Inverse, Contrapositive

Statement|p → q
--|--
Converse|q → p
Inverse|￢p → ￢q
Contrapositive|￢q → ￢p

> Important theorem: ￢q → ￢p ≡ p → q
>
> Proof:
> ￢q → ￢p  
≡ ￢(￢q) ∨ ￢p  
≡ q ∨ ￢p  
≡ ￢p ∨ q  
≡ p → q

<br>

#### Only if

p only if q ≜ ￢q → ￢p
- ￢q → ￢p is the contrapositive of p → q

#### Sufficient and necessary conditions

When p → q, p is called a sufficient condition for q,  
q is a necessary condition for p


#### Biconditional

The biconditional of p and q: p ↔ q ≜ (p → q) ∧ (q → p)  
- True only when p and q have identical truth value
- q if and only if p

Basically a normal python `if p == q`


#### Operatior precedence:
Lmao

## Chapter 2.3: Propositional Logic (III)

> [!info] Arguments
An argument is a sequence of statements. The last statement  
is called the conclusion. All the previous statements are  
called premises (or assumptions/hypotheses)


> [!tip] Valid Arguments
> A valid argument is an argument where the  
conclusion is true if the premises are all true.
> A series of statements form a valid argument if  
and only if “the conjunction of premises implying  
the conclusion” is a tautology.
> e.g. (Premise) ∧ (Premise) → Conclusion

![[Pasted image 20250821100556.png]]

![[Pasted image 20250821100740.png]]

![[Pasted image 20250821100811.png]]