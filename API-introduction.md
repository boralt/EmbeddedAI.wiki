![API](factor.png)

Entire model is represented by _FactorSet_ which is collection of Factor objects. 
_FactorSet_ is also encapsulate most of the AI algorithms available in this library
<br>
The structure of each Factor is defined by _VarSet_ which is set of variables. Logically, the _VarSet_ for the Factor is divided into Head and Tail portions. For example the Factor described by relationship P(D|AB) has _VarSet_ (A,B,D), Tail _VarSet_ {A,B} and Head _VarSet_ is {D}. <br>

_Factor_ contains the table assigning real value each combination of values in _VarSet_. In most cases this value is interpreted as a conditional probability P(Head Varset | Tail VarSet) for this combination, but in general case it could have different meanings. Each _VarSet_ combination is called a _Clause_. The _Clause_ can be assigned an integer value corresponding to the raw in the Factor. This integer value called _Instance_. _Instance_ and _Clause_ are interchangeable in a context of one Factor and used in different contexts to improve algorithm performance. 
<br>
Also, not shown on the picture, all Variables are entered into Domain DB, that provides convenience mappings between Variable names and numeric variable IDs that are used throughout the implementation.    

