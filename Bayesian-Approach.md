With Bayesian approach the results are consistent with easily visualized model. The modifications and adjustments to the model are straightforward to make and don’t require re-evaluation of entire code as it is typically needed with hardcoded logic implementation. 

# Methodology
EmbeddedAI implementation can be divided into following steps:

## 1.Define Set of Domain variables

Find all variables that can define your system. The variables  can define events that can occur in the system, the states of the system that effected by this events and manifestations of events and states that can be measured or observed.
For example electrical backup system can have the following variables:
  * _Storm_. Not directly observable by the system
  * _Lightning_. Occurrence of lightning is not directly observable by the system
  * _Temporary outage_. Temporary power outage occurred. Not directly observable
  * _Weather Alert_. Weather alarm notification is observable by the system, not specific to lightning
  * _Transformer Damage_. Can be caused by multiple reasons. Not directly observable
  * _Battery Active_. Switched to battery power. Directly observable

## 2. Describe dependencies using Bayesian Graph. 

The links define causal dependencies. This should be directed acyclic graph. <br> 
![Power graph](./ai-power1.png)

On picture above storm weather can cause lighting. Also Weather Alert is a consequence of storm weather.<br>
Temporary outage can be caused by Storm Weather or other reasons -- that will be reflected by probability values in next section<br>
Transformer damage can be caused by lighting or other factors -- also defined by probability table.<br>
Battery back up becoming active as a result of power outages as described on the picture.
 
## 3. Define probability tables (Factors)

The picture below adds probability factors to Bayesian Graph.<br> 
![Power graph](./ai-power2.png)

The first order Variables that are not dependent on other nodes in a graph, as _Weather_ in this example, only need statistical probability. Other Factors define conditional probabilities of its causes.<br>
For example, _Alert_ variable is dependent of _Weather_. Notice that probability Factor for _Alert_ allows non-zero probability of alert been issued even in good weather -- P(Alert=TRUE | Storm = FALSE) = 0.005. Also Storm not always causing alert to be issued -- P(Alert=FALSE | Storm = FALSE) = 0.1. <br>
Similarly, probabilities of transformer damages and power outages even in absence of weather conditions is reflected in corresponding tables.<br>
Observe the rules of statistical arithmetic represented by sum of all dependent variable probabilities values for each combination of causes equal to 1.0 . 

## 4. Define Sample

It is set of variables that will be measured and applied to the graph. In our case those are _Weather Alert_ and _Battery Power_.  In some systems different sets of variables can be measured at different inference runs. The same Bayesian Graph is still can be used for such runs. 

## 5. Define Queries

After sample is applied software can ask Bayesian model certain questions. The following queries can be defines:
  ** Find probability of particular state/event or set of states/events. In this example the query could be -- "Find probability of Damaged Transformer" after sample "_Weather Alert_=TRUE,  _Battery Power_=TRUE" was applied
  ** Find the full state of the system that is most likely based on sample read
  ** Find the Value of single Variable of subset of Domain Variables that is most likely based on sample read. In many cases the answer on this question can be different then just taking a fragment of query result above
    

