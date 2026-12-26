# Chapter 8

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

test