
  # Decision Graph Example
![ISP](isp_decision.png)
This example extends the example in [Example](Example.md) document. 
It builds the model that allows the computer system to calculate the best decision
between "Sending" or "Not Sending" the repair crew.

Some additional nodes were added to original Bayesian example:
* The _Loss_ node defines the probabilities of customer loss depending on the severity of the 
  of the problem `(Damage)`, the customer making a _Service Call_, and whether a _Repair Crew_ was
  dispatched to expedite the fixing of the problem
* The "Decision Node" _SendCrew_ defines the observation `(Sample)` that the decision of whether or not 
  to send a _Repair Crew_ will be based on. These are _Alert_, _Maintenance Schedule_,     
  _Packet Drop_, and _Service Call_
* The "Utility Node" _Utility_ defines the "Costs and Benefits" of variables on the graph that affect the utility. In this example, those include revenue loss due 
  to _Customer Loss_, the cost of _Crew Dispatch_, and the additional expense of _Crew Dispatch_ due
  to bad _Weather_ or concurrent _Maintenance_ on the network


## Implementation

See [Example] (Example.md) for the bulk of graph initialization

### Add extra Variables to the domain Database
```c++
   db.AddVar("CustomerLoss"); // Customer loss probabilities
   db.AddVar("SendCrew", VarType_Decision);     // Decision variable
   db.AddVar("Utility", VarType_Utility);      // Utility node to track the expense of sending crew and the loss of dissatisfied customers
```
Notice that the Decision Variable `("SendCrew")` and Utility variable `("Utility")` have 
to be explicitly marked as such by using the second parameter in the `AddVar()` call

### Define the CustomerLoss _Factor_
```c++
   std::shared_ptr<Factor> fCustomerLoss = std::shared_ptr<Factor>(new Factor({ db["Call"], db["Damage"], db["SendCrew"], db["CustomerLoss"] }, db["CustomerLoss"]));
   *fCustomerLoss << 0.999F << 0.995F << 0.97F << 0.7F << 0.999F << 0.998F << 0.997 << 0.985 << fin;
```

### Define the Decision Node `"SendCrew"` _Factor_
```c++
   std::shared_ptr<Factor> fSendCrew = std::shared_ptr<Factor>(new Factor({ db["Sched"], db["Alert"],db["Drop"], db["Call"], db["SendCrew"] }, db["SendCrew"]));
   fSendCrew->SetFactorType(VarType_Decision);
```
Notice that the Decision node has to be explicitly marked with `SetFactorType()`.
Also, the Decision factor does not have probability values assigned to it.

### Define the Utility Factor
```c++
   VarSet vsUtility;
   vsUtility << db["Weather"] << db["Maint"] << db["SendCrew"]  << db["CustomerLoss"];
   std::shared_ptr<Factor> fUtility = std::make_shared<Factor>(vsUtility, db["Utility"]);
   *fUtility << 0. << 0. << 0. << 0. << -300. << -400. << -500. << -600. << -5000. << -5000. << -5000. << -5000. << -5300. << -5400. << -5500. << -5600.;
   fUtility->SetFactorType(VarType_Utility);
```

The values assigned to the Utility Factor are not probabilities but 
Costs and Gains associated with Graph variables.   
In this example, Costs/Losses are represented by negative values.
You will notice that values associated with all combinations where 
`CustomerLoss=FALSE` and `SendCrew=FALSE` are `0`, because there are no costs
due to _Weather_ or _Maintenance_ associated with this graph. 

### Add new _Factors_ to the _FactorSet_
```c++
   fs.AddFactor(fCustomerLoss);
   fs.AddFactor(fSendCrew);
   fs.AddFactor(fUtility);
```

### Build the Decision matrix
```c++
   std::shared_ptr<DecisionBuilderHelper> dh = fs.BuildDecision();

``` 
As simple as that, the Library builds the full matrix of optimal decisions
contained in the `DecisionBuilderHelper` object

### Apply the observed sample and obtain the optimal decision
```c++
   ClauseValue res1 = dh->GetDecisions(Clause({
      { db["Call"] , true },
      { db["Alert"] , true },
      { db["Sched"], false },
      { db["Drop"],false }
   }));
```
The `ClauseValue` result contains both the value of the decision variable 
`"SendCrew"`, as well as the statistically adjusted utility value associated 
with this variable

### Fetch the Decision value
```c++
   res1[db["SendCrew"]];  // bool value to send or to not send a crew
   res1.GetVal();         // Statistically adjusted utility value
``` 
## Multiple decision variables
The Library supports graphs with multiple decision variables 
that can be applied sequentially. See [Decision Test unit test](test1/decision_test.cpp)
for an example of this approach

  

 
 

