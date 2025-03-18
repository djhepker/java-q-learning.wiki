# Welcome to the Java-Q-learning wiki!

## What do I do?

Starting out, you should create a helper class and implement AIEnvironment interface to import required methods. This will guide you initially. 

To use Agent, you must perform the following:<br>
1.    String yourStateString = AIEnvironment.generateStateKey()
2.   agentObject.setStateKey(yourStateString)
3.  AIEnvironment.updateDecisionContainer()
4.   int numDecisions = yourDecisionContainer.getNumDecisions()
5.    int action = agentObject.getActionInt(numDecisions)
6.   AIEnvironment.performAction(actionInt)
7.  AIEnvironment.updateDecisionContainer()
8. String stateKeyPrime = AIEnvironment.generateStateKey()
9.  double yourCustomReward = AIEnvironment.getDecisionReward()
10.   agentObject.setRho(yourCustomReward)
11.    agentObject.learn(stateKeyPrime, actionInt)
12. Repeat [1,11] until Episode is finished
13. Agent.pushQTableUpdate()
14. Agent.closeDataBase()<br>
