![API](factor.png)

The entire model is represented by the _FactorSet_, which is a collection of _Factor_ objects. The _FactorSet_ also encapsulates most of the AI algorithms available in this library.
<br>

The structure of each _Factor_ is defined by _VarSet_, which is a set of variables. Logically, the _VarSet_ for a _Factor_ is divided into "Head" and "Tail" portions. For example, the _Factor_ described by relationship `P(D|AB)` has _VarSet_ `(A,B,D)`, a "Tail" _VarSet_ `{A,B}` and a "Head" _VarSet_ `{D}`. <br>

_Factor_ contains the table which assigns the real value of each combination of values in _VarSet_. In most cases, this value is interpreted as a conditional probability `P(Head Varset | Tail VarSet)` for this combination, but in other cases it could have different meanings. Each _VarSet_ combination is called a _Clause_. The _Clause_ can be assigned an integer value corresponding to the raw in the _Factor_. This integer value is called an _Instance_. _Instances_ and _Clauses_ are interchangeable in the context of a single _Factor_, but can be used in different contexts to improve algorithm performance. 
<br>

Also, though not shown on the picture, all Variables are entered into the Domain DB, which provides convenience mappings between Variable names and the numeric variable IDs that are used throughout the implementation.    