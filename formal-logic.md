---
title: Formal Logic
permalink: /formal-logic
nav_order: 1
---

# Formal Logic

## Theories

The objects we deal with in math are *formulas* (informally, these are statements). We take some starting formulas and some rules for deriving other formulas from existing formulas (these are called *axioms*), and then we see what other formulas and rules (basically "shortcuts" since they're derived from existing rules) we can derive (these are called *theorems*, and their derivations are *proofs*). If it is possible to derive a formula in this way, we say that we *have* that formula; we refer to the collection of all the formulas we have as our *theory*.

Proofs often end in $\blacksquare$ (cf. [here](https://en.wikipedia.org/wiki/Tombstone_(typography))); this symbol is not actually an integral part of a proof, but it is nice to have as a little mark of achievement.

## "Building" Formulas

We "build" formulas out of four types of "building block": *logical connectives*, *quantifiers*, *predicates*, and *sets*.

### Logical Connectives

(Informally, these are modifiers of statements, like "and" or "not".)

Logical connectives are essentially "frames" with a certain number of ordered "slots", into each of which we "fit" a logical connective, a quantifier, or a predicate.

### Quantifiers

(Informally, these are ways of generalizing a formula in some way, like "for all sets" or "for some set".)

Quantifiers are similar to logical connectives, but they have only one "slot" for a logical connective, quantifier, or predicate, and they have the option to *bind* (essentially "filling") any open "slot" for a set contained within their "slot" (called their *scope*).

### Predicates

(Informally, these are statements that can be made about sets, like "is less than".)

Predicates are like logical connectives in that they are also essentially "frames" with a certain number of ordered "slots", but these "slots" are for sets instead.

### Sets

(Informally, these are unordered collections of distinct objects. More detail on these in [Set Theory](/set-theory).)

Sets are essentially the smallest "pieces" we "build" with.

### Arity

The *arity* of a logical connective is the number of "open slots" it has for logical connectives, quantifiers, or predicates; similarly, the arity of a predicate is the number of "open slots" it has for sets. If something has arity 0, it is called *nullary*; if something has arity 1, it is called *unary*; if something has arity 2, it is called *binary*; if something has arity 3, it is called *ternary*; and if something has any other arity, it is called *[that number]-ary* (e.g., something with arity 8 would be called *8-ary*).

It follows that a nullary logical connective is a predicate. Binary predicates are called *relations*, and nullary predicates are what we call formulas. 

Thus, the process of "building" a formula goes like this: Start with either a logical connective, a quantifier, or a predicate. In the case of a predicate, "slot" a set into each "slot" (making the predicate nullary), and you're done. In the case of a logical connective or quantifier, "nest" logical connectives or quantifiers within "slots" at your discretion, iterating this until "ending the chain" by "slotting in" predicates everywhere and then binding "slots" of those predicates to quantifiers at your discretion (provided, of course, that each "slot" is within the scope of each quantifier), making the logical connective nullary (i.e., converting it to a predicate). Then, "fill in" the remaining "empty slots" with sets.

### Our Primitive "Building Blocks"

We have four primitive logical connectives: a unary one called the *negation* (informally: "not") and three binary ones called the *conjunction* (informally: "and"), the *conditional* (informally: "implies"), and the *biconditional* (informally: "means the same thing as"); one primitive quantifier, the *universal quantifier* (informally: "for all sets"); and two primitive predicates, the *equality relation* (informally: "is the same as") and the *elementhood relation* (informally: "is contained within"). We build all other logical connectives, quantifiers, and predicates from these.

To every non-nullary predicate $p$ such that we have $\exists! x \; p(x)$ there corresponds a set $\chi$ for which we have $p(\chi)$. (See below for what this means.)

## Notation

While in principle we could just talk about formulas in natural language (e.g., "We have the conditional of the conjunction of the..."), it would get unwieldy very quickly. For this reason, we frequently introduce special notation for things. The notation is, of course, entirely a matter of aesthetics; it just needs to be clear what the notation is meant to represent. Here is some basic notation we use:

We use $\neg p$ to denote the negation of $p$ (i.e., the "slotting" of any object, here referred to as $p$, into the negation's "slot").

We use $p \wedge q$ to denote the conjunction of $p$ and $q$.

We use $p \rightarrow q$ to denote the conditional of $p$ and $q$.

We use $p \leftrightarrow q$ to denote the biconditional of $p$ and $q$.

We use $\forall x \; p(x)$ to denote the binding of certain "slots" of $p$ by the universal quantifier (where $p(x)$ is used to mean the "filling" of those slots of $p$ by $x$). The use of $x$ in particular for this example is an entirely aesthetic choice; it is just our way of "linking" a slot to this quantifier. We can use whatever we want in place of $x$ so long as it is clear what we mean; when a symbol (or group of symbols, or what have you) is used in this way, it is referred to as a *dummy variable*.

We use $x = y$ to denote the equality relation of $x$ and $y$.

We use $x \in y$ to denote the elementhood relation of $x$ and $y$.

We use parentheses $(\;)$ and brackets $[\;]$ as *delimiters* to make it clear which predicates, logical connectives, or quantifiers are being "slotted into" which (they essentially tell us, "Treat everything in here as one object").

We use $p \vee q$ to denote $\neg ((\neg p) \wedge \neg q)$. We call this binary logical connective (i.e., the negation of the conjunction of the negation and the negation) the *disjunction* (informally: "or").

We use $\exists x \; p(x)$ to denote $\neg \forall x \; \neg p(x)$ (where $p(x)$ is used in the same way as above) (informally: "For at least one set $x$, $p(x)$"). We call this quantifier the *existential quantifier* (informally: "for at least one set").

We use $\exists! x \; p(x)$ to denote $(\exists x \; p(x)) \wedge \forall y \; \forall z \; [(p(y) \wedge p(z)) \rightarrow y = z]$, where each occurrence of $p$ is "linked": Whatever "goes in", say, the second "slot" of the first occurrence of $p$ "goes in" the second "slot" of every other. We call this quantifier the *unique existential quantifier* (informally: "for exactly one set").

## Our Core Axioms

These are only some of our axioms. The rest will be introduced in [Set Theory](/set-theory), but those do not dictate what we can do with different "building blocks" as much as these do, so we consider them auxiliary in that sense.

### Axiom: Negation Definition

For any formulas $p$ and $q$, we have

$$((p \rightarrow q) \wedge \neg q) \rightarrow \neg p,$$

$$((p \rightarrow \neg q) \wedge q) \rightarrow \neg p,$$

$$[((\neg p) \rightarrow q) \wedge \neg q] \rightarrow p,$$

and 
 
$$[((\neg p) \rightarrow \neg q) \wedge q] \rightarrow p.$$

### Axiom: Conjunction Definition

For any two formulas $p$ and $q$, we have $p \wedge q$ if and only if we have both $p$ and $q$.

### Axiom: Conditional Definition

For any two formulas $p$ and $q$, we have $p \rightarrow q$ if and only if having $p$ entails having $q$.

### Axiom: Biconditional Definition

For any formulas $p$ and $q$, if we have $p \leftrightarrow q$, then we may freely interchange $p$ and $q$.

We also have $((p \rightarrow q) \wedge (q \rightarrow p)) \rightarrow (p \leftrightarrow q)$ for any formulas $p$ and $q$.

### Axiom: Universal Quantifier Definition

For any predicate $p$, provided $\forall x \; p(x)$ is nullary, we have $\forall x \; p(x)$ if and only if we have $p(x)$ for any set $x$.

### Axiom: Equality Relation Definition

For any sets $x$ and $y$, if we have $x = y$, then we may freely interchange $x$ and $y$.

We have $\forall x \; x = x$.

## Some Basic Theorems

### Theorem: Negation Is Cyclic

For any formula $p$, we have $(\neg \neg p) \leftrightarrow p$.

**Proof.** We have

$$\tag*{(1)} [((\neg p) \rightarrow \neg p) \wedge \neg \neg p] \rightarrow p$$

and

$$\tag*{(2)} [((\neg p) \rightarrow \neg p) \wedge p] \rightarrow \neg \neg p$$

by [Negation Definition](/formal-logic#axiom-negation-definition), and we clearly also have $(\neg p) \rightarrow \neg p$ by [Conditional Definition](/formal-logic#axiom-conditional-definition) since having $\neg p$ obviously entails having $\neg p$. Thus:

If we have $\neg \neg p$, then it follows that we have

$$[((\neg p) \rightarrow \neg p) \wedge \neg \neg p]$$

by [Conjunction Definition](/formal-logic#axiom-conjunction-definition) and thus that we have $p$ by $(1)$ and [Conditional Definition](/formal-logic#axiom-conditional-definition).

If we have $p$, then it follows that we have

$$[((\neg p) \rightarrow \neg p) \wedge p]$$

by [Conjunction Definition](/formal-logic#axiom-conjunction-definition) and thus that we have $\neg \neg p$ by $(2)$ and [Conditional Definition](/formal-logic#axiom-conditional-definition).

Therefore, by [Conditional Definition](/formal-logic#axiom-conditional-definition), we have $(\neg \neg p) \rightarrow p$ and $p \rightarrow \neg \neg p$, so by [Conjunction Definition](/formal-logic#axiom-conjunction-definition), [Conditional Definition](/formal-logic#axiom-conditional-definition), and [Biconditional Definition](/formal-logic#axiom-biconditional-definition), we reach our result. $\blacksquare$

### Theorem: Conjunction Is Commutative and Associative

For any formulas $p_1$ through $p_n$ ($n$ being some number), where $q$ is an arbitrary *parenthesization* (i.e., elimination of ambiguity in notation via the addition of parentheses) of $p_1 \wedge \cdots \wedge p_n$ and $r$ is an arbitrary parenthesization of any reordering of $p_1$ through $p_n$ in $p_1 \wedge \cdots \wedge p_n$, we have $q \leftrightarrow r$.

**Proof.** If we have $q$, we may repeatedly apply [Conjunction Definition](/formal-logic#axiom-conjunction-definition) to "break $q$ down", ultimately arriving at $p_1$ through $p_n$ individually. Then, through more applications of [Conjunction Definition](/formal-logic#axiom-conjunction-definition), we may "build back up" to arrive at $r$.

This process works both ways, so if we have $r$, we may arrive at $q$.

Thus, we have $q \rightarrow r$ and $r \rightarrow q$, so by [Conjunction Definition](/formal-logic#axiom-conjunction-definition), [Conditional Definition](/formal-logic#axiom-conditional-definition), and [Biconditional Definition](/formal-logic#axiom-biconditional-definition), we reach our result. $\blacksquare$

### Theorem: Conjunction Is Idempotent

For all formulas $p$, we have $p \leftrightarrow (p \wedge p)$.

**Proof.** If we have $p$, then we certainly have $p$ and have $p$, so we have $p \wedge p$ by [Conjunction Definition](/formal-logic#axiom-conjunction-definition). 

If we have $p \wedge p$, then we have $p$ by [Conjunction Definition](/formal-logic#axiom-conjunction-definition).

Thus, we have $(p \rightarrow (p \wedge p)) \wedge ((p \wedge p) \rightarrow p)$ and so reach our result using [Biconditional Definition](/formal-logic#axiom-biconditional-definition). $\blacksquare$

### Theorem: Conditional Is Reflexive

We have $p \rightarrow p$ for all formulas $p$.

**Proof.** If we have $p$, obviously we have $p$. The result follows from [Conditional Definition](/formal-logic#axiom-conditional-definition). $\blacksquare$

### Theorem: Conditional Is Transitive

We have $((p \rightarrow q) \wedge (q \rightarrow r)) \rightarrow (p \rightarrow r)$ for all formulas $p$, $q$, and $r$.

**Proof.** Suppose we have $(p \rightarrow q) \wedge (q \rightarrow r)$, i.e., we have $p \rightarrow q$ and we have $q \rightarrow r$.

Then if we have $p$, we have $q$ and thus have $r$, so we have $p \rightarrow r$.

The result follows. $\blacksquare$

### Theorem: Biconditional Is Reflexive

We have $p \leftrightarrow p$ for all formulas $p$.

**Proof.** We have $p \rightarrow p$ for all formulas $p$ by [Conditional Is Reflexive](/formal-logic#theorem-conditional-is-reflexive), so we have $(p \rightarrow p) \wedge (p \rightarrow p)$ by [Conjunction Is Idempotent](#theorem-conjunction-is-idempotent) and substitution as per [Biconditional Definition](/formal-logic#axiom-biconditional-definition).

Thus, using [Biconditional Definition](/formal-logic#axiom-biconditional-definition), we have our result. $\blacksquare$

### Theorem: Biconditional Is Symmetric

We have $(p \leftrightarrow q) \leftrightarrow (q \leftrightarrow p)$ for all formulas $p$ and $q$.

**Proof.** If we have $p \leftrightarrow q$, then we may derive $q \leftrightarrow p$ by substitution as per [Biconditional Definition](/formal-logic#axiom-biconditional-definition), and we can do the same thing the other way around. The result follows. $\blacksquare$

### Theorem: Biconditional Is Transitive

We have $((p \leftrightarrow q) \wedge (q \leftrightarrow r)) \rightarrow (p \leftrightarrow r)$ for all formulas $p$, $q$, and $r$.

**Proof.** Suppose we have $(p \leftrightarrow q) \wedge (q \leftrightarrow r)$, i.e., we have $p \leftrightarrow q$ and we have $q \leftrightarrow r$.

Then we have $p \leftrightarrow r$ by substitution of $r$ for $q$ in $p \leftrightarrow q$ as per [Biconditional Definition](/formal-logic#axiom-biconditional-definition). The result follows. $\blacksquare$

### Theorem: Equality Relation Is Symmetric

We have $\forall x \; \forall y \; (x = y \leftrightarrow y = x)$.

**Proof.** For any sets $x$ and $y$, if we have $x = y$, we may derive $y = x$ by substitution as per [Equality Relation Definition](/formal-logic#axiom-equality-relation-definition), and vice versa. Thus, we may derive $x = y \leftrightarrow y = x$ for any sets $x$ and $y$. 

The result follows from applying [Universal Quantifier Definition](/formal-logic#axiom-universal-quantifier-definition) twice. $\blacksquare$

### Theorem: Equality Relation Is Transitive

We have $\forall x \; \forall y \; \forall z \; ((x = y \wedge y = z) \rightarrow x = z)$.

**Proof.** For any sets $x$, $y$, and $z$, if we have $x = y \wedge y = z$, we may arrive at $x = z$ by substitution of $z$ for $y$ in $x = y$ as per [Equality Relation Definition](/formal-logic#axiom-equality-relation-definition); $(x = y \wedge y = z) \rightarrow x = z$ follows.

The result follows from applying [Universal Quantifier Definition](/formal-logic#axiom-universal-quantifier-definition) three times. $\blacksquare$

### Theorem: Addition

We have $p \rightarrow (p \vee q)$ and $p \rightarrow (q \vee p)$ for all formulas $p$ and $q$.

**Proof.** Suppose we have $p$.

Then if we have $\neg (p \vee q)$, i.e., $\neg \neg ((\neg p) \wedge \neg q)$, we may derive $(\neg p) \wedge \neg q$ by substitution from [Negation Is Cyclic](/formal-logic##theorem-negation-is-cyclic), thus deriving $\neg p$.

Thus, we have $[(\neg (p \vee q)) \rightarrow \neg p] \wedge p$; it follows from [Negation Definition](/formal-logic#axiom-negation-definition) that we have $p \vee q$.

We may then conclude that we have $p \rightarrow (p \vee q)$; we may arrive at $p \rightarrow (q \vee p)$ similarly. $\blacksquare$

### Theorem: Disjunctive Syllogism

We have $((p \vee q) \wedge \neg p) \rightarrow q$ and $((p \vee q) \wedge \neg q) \rightarrow p$ for all formulas $p$ and $q$.

**Proof.** Suppose we have $(p \vee q) \wedge \neg p$.

Then if we have $\neg q$, we have $(\neg p) \wedge \neg q$, from which we may derive $\neg \neg ((\neg p) \wedge \neg q)$ using [Negation Is Cyclic](/formal-logic##theorem-negation-is-cyclic), thus arriving at $\neg (p \vee q)$. Hence, we have $(\neg q) \rightarrow \neg (p \vee q)$.

Thus, we have $[(\neg q) \rightarrow \neg (p \vee q)] \wedge (p \vee q)$, and so we may arrive at $q$ using [Negation Definition](/formal-logic#axiom-negation-definition).

This gets us to $((p \vee q) \wedge \neg p) \rightarrow q$; we may do pretty much the same thing to see that we have $((p \vee q) \wedge \neg q) \rightarrow p$. $\blacksquare$

### Theorem: Disjunction Is Commutative and Associative

For any formulas $p_1$ through $p_n$ ($n$ being some number), where $q$ is an arbitrary parenthesization of $p_1 \vee \cdots \vee p_n$ and $r$ is an arbitrary parenthesization of any reordering of $p_1$ through $p_n$ in $p_1 \vee \cdots \vee p_n$, we have $q \leftrightarrow r$.

**Proof.** Both iterated disjunctions can be converted to negated iterated conjunctions of negations: By way of example, for any three formulas $a$, $b$, and $c$, if we have $a \vee (b \vee c)$, we may derive $\neg ((\neg a) \wedge \neg (b \vee c))$, then $\neg [(\neg a) \wedge \neg \neg ((\neg b) \wedge \neg c)]$, then $\neg [(\neg a) \wedge ((\neg b) \wedge \neg c)]$ by [Negation Is Cyclic](/formal-logic##theorem-negation-is-cyclic), and you can see how this would "chain" for more disjunctions.

Thus, we may convert each iterated disjunction to a negated iterated conjunction, apply [Conjunction Is Commutative and Associative](/formal-logic#theorem-conjunction-is-commutative-and-associative), then "run it backwards" to arrive at the other iterated disjunction. 

Thus, we may arrive at $q \rightarrow r$ and $r \rightarrow q$. The result follows. $\blacksquare$

### Theorem: Disjunction Is Idempotent

We have $p \leftrightarrow (p \vee p)$ for all formulas $p$.

**Proof.** If we have $p$, we have $p \vee p$ by [Addition](/formal-logic#theorem-addition).

If we have $p \vee p$, we have $\neg ((\neg p) \wedge \neg p)$, so we have $\neg \neg p$ by [Conjunction Is Idempotent](/formal-logic#theorem-conjunction-is-idempotent) and thus $p$ by [Negation Is Cyclic](/formal-logic##theorem-negation-is-cyclic).

The result follows. $\blacksquare$

### Theorem: Existential Generalization

We have $\forall x \; (p(x) \rightarrow \exists y \; p(y))$ for all predicates $p$ ($p(x)$ being nullary, of course).

**Proof.** Suppose we have $p(x)$ for some set $x$. 

Then if we have $\neg \exists y \; p(y)$, we have $\neg \neg \forall y \; \neg p(y)$, i.e., $\forall y \; \neg p(y)$, so $\neg p(x)$ follows from [Universal Quantifier Definition](/formal-logic#axiom-universal-quantifier-definition). 

Thus, we have $[(\neg \exists y \; p(y)) \rightarrow \neg p(x)] \wedge p(x)$, and so by [Negation Definition](/formal-logic#axiom-negation-definition) we arrive at $\exists y \; p(y)$. 

The result follows from [Universal Quantifier Definition](/formal-logic#axiom-universal-quantifier-definition). $\blacksquare$

### Theorem: Existential Instantiation

We have $[(\exists x \; p(x)) \wedge \forall y \; (p(y) \rightarrow q)] \rightarrow q$ for all predicates $p$ (such that $p(x)$ is nullary) and formulas $q$.

**Proof.** Suppose we have $(\exists x \; p(x)) \wedge \forall y \; (p(y) \rightarrow q)$. 

Then if we have $\neg q$, for any set $x$, we have $(p(x) \rightarrow q) \wedge \neg q$ and so have $\neg p(x)$ by [Negation Definition](/formal-logic#axiom-negation-definition). So, we have $(\neg q) \rightarrow \forall x \; \neg p(x)$. 

Thus, since we have $\exists x \; p(x)$ and thus have $\neg \forall x \; \neg p(x)$, we have $[(\neg q) \rightarrow \forall x \; \neg p(x)] \wedge \neg \forall x \; \neg p(x)$, from which we may derive $q$ via [Negation Definition](/formal-logic#axiom-negation-definition). 

The result follows. $\blacksquare$

### Theorem: Proof by Cases

We have $[(p_1 \vee \cdots \vee p_n) \wedge (p_1 \rightarrow q) \wedge \cdots \wedge (p_n \rightarrow q)] \rightarrow q$ for all formulas $p_1$ through $p_n$ ($n$ being some number) and $q$. (Notice that, now that we have proven [Conjunction Is Commutative and Associative](/formal-logic#theorem-conjunction-is-commutative-and-associative) and [Disjunction Is Commutative and Associative](/formal-logic#theorem-disjunction-is-commutative-and-associative), it doesn't matter how we parenthesize these repeated conjunctions and disjunctions since we have all variants of this formula.)

**Proof.** Suppose for now that $n$ is 2. Then, assuming we have $(p_1 \vee p_2) \wedge (p_1 \rightarrow q) \wedge (p_2 \rightarrow q)$:

If we have $\neg q$, then we have $\neg p_1$ and $\neg p_2$ following from [Negation Definition](/formal-logic#axiom-negation-definition). Thus, we may conclude $(\neg q) \rightarrow ((\neg p_1) \wedge \neg p_2)$.

Thus, since we have $\neg ((\neg p_1) \wedge \neg p_2)$, we have $q$, and so the result follows.

For the general case, we may apply this repeatedly (perhaps the simplest way is by *left-parenthesizing* the repeated disjunction (i.e., $(\cdots (p_1 \vee p_2) \vee \cdots) \vee p_n$), then repeatedly applying "from the inside out") to arrive at the result. $\blacksquare$

### Theorem: Principle of Explosion

We have $(p \wedge \neg p) \rightarrow q$ for all formulas $p$ and $q$.

**Proof.** Suppose we have $p \wedge \neg p$.

Then we have $p \vee q$ by [Addition](/formal-logic#theorem-addition) since we have $p$ and then $q$ by [Disjunctive Syllogism](/formal-logic#theorem-disjunctive-syllogism) since we have $\neg p$. $\blacksquare$

**Informal remark.** This is perhaps the most interesting out of any of the theorems on this page since it tells us that anything may be inferred from a contradiction, i.e., that "true" and "false" lose all meaning in the face of a contradiction.

### Theorem: Law of Excluded Middle

We have $p \vee \neg p$ for all formulas $p$.

**Proof.** Suppose we have $\neg (p \vee \neg p)$.

Then we have $(\neg p) \wedge \neg \neg p$ after some substitutions involving [Negation Is Cyclic](/formal-logic##theorem-negation-is-cyclic), from which we may derive $\neg (p \rightarrow p)$ by [Principle of Explosion](/formal-logic##theorem-principle-of-explosion).

Thus, the result follows from [Conditional Is Reflexive](/formal-logic#theorem-conditional-is-reflexive) and [Negation Definition](/formal-logic#axiom-negation-definition). $\blacksquare$

### Theorem: Law of Non-Contradiction

We have $\neg (p \wedge \neg p)$ for all formulas $p$.

**Proof.** It follows from [Law of Excluded Middle](/formal-logic#theorem-principle-of-explosion) that we have $\neg ((\neg p) \wedge \neg \neg p)$; the result follows from substitution via [Negation Definition](/formal-logic#axiom-negation-definition) and [Conjunction Is Commutative and Associative](/formal-logic#theorem-conjunction-is-commutative-and-associative). $\blacksquare$