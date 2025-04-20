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

## Definitions

* STATE: A programmer-coded String value that is given to Agent to identify its learned values
* ACTION: Moving pieces when it is Agent's turn
* REWARD: Positive, Negative, & Neutral
* EPISODE: An episode is a single training session for Agent. Ends when closeDatabase() is called
* Q-VALUE: Metrics used to evaluate actions at specific states
* MODEL: Q(S,a,S') ─► Model "Q" is action "a" given state "S" results in "S'"<br>└► P(S'|S,a) = Probability of reaching a state "S'" if action "a" is taken in state "S"
* "A" is the set of all possible actions
* "A(s)" defines the set of actions that can be taken while in state "S"
* POLICY: A mapping from "S" to "a"; a solution to the Markov decision process. Indicates action "a" is to be taken while in state "S"

## How do I import this project into my code?

* If using Apache Maven Dependency Manager, place the following into your pom.xml:

```xml
<dependency>
    <groupId>io.github.djhepker</groupId>
    <artifactId>jql</artifactId>
    <version>0.4.0</version>
</dependency>
```


* If you wish to directly download and use the project, you can retrieve the latest JAR file from the [Releases](https://github.com/djhepker/java-q-learning/packages/2437734) section:<br><br>
Download ```jql-v0.3.3.jar``` to use the library in your project.<br>
Optionally, you may also download:<br>
```jql-v0.3.3-javadoc.jar``` for documentation.<br>
```jql-v0.3.3-sources.jar``` if you need the source code.<br>
Place the .jar file(s) into your classpath, and if necessary, configure your IDE settings.
