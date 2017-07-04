
  # Decision Graph Example
![ISP](isp_decision.png)
This example extends the example in [Example](Example.md) document. 
It build the model that allows computer system to calculate the best decision
on Sending or not Sending repair crew.
Some additional nodes where added to original beysian example:
* Loss node fefines probabilities of customer loss depending on Severity of the 
  of the problem (Damage) Customer making a service Call and was a repair Crew 
  dispatched to expidiently fix the problem
* Decision Node "SendCrew" defines the observation (Sample) that decision to 
  to send Repair crew will be based on. Those are Alert, Maintainance Schedule,     
  Packet Drop and Service Call
* Utility Node defines the Costs and Benefits of Variables on the Graph that 
  do affect the utility. In this example those are revenue loss due 
  to Customer Loss, cost of Crew Dispatch, additional expense of Crew Dispatch due
  to bad Weather or concurrent Maintainance on the network.


## Implementation

See [Example] (Example.md) for bulk of graph initialization

### Add extra Variables to domain Database
```c++
   db.AddVar("CustomerLoss"); // Customer loss probabilities
   db.AddVar("SendCrew", VarType_Decision);     // Decision variable
   db.AddVar("Utility", VarType_Utility);      // Utility node to truck expense of sending crew and loss of unsatisfied customers
```
Notice that Decision Variable ("SendCrew") and Utility variable have 
to be explicitly marked as such using second parameter in AddVar() call

### Define CustomerLoss Factor
```c++
   std::shared_ptr<Factor> fCustomerLoss = std::shared_ptr<Factor>(new Factor({ db["Call"], db["Damage"], db["SendCrew"], db["CustomerLoss"] }, db["CustomerLoss"]));
   *fCustomerLoss << 0.999F << 0.995F << 0.97F << 0.7F << 0.999F << 0.998F << 0.997 << 0.985 << fin;
```

### Define Decision Node  "SendCrew" Factor
```c++
   std::shared_ptr<Factor> fSendCrew = std::shared_ptr<Factor>(new Factor({ db["Sched"], db["Alert"],db["Drop"], db["Call"], db["SendCrew"] }, db["SendCrew"]));
   fSendCrew->SetFactorType(VarType_Decision);
```
Notice that Decision node has to be explicitly marked with SetFactorType.
Also Decision Factor doesn't have probability values assigned to it.

### Define Utility Factor
```c++
   VarSet vsUtility;
   vsUtility << db["Weather"] << db["Maint"] << db["SendCrew"]  << db["CustomerLoss"];
   std::shared_ptr<Factor> fUtility = std::make_shared<Factor>(vsUtility, db["Utility"]);
   *fUtility << 0. << 0. << 0. << 0. << -300. << -400. << -500. << -600. << -5000. << -5000. << -5000. << -5000. << -5300. << -5400. << -5500. << -5600.;
   fUtility->SetFactorType(VarType_Utility);
```

The values assigned to the Utility Factor are not probabilities but 
Costs and Gains associated with Graph variables.   
In this example Costs/Losses represented by negative values.
You will notice that values associated with all combinations where 
CustomerLoss=FALSE and SendCrew=FALSE are 0, because there is no cost
due to Weather or Maintainance that associated with this graph. 

### Add new Factors to FactorSet
```c++
   fs.AddFactor(fCustomerLoss);
   fs.AddFactor(fSendCrew);
   fs.AddFactor(fUtility);
```

### Build Decision matrix
```c++
   std::shared_ptr<DecisionBuilderHelper> dh = fs.BuildDecision();

``` 
As simple as that, the Library build full matrix of optimal decisions
contained in DecisionBuilderHelper object

### Apply observed sample and obtain optimal decision
```c++
   ClauseValue res1 = dh->GetDecisions(Clause({
      { db["Call"] , true },
      { db["Alert"] , true },
      { db["Sched"], false },
      { db["Drop"],false }
   }));
```
The ClauseValue result contains both value of the decision variable 
"SendCrew" as well as statistical adjusted utility value associated 
with this variable

### Fetch Decision value
```c++
   res1[db["SendCrew"]];  // bool value to send or not to send crew
   res1.GetVal();         // Statistically adjusted utility value
``` 
## Multiple decision variables
The Library supports graphs with multiple decision variables 
that can be applied sequentially. See [Decision Test unit test](test1/decision_test.cpp)
for example of this approach

  

 
 

