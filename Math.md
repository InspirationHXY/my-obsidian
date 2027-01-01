# Chapter 1 SPEAKING MATHMATICALLY
## 1.1 Variables
- look variable as a placeholder
### Some Important Kinds of Mathematical Statements
- A **universal statement** says that a certain property is true for all elements in a set.
(For example: All positive numbers are greater than zero.)
- A **conditional statement** says that if one thing is true then some other thing also
has to be true.
- Given a property that may or may not be true, an **existential statement** says that
there is at least one thing for which the property is true.
### Universal Conditional Statements
- A **universal conditional statement** is a statement that is both universal and conditional.
- universal conditional statements can berewritten in ways that make them appear to be purely universal or purely conditional.
- eg:For every animal a, if a is a dog, then a is a mammal.
### Universal Existential Statements
- A **universal existential statement** is a statement that is universal because its first part says that a certain property is true for all objects of a given type, and it is existential because its second part asserts the existence of something.
- eg:Every real number has an additive inverse.
### Existential Universal Statements
- An **existential universal statement** is a statement that is existential because its first part
asserts that a certain object exists and is universal because its second part says that the
object satisfies a certain property for all things of a certain kind.
- eg: There is a positive integer that is less than or equal to every positive integer.

## 1.2 The Language of Sets
### Set-Roster Notation
- If S is a set, the notation $x$ $\in S$ means that $x$ is an element of $S$. The notation $x \notin S$
means that $x$ is not an element of $S$. A set may be specified using the **set-roster
notation** by writing all of its elements between braces. For example, **{1, 2, 3}** denotes
the set whose elements are 1, 2, and 3. A variation of the notation is sometimes used
to describe a very large set, as when we write **{1, 2, 3,... , 100}** to refer to the set of
all integers from 1 to 100. A similar notation can also describe an infinite set, as when
we write **{1, 2, 3, ...}** to refer to the set of all positive integers. (The symbol ... is
called an ellipsis and is read “and so forth.”)
### Set-Builder Notation
- Let $S$ denote a set and let $P(x)$ be a property that elements of $S$ may or may not satisfy.
We may define a new set to be **the set of all elements $x$ in $S$ such that $P(x)$ is true**.
We denote this set as follows: {$x \in S | P(x)$}
### Subsets
#### Definition
- If $A$ and $B$ are sets, then $A$ is called a $subset$ of $B$, written $A \subseteq B$, if, and only if, every element of $A$ is also an element of $B$.
  Symbolically:
  $A \subseteq B$ means that for every element $x$,if $x \in A$ then $x \in B$.
  The phrases $A$ is *contained in* $B$ and $B$ *contains* $A$ are alternative ways of saying that
  $A$ is a subset of $B$.
- $A \not\subset B$ means that there is at least one element $x$ such that $x \in A \ and\  x \notin B$.
# Chapter 8 Properties of Relations

## 8.3 Equivalence Relations
### The Relation Induced by Partition
#### Definition
- Given a partition of a set $A$, the relation induced by the partition, $R$, is defined on $A$ as follows: For every $x, y \in$ $A$,   $x \mathrel{R} y$  $\iff$   there  is a subset $A_i$ of the partition such that both $x$ and $y$ are $\in$$A_i$.   
#### Theorem 8.3.1
- Let $A$ be a set with a partition and let $R$ be the relation induced by the partition. Then $R$ is reflexive, symmetric, and transitive.

### Definition of an Equivalence Relation
#### Definition
- Let $A$ be a set and $R$ a relation on $A$. $R$ is an equivalence relation if, and only if, $R$ is reflexive, symmetric, and transitive.
### Equivalence Classes of an Equivalence Relation
#### Definition
- Suppose $A$ is a set and $R$ is an equivalence relation on $A$. For each element a in $A$, the equivalence class of $a$, denoted [a] and called the class of a for short, is the set of all elements $x$ in $A$ such that $x$ is related to $a$ by $R$. 
  In symbols:   [a] = {$x$  $\in A \ |\  x \ R \ a$}
- The procedural version of this definition is 
  for every $x  \in \ A , x \in [a] \iff x \mathrel{R} a$
#### Lemma 8.3.2
- Suppose $A$ is a set, $R$ is an equivalence relation on $A$, and $a$ and $b$ are elements of $A$. If $a \ R \ b$, then [a] = [b].
#### Lemma 8.3.3
- If $A$ is a set, $R$ is an equivalence relation on $A$, and $a$ and $b$ are elements of $A$, then
  either [a] $\cap$ [b] = $\emptyset$  or [a] = [b]
- Note: if $p$ then ($q \ or\  r$)  $\equiv$ if ($p$ and not $q$) then $r$ $\equiv$ if ($P$ and not $r$) then $q$
#### Lemma 8.3.4 The Partition Induced by an Equivalence Relation
- If $A$ is a set and $R$ is an equivalence relation on $A$, then the distinct equivalence classes of $R$ form a partition of $A$; that is, the union of the equivalence classes is all of $A$, and the intersection of any two distinct classes is empty.
### Congruence Modulo n
- Let R be the relation of congruence modulo 3 on the set $\mathbb{Z}$ of all integers.That is, for all integers $m$ and $n$.  <br>$m$ $\mathrel{R}$ $n$ $\iff$ 3 |($m - n$) <br>Describe the distinct equivalence classes of $R$.
- \[0] = [3] = [6] = ... and so on 
- Note: an equivalence class may have many different names. 
#### Definition 
- Suppose $R$ is an equivalence relation on a set $A$$ and $S$ is an equivalence class of $R$. A representative of the class $S$ is any element $a$ such that [a] = $S$.
#### Definition 
- Let $m$ and $n$ be integers and let $d$ be a positive integer. We say that $m$ $\text{is congruent to n modulo d}$ and write<br> $m \equiv n \pmod{d}$<br> if, and only if, <br> $d | (m - n)$<br> Symbolically: $m \equiv n \pmod{d}$  $\iff$ $d | (m - n)$.
- Note: congruence modulo “模同余“，等价理解：m和n分别除以d所得到的余数相同
### A Definition for Rational Numbers
- $\dfrac{a}{b}$ 
#### Rational Numbers Are Really Equivalence Classes
- Let A be the set of all ordered pairs of integers for which the second element of the pair is nonzero. Symbolically: A = $\mathbb{Z} \times \{\mathbb{Z} - \{0\}\}$.<br> Define a relation $R$ on $A$ as follows: For all pairs($a$, $b$) and ($c$, $d$) in $A$,<br> $(a,b) \mathrel{R} (c,d)) \iff ad = bc$
- The fact is that $R$ is an equivalence relation.
- The condition for two rational numbers are equal is same as the condition for two ordered pairs to be related.