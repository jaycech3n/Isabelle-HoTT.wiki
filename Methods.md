### <a id="Logical_reasoning">Logical reasoning</a>

**Introduction**

Content forthcoming...

**Elimination**

In contrast to the usual Curry-Howard setting in which entire conditional statements are encoded in a type family, statements and proofs in Isabelle/Isar may contain premises in the context, such that the application of an elimination rule to a goal does not bind all instances of the term being eliminated.

In such cases, in order to correctly perform pattern-matching or induction on a term `t` one would first need to convert the goal statement by pushing all context premises containing `t` into a Π-type so that the application of the elimination rule can correctly match all occurrences of `t`.