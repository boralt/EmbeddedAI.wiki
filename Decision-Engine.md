See [[Bayesian Approach]] for description of basis Bayesian model. <br>
On this page we expand this model to create a decision engine that will generate a decision to generate a dispatch request for repair crew. To implement this model the following additional steps should be taken.


## 1. Add Decision Variable to Domain

The Decision variables are those variables that the Software Engine will be assigning values to (making decisions). The decision nodes don't have probability tables (Factors) associated with them, but otherwise they are represented on the Bayesian graph normally and will have causal and dependent variables. On picture below the decision variable _Repair_ is added to the graph. Edges are added to show that repair can help to retain the Data Center operation state. ![decision node](ai-power3.png)


## 2. Add Utility Variable to Domain 
The utility Variable represents costs/payoffs associated with subset of Variables on the network. In our example the utility variable reflects the cost of dispatching the repair crew as well as additional cost of material in case of transformer damage and losses associated with possible Data Center outage. The numeric values (not probabilities) are assigned to rows of the Utility Factor.  
![utility node](ai-power4.png)

## 3. Apply data samples 

Same as in [Bayesian Approach] page

## 4. Calculate Decision Value

Algorithmic part of the model will calculate the value of decision variable that resolves in maximum statistical value of Utility variable
In our example Decision Variable will be "Repair =TRUE" if sample is "Alert=TRUE" and "Backup=TRUE". But decision might be FALSE if "Alert = FALSE".







